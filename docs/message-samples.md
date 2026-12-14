# 歌單訊息範例（格式不固定）

每週的歌單訊息格式都不一樣。以下是兩則真實範例，以及各自應該轉成的 `index.html` 內容。

## 範例 A：12/6 敬拜通報

```
12/6 敬拜通報
12/6（日）8:30 配搭練習
歌羅西 3：1-4

服事同工
小幫手：孟軒
主領：小昭
BGV：紀陶、世平
KB: 純韻
AG: 知予
EG: 千蕙
音控現場：孟軒
音控線上：曉予
投影：源宏

1. 心唱哈利路亞 Heart sing hallelujah （D, 66*2)
https://youtu.be/EzcBK0hFlBA?si=RsrGelz56pvHm12Y

2. Because He lives 因他活著 （D, 62*2)
https://youtu.be/-RoI7EbCuOU?si=LJGwHVbcciYdFtMq

3. He has done great thing 他成就奇事 （D, 78)
https://youtu.be/o1idtrFW3N8?si=KL2edSLY2k8rkcyM

回應詩歌
信靠跟隨 （G, 76)

https://youtu.be/9RH92wohZqM?si=ZMlT04tCIEaXV0uK
```

對應：
- 頁首：`2026.12.06（週日）`／副標 `敬拜通報`。聚會時間只有 `上午8:30 配搭練習`。沒有主題，就把主題那行拿掉，不要自己補。
- 經文只給出處「歌羅西 3：1-4」，沒有經文內容：照原樣只放出處，不要自己補經文內容（除非使用者要求）。
- 樂手照列，KB、音控現場、音控線上分開列。
- 沒有會前敬拜組，編號從 1 開始（程式會自動判斷）。回應詩歌是另一組，經文欄留空字串（程式不會顯示空的經文框）。
- `youtu.be/ID?si=…` 只取 ID；`66*2` 這種速度照原樣寫成字串 `'66*2'`。
```js
var groups=[['主日敬拜','歌羅西 3：1-4',[['心唱哈利路亞 Heart sing hallelujah','D','66*2','EzcBK0hFlBA'],['Because He lives 因他活著','D','62*2','-RoI7EbCuOU'],['He has done great thing 他成就奇事','D',78,'o1idtrFW3N8']]],['回應詩歌','',[['信靠跟隨','G',76,'9RH92wohZqM']]]];
```

## 範例 B：12/13 第二周配搭與敬拜（目前上線的版本）

```
12/13第二周配搭與敬拜時間如下~
週日(12/13)上午8:30練習,9:45會前敬拜,10:00主日敬拜,11:40 feedback

主題: 歡慶/獻上

曲目如下:
會前敬拜
(詩篇103:2 我的心哪，你要稱頌耶和華，不可忘記他的一切恩惠。
詩篇103:3 他赦免你的一切罪孽，醫治你的一切疾病。)
(Bethel	He has done great things祂成就奇事D[156])
https://www.youtube.com/watch?v=o1idtrFW3N8

主日敬拜
宣告經文
賽9：6因有一嬰孩為我們而生；有一子賜給我們。政權必擔在他的肩頭上；他名稱為奇妙策士、全能的神、永在的父、和平的君。
7 他的政權與平安必加增無窮。他必在大衛的寶座上治理他的國，以公平公義使國堅定穩固，從今直到永遠。萬軍之耶和華的熱心必成就這事。

10000reasons	為你聚集Here for You G[170](前奏I -15．515 I 麻煩EG彈)
https://www.youtube.com/watch?v=dtj-G1gKnD8

Bethel Sing His Praise Again更多讚美祂D[132] (前奏I 31313131 I 41414141 I 31313131 I 31312121 I麻煩EG彈)
https://www.youtube.com/watch?v=8mZFbCdLGCw

新靈92 齊來敬拜D[132](直接versus1)
https://www.youtube.com/watch?v=FbzaodEL-bQ

Elevation Worship 配得Worthy D[135](只跑Chorus&Bridge)
https://www.youtube.com/watch?v=Ak5WTb-mgeA

Martin Smith	Obsession戀慕D[暫定77](只跑Chorus&Bridge)
https://www.youtube.com/watch?v=J6xF3gC1CXk

樂手配搭
小幫手：宸安
主領：伯宣
BGV：月禪
AG：伯宣
EG：知予
鼓：宸安
音控：(現場(線上))志翔
投影：彥宏

謝謝大家~
```

