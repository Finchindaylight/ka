# 湊咖 PWA 打包

`pwa/` 是可以安裝到手機主畫面的版本。

## 檔案
- `index.html` — 由 `湊咖 交友軟體原型.dc.html` 打包成的單一檔案（樣式、腳本全部內嵌，可離線）
- `manifest.webmanifest` — App 名稱、圖示、直向、standalone 全螢幕
- `sw.js` — Service Worker：導覽用 network-first，其餘 cache-first，斷網可開
- `icon-192.png` / `icon-512.png` / `icon-1024.png` — 應用圖示（含 maskable）

## 部署
必須用 **HTTPS**（或 localhost）提供服務，Service Worker 在 `file://` 不會註冊。把整個 `pwa/` 資料夾丟到任何靜態主機（GitHub Pages、Netlify、Vercel、Cloudflare Pages）即可。

## 安裝
- **iPhone Safari**：分享 → 加入主畫面
- **Android Chrome**：網址列會出現「安裝應用程式」，或選單 → 安裝

## 重新打包
manifest 連結、apple-touch-icon 與 Service Worker 註冊都寫在 `湊咖 交友軟體原型.dc.html` 的 `<helmet>` 裡（用 JS 在執行時掛上 head），所以重新打包成 `pwa/index.html` 就會自動帶過去，不需要手動補標籤。

改版時把 `sw.js` 裡的 `CACHE = 'chuka-v1'` 遞增，使用者才會拿到新版。
