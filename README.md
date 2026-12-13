# 教育心理學私人題庫網站

1. 先在舊版網站「備份與設定」匯出學習備份。
2. 將本資料夾所有檔案（含 .nojekyll）上傳至你有權管理的 GitHub 儲存庫根目錄。不要將私人題庫 JSON、原始 PDF 或個人 HTML 上傳至公開儲存庫。
3. Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save。若原網站使用其他分支或目錄，沿用原設定。待 GitHub 顯示正式 URL，從該 URL 開啟。
4. 首次進入網站，點備份與設定 → 匯入題庫或備份，選擇獨立的「教育心理學_整合私人題庫.json」，按匯入。再匯入先前學習備份。
5. 返回首頁，選擇依序或隨機練習。已匯入題庫與學習紀錄僅儲存在該瀏覽器 localStorage，不上傳。不同裝置須分別匯入或搬移備份。
6. PWA：在 HTTPS 網址首次連線載入並完成 Service Worker 快取後，可離線使用。支援的瀏覽器可加入主畫面。更新時更改 sw.js 的 CACHE 版本；不刪除 localStorage。
7. 未來更新題庫：保持 Question ID，新增題目或調高 revision，匯入 JSON 合併。固定網站網址不需要變動。
8. GitHub Pages 本身不能保證永久可用；請保留本機 HTML、題庫與學習備份。

官方部署說明：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
