# 教材對照與來源紀錄

[English](../../en/docs/evidence.md) · [简体中文](../../docs/evidence.md) · **繁體中文**

上期查核窗口截至 2026-12-01 24:00（台北時間）。余温原文與第四至第六式的條文於 2026-12-02 補查。[返回十一式](../README.md)

這份對照從原課程的四份 PDF 追溯每一招的出處。讀者可以先查頁碼看原作者怎麼說，再沿右欄連結查政策、產品機制與事件紀錄。[課程文字稿](course-text.md)

正式課程採《Claude 保號 11 式》26 頁錄課文稿，各式頁首註明該 PDF 的實際頁碼。下表的頁碼對應其他配套教材。[十一式正式講稿](../README.md#lessons)

## 十一式的紙本出處與修訂依據

頁碼由各 PDF 第一頁起算。「專欄」指《小报童11篇专栏正文》，「講義」指《学生讲义》，「檢查表」指《检查表》。以下頁碼指各招正文。專欄第 1 頁及講義第 1–2 頁另有全課目錄。

| 原招與問題 | 專欄／講義／檢查表（頁） | 原教材觀點與本版採用依據 |
| --- | --- | --- |
| 01 金鐘罩 · 租支援地區的電腦，能否取得使用資格？ | 2–3／2／1 | 保留註冊前核對服務地區與帳號持有人的提醒。依政策核對實際使用地點、組織條件。遠端主機的地址只能證明主機所在位置。[地區政策](https://www.anthropic.com/legal/supported-regions) |
| 02 看破 · 「上千萬」是多長期間的數字？ | 3–4／2／7 | 講師把不同時期的社群消息整理成四段。官方透明度報告提供半年度總數。讀數時須保存期間、計數單位與分母；同一時期的申訴及撤銷總量，無法用來計算特定讀者獲復權的機率。[透明度報告](https://www.anthropic.com/transparency/system-trust-reporting) |
| 03 讀心術 · 政策是否承諾三次警告？ | 4–6／2–3／7 | 沿用查原文、生效日期及適用對象的方法。官方頁列舉可能的停權原因和申訴途徑；其中沒有保證先警告幾次，也沒有承諾依「警告、限流、暫停、終止」逐級處理。[處分與申訴](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [官方變更說明](https://claude.com/changelog/cyber-safeguards-cryptanalysis) |
| 04 閉氣功 · DNS、WebRTC 和瀏覽器設定各能解釋什麼？ | 6–7／3／2 | 保留網路、瀏覽器、用戶端的排查順序。出口 IP、代查網域的 DNS 解析器、裝置時區描述不同環節。工具分數只反映該次檢測及其算法。[水獺工具說明](https://shuita.xyz/check) · [七個工具](lessons/lesson-04.md#network-tools) · [判讀依據](#network-readings) |
| 05 定身術 · 換網路後，舊的「住宅」標籤或評分還適用嗎？ | 7–8／3／3 | 原課程測過單一台灣線路；可留存日期、網路類型與測量結果供排錯。供應商使用不同資料和刻度，原課程所提分數區間欠缺 Anthropic 將其用作登入門檻的證據。[MaxMind 定位精度](https://support.maxmind.com/knowledge-base/articles/maxmind-geolocation-accuracy) · [工具量表](#network-readings) |
| 06 三花聚頂 · 收不到簡訊、刷卡失敗及申請退款，應找誰？ | 8–10／3–4／3–4 | 保留可持續使用的信箱和手機。電話類型、帳單地址、發卡國由各服務規則決定，拒付原因應依付款通知和銀行紀錄核對。原教材提到的單一卡商與價格僅反映當時經驗。退款按實際購買管道分流。[手機驗證](https://support.claude.com/en/articles/8287232-verify-your-phone-number) · [刷卡失敗](https://support.claude.com/en/articles/9402418-why-was-my-card-declined) · [購買與退款](incident.md#refund-channels) · [iOS 扣款後恢復購買](https://status.claude.com/incidents/69zc2j27fhhf) |
| 07 別走火入魔 · 看到用量提示或 API 429，什麼時候能再用？ | 10–11／4／4 | 原教材提醒讀者留意入口及重設時間。個人方案依設定頁查用量；API 要讀錯誤正文及標頭，才能區分短時速率和組織每月支出上限。每日聊天條數不能代替這些訊息。[方案用量](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [API 限額](https://platform.claude.com/docs/en/api/rate-limits) · [429 判讀](incident.md#api-429) · [Ultra 五小時上限的適用範圍](https://claude.com/changelog/ultra-plan) |
| 08 過關斬將 · 身分驗證、警告和停權各如何處理？ | 11–12／4／5 | 保留在產品內啟動驗證、記錄通知和提交時間的做法。原教材列舉的升級、新購、更換卡片及環境變動，是課堂觀察。個案應依本人看到的提示，決定要完成驗證還是對處分提出複查。[身分驗證](https://support.claude.com/en/articles/14328960-identity-verification-on-claude) · [處分與申訴](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) |
| 09 洗髓經 · 換機、停權、刪除帳號各要保留什麼？ | 12–14／4／6 | 保留換機先備份，再登出舊裝置的順序。有處分爭議時用受影響的原帳號申訴；清理本機無法更動平台處分。刪除帳號不可復原，應先決定是否需要匯出資料。[處分後可辦事項](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [永久刪除](https://support.claude.com/en/articles/9028421-delete-your-claude-account) |
| 10 破迷陣 · 十次轉貼代表幾個獨立個案？ | 14–15／4–5／6–7 | 保留教材五問：原始來源、日期、樣本、條件及反例。第二式與本式重述的兩名學員是同一組故事；當事人貼文和引用它的十篇轉貼仍只有一個原始來源。[跨站案例及證據界線](community.md) |
| 11 養氣功 · 註冊後應何時訂閱或使用 Claude Code？ | 15–16／5（第 6 頁另有摘要）／1–2（第 7 頁另有收尾自問） | 原課程安排十四天的學習日曆。查到的條款、用量與帳務文件沒有把第幾天付費或每天對話數列為條件。保留日期、錯誤原文及處理結果三欄作個人紀錄。[個人條款](https://www.anthropic.com/legal/consumer-terms) · [方案用量](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [帳務](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) |

### 《Day 0–14 工作表》頁碼

這份四頁工作表是第十一式的實作材料。第 1 頁概覽註冊日、第 1–3 天、第 4–7 天、第 8–14 天的原課程安排。第 2–3 頁按日記錄使用和異常；第 3–4 頁列出異常時的處置，第 4 頁供讀者復盤。若遇到驗證、限流或扣款問題，可在當天記下產品、通知原文和處理結果，再循第六至八式查證。政策條件有變時，依當時的官方頁面更新紀錄。[自查與事件紀錄](incident.md)

## 指定網站與跨站查證

| 來源 | 本次讀到的內容 | 引用界線 |
| --- | --- | --- |
| [水獺檢測頁與 FAQ](https://shuita.xyz/check) | 閱讀工具首頁及展開的 FAQ。網路五項與本機八項分開評分，各為 0–100。網站亦提供訂閱比價入口。 | 引用站方對工具用途與盲點的說明。沒有執行讀者端檢測，也沒有帳號處分資料可用來驗證分數。 |
| [指定 X 搜尋](https://x.com/search?q=claude&src=typed_query) | 2026-12-01 登入後已讀取 Top 熱門結果，另以中英文查詢開啟停權、復權和驗證相關原帖。 | 搜尋頁混有產品公告、廣告和個人經驗。具體貼文、證據限制與跨站對照見[社群查證筆記](community.md)。 |
| [Claude Code 團隊成員的 X 貼文](https://x.com/trq212/status/2072079729331777817) | 作者說明當時的一項防濫用實驗、回退變更與預計發布時間。 | 能引用當時所述處置；實際發布時點及現行規則需要另外查證。 |
| [Claude Code GitHub 回報 #80918](https://github.com/anthropics/claude-code/issues/80918) | 發文者表示帳號收到復權通知後仍無法登入。 | 單一當事人回報。適合提醒讀者保存通知時間與實際結果，原始停權成因仍未知。 |
| [MaxMind 對定位誤差的解釋](https://support.maxmind.com/knowledge-base/articles/maxmind-geolocation-accuracy) | 資料供應商說明行動網路、資料來源與代理出口會影響地理定位。 | 用來解釋 IP 查詢的侷限。Anthropic 實際採用哪家資料以及如何判斷個案仍未知。 |
| [Anthropic 透明度報告](https://www.anthropic.com/transparency/system-trust-reporting) | 報告列出 2026 上半年的停權、申訴與撤銷件數。 | 引用時必須附統計期間。這些總數不足以還原單一事件、推算誤封率或預測某人的申訴結果。 |

<a name="yuwen-x"></a>

## 余温的 X 長文與第四至第六式查核

余温（@gkxspace）的長文由 X 顯示發表於 **2026-09-21**，作者在正文標記上次更新為 **2026-11-10**。本次於 2026-12-02 查閱 X 原文。作者回顧數次遭停權後調整設備、網路與帳務的經過，也收錄其他作者的建議及部分含推薦參數的產品連結。[余温 X 原文](https://x.com/gkxspace/status/2101993381303820704)

| 對應章節 | 作者看到了什麼，或如何解釋 | 官方條文與讀者可核對的事 |
| --- | --- | --- |
| [第四式 · 網頁與 WebRTC 的讀數](course-text.md#course-04) | **個人測試。** 作者說同一次排查中，網頁出口查詢和 WebRTC 顯示不同的公開 IP。這只記錄了該次測試。 | 出口 IP、DNS 和 WebRTC 各自反映不同的連線環節。服務地區政策看操作者的實際所在地，並涵蓋適用的組織條件；時區設定或遠端主機的出口無法證明個人所在地。政策頁標示 2026-11-12 生效。[WebRTC 技術說明](https://www.rfc-editor.org/rfc/rfc8828.html#section-3) · [支援地區政策](https://www.anthropic.com/legal/supported-regions) |
| [第五式 · 線路、裝置與登入](course-text.md#course-05) | **作者偏好與推測。** 他偏好自管線路，把共享出口、時區和裝置等視作可能的停權因素。文章沒有提供平台的個案原因或對照測試。 | Claude 可使用同一信箱跨裝置登入。會話頁的位置以 IP 估計，可用裝置、瀏覽器與最近活動時間辨認工作階段。查到的官方文件未把固定或住宅 IP、特定時區或清理本機資料列為恢復帳號的條件。收到停用通知時，從原帳號查看申訴選項。[跨裝置登入](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) · [查看登入工作階段](https://support.claude.com/en/articles/13124001-managing-your-active-sessions) · [官方申訴流程](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) |
| [第六式 · 信箱、門號與付款](course-text.md#course-06) | **作者的做法。** 作者說他曾用 Gmail 註冊，並談到個人偏好的門號與卡片。對其他信箱或卡片能否使用的推測，沒有逐一核實。 | 官方提供 Google 登入及電子郵件登入。新帳號須使用支援地區合格且可收簡訊的號碼。個人條款要求完整、正確的帳單資訊。網頁刷卡時，帳單地址須與銀行留存資料相符，帳單地址所在國與發卡國也須一致且受支援；行動商店支付則依原購買管道。[登入說明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) · [手機驗證](https://support.claude.com/en/articles/8287232-verify-your-phone-number) · [個人條款](https://www.anthropic.com/legal/consumer-terms) · [付款與拒付](https://support.claude.com/en/articles/9402418-why-was-my-card-declined) · [訂閱帳務](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) |

<a name="network-readings"></a>

## IP 檢測結果的判讀依據

2026-12-01 核對七個工具的公開頁面與說明。這裡記錄各站能回答的問題，未採集讀者裝置的 IP 或測值。[返回第四式工具對照表](lessons/lesson-04.md#network-tools)

- **兩站都給 80 分，意義可能相反。** Net.Coffee 的高分代表站方給予較高信任，Scamalytics 的高分代表它估計詐欺風險較高。後者可能參考相關網段的紀錄。共用公開 IPv4 的訂戶也可能有多位，僅憑這個位址無法辨認是哪位訂戶做過哪件事。[Net.Coffee](https://ip.net.coffee/claude/) · [Scamalytics 計分方式](https://www.scamalytics.com/products/) · [RFC 6269 第 12 節](https://www.rfc-editor.org/rfc/rfc6269.html#section-12)
- **網頁出口與 DNS 解析器顯示不同城市。** IP 定位是對網路位址的估算。網站收到網頁請求時看到連線出口，DNSLeakTest 另行發出查詢，用來辨認處理該查詢的解析器。兩個欄位可以對應不同網路。要判斷有沒有偏離預期，先確認該裝置原本應使用的 DNS 服務。[IPinfo 定位說明](https://support.ipinfo.io/hc/en-us/articles/30792505100050-What-is-IP-Geolocation) · [DNSLeakTest 測試原理](https://dnsleaktest.com/what-is-the-difference.html)
- **同一個畫面可能列出多種位址。** IPLeak 分列網頁連線和 WebRTC 可見的位址，CleanIP 也標示哪些欄位來自直接觀測、哪些屬於推測。若用 IPFinal 的 Claude 專頁，結果對應當次連到的測試節點。核對帳號使用地區時，仍應查 Anthropic 公布的適用條件。[IPLeak](https://ipleak.net/) · [WebRTC 位址說明](https://www.rfc-editor.org/rfc/rfc8828.html#section-3) · [CleanIP](https://cleanip.io/who-am-i) · [IPFinal Claude 專頁](https://ipfinal.com/claude/) · [官方支援地區](https://www.anthropic.com/legal/supported-regions)

## 附件保留了哪些內容

- **四份 PDF，共 33 頁。** 學生講義（6 頁）提供章節骨架；十一篇專欄（16 頁）提供案例說法；檢查表（7 頁）和 Day 0–14 工作表（4 頁）提供讀者要做的決策。當講義寫「經驗」而檢查表寫成「必須」，本版回頭查政策，只保留有出處的要求。
- **圖卡與簡報。** 19 張 PNG 包含十一張章封、七張引入圖及一張母片。ZIP 內的十一張章封與外層相同。章封提供招式名稱；來源介紹圖將官方、社群與台灣單一線路實測區分，這個差異保留在表中。
- **書面查核範圍。** 本輪逐章對照使用四份 PDF 及既有公開稿。原作者確認錄音與文件內容相同，因此以書面教材核對章節和頁碼。
- **聊天備份。** 25 份聊天跨越 Claude 與其他主題，另有記憶及個人設定檔。與本題直接相關的討論集中在養號建議、台灣網路環境、社群貼文解讀及帳號驗證。相同建議在聊天、簡報和專欄重複，只算同一條線索。其他平台的規則、個人檔案與課程商業規劃均未作為 Claude 規則的證據。

## 怎麼提交勘誤

在專案的 Issue 或 Pull Request 附上**招式編號、原句、建議改文、一手來源連結及查閱日期**。個案請標明產品與方案，例如個人網頁版或 Console API；若官方頁面因地區而異，也請寫明所見版本。個人申訴請走官方私密管道，公開勘誤只需要遮蔽個資後的必要資訊。
