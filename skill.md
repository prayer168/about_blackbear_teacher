# 互動式全螢幕簡報網頁製作流程

> 本文件記錄將資料夾內的 PNG 投影片圖片，製作成科技感全螢幕互動簡報並部署至 GitHub Pages 的完整流程。

---

## 成果展示

- **線上網址**：https://prayer168.github.io/teacher-chen-manual/
- **GitHub Repo**：https://github.com/prayer168/teacher-chen-manual
- **功能**：全螢幕背景輪播、底部縮圖列、左右箭頭、鍵盤操作、自動播放、GitHub Pages 部署

---

## 一、需求確認

| 項目 | 規格 |
|------|------|
| 素材 | 14 張 PNG 投影片（每張約 2.5 MB） |
| 互動方式 | 自動輪播 + 左右按鍵 + 縮圖點擊 |
| 呈現型態 | 全螢幕背景圖，控制列疊加 |
| 視覺風格 | 科技感（霓虹藍、掃描線、HUD 文字） |
| 簡報主題 | 陳賢宗老師使用說明書 |

---

## 二、圖片壓縮與 Base64 內嵌

### 為何需要內嵌？

預覽環境與 GitHub Pages 均為靜態伺服器；若使用相對路徑 `src="01.png"`，在部分預覽環境（Claude Code Preview Panel）會因路徑解析失敗導致圖片無法顯示。將圖片以 **Base64 Data URI** 直接嵌入 HTML，可完全消除路徑依賴。

### 壓縮策略

| 參數 | 設定 |
|------|------|
| 原始格式 | PNG |
| 輸出格式 | JPEG |
| 最大寬度 | 1200 px（等比縮放） |
| JPEG 品質 | 65 |
| 壓縮結果 | 2500 KB → 約 140 KB（減少 94%） |
| 14 張合計 | 約 2.6 MB HTML |

### PowerShell 壓縮腳本

```powershell
Add-Type -AssemblyName System.Drawing

$folder = "你的圖片資料夾路徑"

$jpegCodec = [System.Drawing.Imaging.ImageCodecInfo]::GetImageEncoders() |
    Where-Object { $_.MimeType -eq 'image/jpeg' }

$ep = New-Object System.Drawing.Imaging.EncoderParameters(1)
$ep.Param[0] = New-Object System.Drawing.Imaging.EncoderParameter(
    [System.Drawing.Imaging.Encoder]::Quality, 65L)

$b64arr = @()
for ($i = 1; $i -le 14; $i++) {
    $src = Join-Path $folder ("{0:D2}.png" -f $i)
    $img = [System.Drawing.Image]::FromFile($src)

    # 等比縮放至最大 1200px
    $maxW = 1200
    $r = [math]::Min($maxW / $img.Width, $maxW / $img.Height)
    $nw = if ($r -lt 1) { [int]($img.Width * $r) }  else { $img.Width }
    $nh = if ($r -lt 1) { [int]($img.Height * $r) } else { $img.Height }

    $bmp = New-Object System.Drawing.Bitmap($nw, $nh)
    $g   = [System.Drawing.Graphics]::FromImage($bmp)
    $g.InterpolationMode = [System.Drawing.Drawing2D.InterpolationMode]::HighQualityBicubic
    $g.DrawImage($img, 0, 0, $nw, $nh)
    $g.Dispose(); $img.Dispose()

    $ms = New-Object System.IO.MemoryStream
    $bmp.Save($ms, $jpegCodec, $ep); $bmp.Dispose()

    $b64arr += '"data:image/jpeg;base64,' + [Convert]::ToBase64String($ms.ToArray()) + '"'
    $ms.Dispose()
    Write-Host "Encoded $i/14"
}

# 組成 JS 陣列字串
$jsImgs = "const IMGS = [`n" + ($b64arr -join ",`n") + "`n];"
```

---

## 三、HTML 網頁結構

```
index.html
├── <style>          CSS 變數、全螢幕版面、科技感樣式
├── #bg              全螢幕背景圖（CSS background-image）
├── .topbar          頂部標題列（半透明漸層遮罩）
├── .arr#pa / #na    左右導覽箭頭（fixed 定位）
├── .btm             底部控制列
│   ├── .thumbrow    14 張縮圖橫列
│   └── .ctrlrow     AUTO 按鈕 / dots / 頁碼 / 進度條
└── <script>
    ├── const IMGS   Base64 圖片陣列（14 張）
    └── 輪播邏輯
