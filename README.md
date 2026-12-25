# 減肥飲食控制計劃-量身訂做版 PWA

## 檔案
- `index.html`：四分頁飲控程式（專屬計畫／每日紀錄／身體指數／功能說明）、條碼即時掃描、拍照備用、Open Food Facts 查詢、營養標示 OCR、喝水與身體指數；資料存裝置 localStorage。
- `manifest.webmanifest`：PWA 安裝設定（standalone、192/512/maskable 圖示）。
- `sw.js`：service worker，快取基本頁面與圖示，支援離線開啟；外部條碼 API 不快取。
- `icons/`：192、512、maskable 512 PNG 圖示。

## 託管需求
必須把整個資料夾放在同一個 HTTPS 網站路徑下，`index.html`、`manifest.webmanifest`、`sw.js`、`icons/` 相對位置不可拆開。即時掃描、service worker 與安裝提示都需要 HTTPS 頂層網頁。

Muse 內建檔案儲存是單檔、會過期（最長 48 小時）的連結，不適合作為長期 PWA 託管：manifest、service worker 與圖示無法跟著同路徑提供。正式上線需使用者同意選一個免費靜態託管服務（例如 GitHub Pages、Cloudflare Pages、Netlify）並同意上傳上述檔案；上傳前不要自行送出。

## 加入主畫面
- iPhone Safari：開啟 HTTPS 網址 → 分享 → 加入主畫面。
- Android Chrome：開啟網址 → 選單 → 安裝應用程式／加到主畫面。

注意：Safari 與主畫面 App 的 localStorage 可能分開，建議固定從主畫面圖示開啟與記錄。
