# 專案啟動台

macOS Launchpad 風格的個人專案啟動台：自動讀取 GitHub 帳戶 `sang95630-ship-it` 的公開 repo，每個專案一個圖示，一按即在瀏覽器打開其 GitHub Pages（未開 Pages 者打開 repo 頁）。

- 設定在 `index.html` 頂部：`HIDDEN`（隱藏清單）、`ICONS`（中文名、漸變色、SVG 圖形）、`FRESH_DAYS`、`CACHE_MIN`
- 新 repo 自動出現；未設定圖示者以首字母＋自動配色顯示
- 快取 10 分鐘（GitHub 免 token 上限每小時 60 次），右上「更新」強制重讀
- 直接打字即搜尋，Enter 打開第一個結果，Esc 清除
- 桌面捷徑：Chrome／Edge 打開網址 → 網址列右側「安裝」→ 桌面出現 App 圖示
- 修改圖示或 manifest 後，把 `sw.js` 的 `VERSION` 加 1
