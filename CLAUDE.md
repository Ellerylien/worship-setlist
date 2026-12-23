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
**訊息格式每週都不同**（標題、時間寫法、曲目格式、Key/BPM 的括號、是否有會前敬拜、回應詩歌、經文給全文或只給出處、樂手欄位都會變）。先讀 `docs/message-samples.md` 的兩則範例和對應方式，再依照訊息內容判斷；讀不懂或有矛盾的地方（例如缺 Key、缺連結、同一首歌前後寫法不一致）就先問使用者，不要猜。
- 只照訊息內容放，不自己補（沒主題就拿掉主題行，經文只給出處就只放出處）。
- 每組依訊息分：會前敬拜／主日敬拜／回應詩歌等。沒有會前敬拜時，程式會自動從 1 開始編號；經文欄可留空字串。
- YouTube 只取影片 ID（`youtu.be/ID?si=…`、`watch?v=ID&…` 都一樣）。
- 依當週公告，只改 `index.html` 裡的頁首日期、副標、預備時間、主題、樂手編制（依公告決定是否保留）、`groups` 陣列（經文與曲目）。不要手改產生出來的卡片或文字，也不要改程式結構。
- 預備時間（區塊標題「預備時間」）寫成 `<dl class="sched">`，每個時段一組 `<dt>時間</dt><dd>內容</dd>`（一行一個時段，不要擠成一段）。
- 樂手編制的 `<dt>` 只放角色名、不加冒號（例：`<dt>音控現場</dt><dd>志翔</dd>`）；沒有人的角色或樂器整行拿掉。小幫手放第一個、用 `<div class="helper">` 包起來（會獨立成一行並與其他人分隔）；沒有小幫手就整組拿掉。
- 曲目欄位：`[歌名, 大寫 Key, BPM, YouTube 影片 ID, 選填備註]`；會前敬拜編號 0，主日從 1 開始。歌名保留公告上的寫法與語序。
- 如果使用者給的是完整的新 HTML，就整份取代 `index.html`；但要確認頁尾仍是上面那個 Autotune 按鈕（若新檔又是舊的複製區塊，改回按鈕版），並刪除末尾的 Cloudflare Insights 腳本。
- 用 curl 抓 boba.page 這類網址時要加瀏覽器的 User-Agent/Accept 標頭，大小與 SHA-256 才會和使用者給的一致（Cloudflare 只對瀏覽器請求插入統計腳本）。對不上就先停下來問。
- 改完後用 Autotune 的 `parseSetlist` 驗證每首歌都能解析出 Key 與速度，再提交推送到 main。
- 字體層級：標籤（時間、角色名、Key 等）用思源黑體 14px、陶褐色；內容（時段內容、人名、歌名、各區標題）用獅尾四季春 Regular；頁首大標題「敬拜歌單」用獅尾四季春 Light。
- 點曲目的 Key 方塊會在下方面板開啟 Autotune 並套用該曲（同網域 iframe，靠 Autotune 的 `#songs .song[data-idx]` 曲目卡）；Autotune 若改了曲目卡的結構，`tunerPick` 要跟著改。
- 獅尾四季春字型放在 `fonts/swei-spring/`（自架，SIL OFL）：Regular 依 unicode-range 切成分片，涵蓋所有常用字，每週新的人名歌名不用處理；Light 只含「敬拜歌單」四字（`title-light.woff2`），若要改大標題文字，得從原字型重新截字（max32002/swei-spring 的 `CJK TC/SweiSpringCJKtc-Light.ttf`，用 `pyftsubset --text=…`）。
- **現場編輯**：網址加 `?edit` 進入編輯模式（需在該手機設定一次 GitHub fine-grained 存取碼，只給本 repo 的 Contents 讀寫）。可改每首歌的 Key、速度、備註，會直接提交到 main（提交訊息以「現場調整：」開頭）。所以**每週更新前一定先 `git pull` 拿最新的 main**，不要蓋掉現場改過的內容。`var groups=…;` 必須維持單獨一行、用單引號字串的寫法，編輯功能靠這個格式讀寫。
- 備註可以放網址：頁面會自動變成可點的連結，給 Autotune 的歌單文字會自動去掉網址（Autotune 會略過含網址的行）。
- JavaScript 保持 ES5 語法（照顧 LINE 內建瀏覽器）。
