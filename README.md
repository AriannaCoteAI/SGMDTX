# SGMDTX — 流星街・三謀 AI 小工具管理平台

作者：**飛羽舞霜**

## 目錄結構
- `index.html`：根目錄入口，自動導向至 `./suisei/`
- `suisei/index.html`：三謀 AI 小工具管理平台主頁（公開訪客免登入讀取，管理員登入後可透過 GitHub API 上傳與更新）
- `suisei/tools/`：正式上線小工具與 `manifest.json`
- `archive/`：歷史賽季與舊版頁面封存區

## 新增工具命名規範
為避免多工具共用檔名互相覆蓋，前端網頁與獨立資料庫建議採成對命名：
- `<tool-slug>.html`
- `<tool-slug>.data.js`（或 `<tool-slug>.json`）
