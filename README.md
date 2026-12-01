# Painteeme 免費手機桌布

## 外觀與官網一致（2026/11/06）

- 選單、頁尾、配色、字體跟官網 www.odiliawang.com/painteeme/ 相同，使用 Bootstrap 5.3.8。
- `assets/css/tokens.css`、`assets/css/painteeme.css`、`assets/fonts/`、`assets/img/logo.png` 是從 odiliawang-site 複製來的；官網改配色或選單樣式時，把這幾個檔案一起換掉。
- 桌布頁專用的樣式在 `style.css`。
- 新增月份：`index.html` 的月份按鈕加一行、複製一整段 `<section data-collection>`，`script.js` 的 `MONTHS` 最前面加上月份。

純 HTML / CSS / JavaScript 網站，部署於 Cloudflare Pages。無需建置步驟，部署輸出目錄為專案根目錄。

## 桌布素材

- 十二月：`assets/jpg/2026-12/banner.jpg`、`lockscreen.jpg`（月曆版）與 `homescreen.jpg`（純圖版），1320 × 2868。
- 十一月：`assets/jpg/2026-11/banner.jpg` 與 `assets/jpg/2026-11/lockscreen.jpg`。
- 十月：`assets/jpg/2026-10/banner.jpg` 與 `assets/jpg/2026-10/lockscreen.jpg`。
- 九月：保留原有 `assets/jpg/lockscreen.jpg` 與 `assets/jpg/homescreen.jpg`。
- 十月僅提供鎖定畫面，橫幅中的主畫面為搭配示意。

新增月份時，每個下載連結必須帶對應的 `data-month="YYYY-MM"` 與 `data-wallpaper="lockscreen"` 或 `homescreen`。勿只更換 JPG 而沿用舊月份。

## D1 下載按鈕事件

Pages Functions 的 `/api/download` 使用 D1 綁定 `DB`（資料庫 `painteeme-analytics`）。正式環境及需要測試的預覽環境應分別確認綁定。已存在的 `download_events` 欄位為 id、wallpaper、month、created_at、device_type、os、browser；本次不需要變更資料表。

點擊下載時，前端非同步傳送月份、桌布種類、裝置類型、OS 及瀏覽器。API 驗證後寫入 D1，created_at 由資料庫以 CURRENT_TIMESTAMP 自動填入 UTC。API 或網路錯誤不阻擋 JPG 下載；前端 Console 會顯示成功或失敗。

紀錄代表下載按鈕觸發次數，並非獨立人數或圖片成功存入相簿的次數。不新增姓名、Email、IP、裝置識別碼或原始 User-Agent 到 D1。長按儲存圖片無法可靠統計。

## 上線驗證

1. 預覽頁確認十月橫幅、單張鎖定畫面及月份導覽中的九月兩款圖片正常。
2. 確認下載取得 921 × 2048 的十月原始 JPG。
3. 在桌機及手機各點一次十月下載，Console 應出現 `[Painteeme download recorded]`。
4. 在 D1 執行 `docs/october-analytics.sql` 的第一個查詢，核對新增列的 month、wallpaper、裝置與台灣時間。
5. 測試完成後記下正式發布時間。正式統計必須排除發布前測試，查詢檔內有添加時間條件的說明。

本機靜態預覽可用 `python -m http.server 8000`，此方式不執行 Pages Functions，API 記錄失敗是預期結果。D1 實際寫入須於有綁定的 Pages 環境核對。

## 月份導覽

桌機（1024px 起）使用左側月份導覽，手機與平板置於內容上方。根網址預設顯示最新月份（十二月）；`/#2026-12` 開啟十二月，`/#2026-11` 開啟十一月，`/#2026-09` 直接開啟九月，`/#2026-10` 開啟十月。九月原有 JPG 路徑保持不變。沒有 JavaScript 時兩月份皆顯示，月份連結以錨點導覽。

目前完成桌布區擴充；角色、商品型錄與完整品牌首頁尚未加入。

## 通路來源（QR code）

- 網址加上 `?utm_source=來源名稱`（英文小寫、數字、`_`、`-`）就會記錄來源，例如誠品新店裕隆城市集：`https://wallpaper.painteeme.com/?utm_source=yulon`。
- 帶來源進站會在 `visit_events` 記一筆（掃碼人次）；之後按下載，`download_events.source` 也會帶同一個來源。
- IG 的通路 QR code 用 `/ig/?utm_source=來源名稱`：先記一筆 `page = ig`，再跳到 Instagram。
- 第一次使用前要在 D1 執行 `docs/channel-analytics.sql` 的「第一次設定」兩段；查詢也在同一個檔案。還沒執行前，下載照常記錄，只是沒有來源。