對應（見目前的 `index.html`）：
- 會前敬拜：經文去掉外層括號；歌名外層括號也去掉。
- 曲目格式是 `歌名Key[BPM](備註)`：Tab 換成空格，英文和中文黏在一起時補空格（`things祂成就奇事` → `things 祂成就奇事`），Key 與 `[BPM]` 拆開。
- 「宣告經文」是標題，不放進經文內容。
- `音控：(現場(線上))志翔` → `音控（現場／線上）：志翔`。
- 「謝謝大家~」等寒暄不放進網頁。
- 最後一首 `D[暫定77](只跑Chorus&Bridge)`：速度 77，備註寫成「暫定（只跑Chorus&Bridge）」（使用者確認過）。BPM 括號裡的文字移到備註。

## 範例 C：12/20 聖誕節慶（A／B 兩組、只有預備時間）

```
12月第3週主日 聖誕節慶敬拜配搭時間
10/20（日）本週有兩part敬拜，故時間安排如下：
7:40 假設樂器
8:00 Sound Check
B組曲目練習
8:50 ～09:00
A組主領 Sound Check
A組曲目練習

A組曲目：
心唱哈利路亞 Heart sing hallelujah （D, 66*2)
https://youtu.be/EzcBK0hFlBA?si=RsrGelz56pvHm12Y
Because He lives 因他活著 （D, 62*2)
https://youtu.be/ukg2YRIsHWA
He has done great thing 他成就奇事 （E, 78)
https://youtu.be/o1idtrFW3N8?si=KL2edSLY2k8rkcyM
B組曲目：
1.喔聖善夜(O holy night) Ab 6/8 72
https://youtu.be/izx1P9jvLw0?si=To7nZkC3dGCw98C_
2.齊來崇拜(O come all ye faithful) Ab 66*2
https://youtu.be/2bWy89syvTg?si=ElM0ynacCq51v3Qc
3.新生王(newborn king) E 120
https://youtu.be/Ag4a6hZIRi8?si=czQ32XZQ2tzwZnAR

服事同工
小幫手：彥宏
主領A組：小昭、致為
主領B組：詩雅、世平
Vocal：
E.Guitar：知予
Guitar：伯宣
Bass ：千蕙
Percussion/SPD：
鼓：宸安
Keyboard ：群恩
MD: 知予
音控現場：志翔
音控線上：偉婷
投影：彥宏
```

這則有好幾處要先問（使用者確認過的答案）：
- 標題寫 12 月、內文寫「10/20」→ 是 12/20 的筆誤。
- 「假設樂器」→「架設樂器」。「8:50～09:00」只有 10 分鐘不合理 → 改成 8:50～10:00。
- 分組名稱寫成「A組（小昭、致為）」「B組（詩雅、世平）」，依主日順序先 A 後 B（練習順序是先 B 後 A，不影響網頁順序）。編號接續（A 1–3、B 4–6），B組不從 1 重新編號。
- `Ab 6/8 72`：Key `Ab`、速度 72，拍號放備註「6/8 拍」。B組歌名外的英文括號照原樣保留。
- 「Vocal：」「Percussion/SPD：」後面沒人 → 整行拿掉。
- 沒有主題、沒有經文：拿掉主題行，兩組經文欄留空字串。副標用「12月第3週主日 聖誕節慶敬拜配搭」。
