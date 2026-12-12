# 敬拜歌單網頁：每週更新規則

部署網址：https://ellerylien.github.io/worship-setlist/ （GitHub Pages，main 分支根目錄）

完整規格見 `docs/handoff-v8.md`（第八版交接文件）。以下為與該文件不同或補充之處，**以本檔為準**：

1. **原始碼以 repo 裡的 `index.html` 為準**，不再以交接文件第 2 節內嵌的原始碼或 boba.page 網址為準。
2. **頁尾已改版**：原本的「Autotune歌單文字」標題、純文字 `<pre>` 與「複製歌單文字」按鈕已移除，改成單一按鈕「在 Autotune 解析本週歌單」：
   - 點擊時把歌單文字寫入 localStorage `ats_setlist`、刪除 `ats_manual`（舊的手動補歌），再導向 https://ellerylien.github.io/Autotune/ 。
   - Autotune 與本頁同在 `ellerylien.github.io`，共用 localStorage；Autotune 開啟時會讀 `ats_setlist` 填入「歌單解析」並自動解析，所以 Autotune 本身不用改。
   - 歌單文字格式不變（交接文件第 4 節最後一點），仍由 `groups` 陣列自動產生。
   - 如果 Autotune 改了 localStorage 的鍵名或初始化邏輯，這個按鈕就要跟著改（Autotune 原始碼：github.com/Ellerylien/autotune）。

## 每週收到新訊息時
- 依當週公告，只改 `index.html` 裡的頁首日期、副標、聚會時間、主題、樂手編制（依公告決定是否保留）、`groups` 陣列（經文與曲目）。不要手改產生出來的卡片或文字，也不要改程式結構。
- 曲目欄位：`[歌名, 大寫 Key, BPM, YouTube 影片 ID, 選填備註]`；會前敬拜編號 0，主日從 1 開始。歌名保留公告上的寫法與語序。
- 如果使用者給的是完整的新 HTML，就整份取代 `index.html`；但要確認頁尾仍是上面那個 Autotune 按鈕（若新檔又是舊的複製區塊，改回按鈕版），並刪除末尾的 Cloudflare Insights 腳本。
- 用 curl 抓 boba.page 這類網址時要加瀏覽器的 User-Agent/Accept 標頭，大小與 SHA-256 才會和使用者給的一致（Cloudflare 只對瀏覽器請求插入統計腳本）。對不上就先停下來問。
- 改完後用 Autotune 的 `parseSetlist` 驗證每首歌都能解析出 Key 與速度，再提交推送到 main。
- JavaScript 保持 ES5 語法（照顧 LINE 內建瀏覽器）。