```

### 關鍵 CSS 技巧

```css
/* 全螢幕背景圖，contain 確保完整顯示 */
#bg {
  position: fixed; inset: 0;
  background: #000 center / contain no-repeat;
  transition: opacity .5s ease;
}

/* 掃描線科技感 */
#bg::after {
  content: "";
  position: absolute; inset: 0;
  background: repeating-linear-gradient(
    0deg,
    transparent, transparent 3px,
    rgba(0, 212, 255, .018) 3px,
    rgba(0, 212, 255, .018) 4px
  );
}

/* 暗角聚焦 */
.vignette {
  background: radial-gradient(ellipse at center, transparent 40%, rgba(0,0,0,.72) 100%);
}
```

### 關鍵 JavaScript 邏輯

```javascript
// 切換投影片（淡出 → 換圖 → 淡入）
function render() {
  if (anim) return;
  anim = true;
  bg.classList.add('fade');             // 淡出
  setTimeout(() => {
    bg.style.backgroundImage = 'url(' + IMGS[cur] + ')';
    bg.classList.remove('fade');        // 淡入
    anim = false;
  }, 300);
  updateThumbs();
  updateDots();
}

// 自動播放
function start() {
  clearInterval(timer);
  timer = setInterval(nxt, 4000);
}

// 鍵盤支援
document.addEventListener('keydown', e => {
  if (e.key === 'ArrowRight') { nxt(); rst(); }
  if (e.key === 'ArrowLeft')  { prv(); rst(); }
  if (e.key === ' ')          { e.preventDefault(); play ? stop() : start(); }
  if (e.key === 'f' || e.key === 'F') { fsb.click(); }
});

// 瀏覽器原生全螢幕
fsb.onclick = () => {
  if (!document.fullscreenElement)
    document.documentElement.requestFullscreen();
  else
    document.exitFullscreen();
};
```

---

## 四、GitHub Pages 部署

### 前提條件

- 已安裝 `git` 與 GitHub CLI (`gh`)
- 已登入：`gh auth login`

### 部署指令（逐步）

```powershell
# 1. 進入專案資料夾
Set-Location "你的資料夾路徑"

# 2. 初始化 Git
git init
git add index.html
git commit -m "Add fullscreen interactive slideshow"

# 3. 建立 GitHub 公開 repo 並推送
gh repo create teacher-chen-manual --public --source=. --remote=origin --push

# 4. 啟用 GitHub Pages（master 分支根目錄）
gh api repos/{owner}/teacher-chen-manual/pages `
  --method POST `
  -f "source[branch]=master" `
  -f "source[path]=/"
```

> **注意**：`gh api` 啟用 Pages 時，必須用 `-f "source[branch]=master"` 的形式傳遞巢狀欄位，使用 `--input JSON檔` 可能因 BOM 或編碼問題導致 `Problems parsing JSON` 錯誤。

### 更新內容

```powershell
git add index.html skill.md
git commit -m "更新說明"
git push
```

GitHub Pages 通常在 push 後 **1～2 分鐘**自動重新部署。

---

## 五、操作說明

| 操作 | 功能 |
|------|------|
| `←` / `→` 鍵 | 上一張 / 下一張 |
| `Space` | 暫停 / 繼續自動播放 |
| `F` | 切換全螢幕 |
| 點擊底部縮圖 | 直接跳至該頁 |
| 點擊 `AUTO` 按鈕 | 暫停 / 繼續自動播放 |
| 點擊左右箭頭 | 手動切換並重置計時器 |

---

## 六、可延伸方向

- **加入影片**：將 `<video>` 元素替換 `#bg` 的 `background-image`，搭配 `autoplay muted`
- **觸控支援**：監聽 `touchstart` / `touchend` 計算滑動方向
- **自訂網域**：在 repo 根目錄加入 `CNAME` 檔案並設定 DNS
- **多語言字幕**：在投影片上疊加 `<div>` 字幕層，搭配 JSON 資料驅動
- **圖片懶載入**：改為動態插入 Base64，降低首屏 HTML 大小

---

*製作工具：Claude Code（Sonnet 4.6）× PowerShell × GitHub CLI*
