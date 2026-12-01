# 教材對照與來源紀錄

最近查核於 2026-12-01。[返回十一式](../README.md)

「苗頭可疑」和「官方列為停權原因」之間，需要能指向該結論的證據。以下記錄每一式取自哪個原始問題、公開文件能回答到哪裡，方便讀者在政策更新後重新核對。

## 教材怎麼讀

| 原教材與常見疑問 | 本版查核結果 | 可重查的來源 |
| --- | --- | --- |
| 01 金鐘罩：租支援地區的設備就能取得使用資格？ | 現行政策明列人的實際所在地與組織條件。遠端設備的位置只能說明設備在哪裡。 | [支援地區政策](https://www.anthropic.com/legal/supported-regions) |
| 02 看破：「上千萬」是單日封號數？ | 透明度報告給的是半年總量。轉貼若省略期間，就改變了原數字的意思。 | [透明度報告](https://www.anthropic.com/transparency/system-trust-reporting) |
| 03 讀心術：三種原因、三次警告，是固定程序？ | 說明頁列出可能原因與救濟途徑。列舉不能證明原因只有三種，也推不出「三振」門檻。 | [處分與申訴](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) |
| 04 閉氣功：DNS、WebRTC 或時區異常，帳號就有危險？ | 檢測站解釋當下網路與裝置環境。其公開說明沒有驗證這些結果能預測哪個帳號會被停用。 | [水獺 FAQ](https://shuita.xyz/check) · [七個工具的用途](../README.md#form-04) · [判讀依據](#network-readings) |
| 05 定身術：固定 IP、特定業者或「住宅」標籤能保號？ | 課程線路測值是特定網路、特定時間的結果。IP 定位供應商也說明誤差來源與代理出口限制。 | [MaxMind 定位說明](https://support.maxmind.com/knowledge-base/articles/maxmind-geolocation-accuracy) |
| 06 三花聚頂：信箱、電話、信用卡是否都得同一國？ | 手機驗證和信用卡付款各有明文條件。查到的文件不足以支持三者必須同國，更不能由拒付推論停權。 | [手機驗證](https://support.claude.com/en/articles/8287232-verify-your-phone-number) · [卡片被拒](https://support.claude.com/en/articles/9402418-why-was-my-card-declined) |
| 07 別走火入魔：高用量提示等於違規？ | 聊天用量、單一對話長度與 API 限流各有單獨的錯誤及處理方式。 | [方案用量與長度](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [API 錯誤碼](https://platform.claude.com/docs/en/api/errors) |
| 08 過關斬將：驗證身分是否代表已經停權？ | 產品可能在部分情境要求驗證；只有看到處分通知時，才按該通知判斷申訴途徑。 | [身分驗證](https://support.claude.com/en/articles/14328960-identity-verification-on-claude) · [申訴說明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) |
| 09 洗髓經：清瀏覽器或換號能恢復帳號？ | 清除本機資料無法更改平台上的帳號處分。換機用官方匯出與登出；處分有爭議可從受影響帳號要求複查。 | [匯出資料](https://support.claude.com/en/articles/9450526-export-your-claude-data) · [申訴入口](https://claude.ai/restricted) |
| 10 破迷陣：大量轉述是否代表多個獨立案例？ | 轉貼與聊天摘要可能都源自同一篇貼文。保留可讀的當事人原文、發布時間與產品名稱，再決定可採信的範圍。 | [Claude Code 團隊成員公開說明](https://x.com/trq212/status/2072079729331777817) · [使用者問題紀錄](https://github.com/anthropics/claude-code/issues/80918) |
| 11 養氣功：註冊後要等十四天才能升級嗎？ | 原教材採用 Day 0–14 與每日訊息數。查到的官方條款、方案用量與帳務文件均未把它們列作升級或免停權的條件。 | [個人條款](https://www.anthropic.com/legal/consumer-terms) · [方案用量](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [帳務](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) |

## 指定網站與跨站查證

| 來源 | 本次讀到的內容 | 引用界線 |
| --- | --- | --- |
| [水獺檢測頁與 FAQ](https://shuita.xyz/check) | 閱讀工具首頁及展開的 FAQ。網路五項與本機八項分開評分，各為 0–100。網站亦提供訂閱比價入口。 | 引用站方對工具用途與盲點的說明。沒有執行讀者端檢測，也沒有帳號處分資料可用來驗證分數。 |
| [指定 X 搜尋](https://x.com/search?q=claude&src=typed_query) | 2026-12-01 登入後已讀取 Top 熱門結果，另以中英文查詢開啟停權、復權和驗證相關原帖。 | 搜尋頁混有產品公告、廣告和個人經驗。具體貼文、證據限制與跨站對照見[社群查證筆記](community.md)。 |
| [Claude Code 團隊成員的 X 貼文](https://x.com/trq212/status/2072079729331777817) | 作者說明當時的一項防濫用實驗、回退變更與預計發布時間。 | 能引用當時所述處置；實際發布時點及現行規則需要另外查證。 |
| [Claude Code GitHub 回報 #80918](https://github.com/anthropics/claude-code/issues/80918) | 發文者表示帳號收到復權通知後仍無法登入。 | 單一當事人回報。適合提醒讀者保存通知時間與實際結果，原始停權成因仍未知。 |
| [MaxMind 對定位誤差的解釋](https://support.maxmind.com/knowledge-base/articles/maxmind-geolocation-accuracy) | 資料供應商說明行動網路、資料來源與代理出口會影響地理定位。 | 用來解釋 IP 查詢的侷限。Anthropic 實際採用哪家資料以及如何判斷個案仍未知。 |
| [Anthropic 透明度報告](https://www.anthropic.com/transparency/system-trust-reporting) | 報告列出 2026 上半年的停權、申訴與撤銷件數。 | 引用時必須附統計期間。這些總數不足以還原單一事件、推算誤封率或預測某人的申訴結果。 |

<a name="network-readings"></a>

## IP 檢測結果的判讀依據

2026-12-01 核對七個工具的公開頁面與說明。這裡記錄各站能回答的問題，未採集讀者裝置的 IP 或測值。[返回第四式工具對照表](../README.md#form-04)

- **兩站都給 80 分，意義可能相反。** Net.Coffee 的高分代表站方給予較高信任，Scamalytics 的高分代表它估計詐欺風險較高。後者可能參考相關網段的紀錄。共用公開 IPv4 的訂戶也可能有多位，僅憑這個位址無法辨認是哪位訂戶做過哪件事。[Net.Coffee](https://ip.net.coffee/claude/) · [Scamalytics 計分方式](https://www.scamalytics.com/products/) · [RFC 6269 第 12 節](https://www.rfc-editor.org/rfc/rfc6269.html#section-12)
- **網頁出口與 DNS 解析器顯示不同城市。** IP 定位是對網路位址的估算。網站收到網頁請求時看到連線出口，DNSLeakTest 另行發出查詢，用來辨認處理該查詢的解析器。兩個欄位可以對應不同網路。要判斷有沒有偏離預期，先確認該裝置原本應使用的 DNS 服務。[IPinfo 定位說明](https://support.ipinfo.io/hc/en-us/articles/30792505100050-What-is-IP-Geolocation) · [DNSLeakTest 測試原理](https://dnsleaktest.com/what-is-the-difference.html)
- **同一個畫面可能列出多種位址。** IPLeak 分列網頁連線和 WebRTC 可見的位址，CleanIP 也標示哪些欄位來自直接觀測、哪些屬於推測。若用 IPFinal 的 Claude 專頁，結果對應當次連到的測試節點。核對帳號使用地區時，仍應查 Anthropic 公布的適用條件。[IPLeak](https://ipleak.net/) · [WebRTC 位址說明](https://www.rfc-editor.org/rfc/rfc8828.html#section-3) · [CleanIP](https://cleanip.io/who-am-i) · [IPFinal Claude 專頁](https://ipfinal.com/claude/) · [官方支援地區](https://www.anthropic.com/legal/supported-regions)

## 附件保留了哪些內容

- **四份 PDF，共 33 頁。** 學生講義（6 頁）提供章節骨架；十一篇專欄（16 頁）提供案例說法；檢查表（7 頁）和 Day 0–14 工作表（4 頁）提供讀者要做的決策。當講義寫「經驗」而檢查表寫成「必須」，本版回頭查政策，只保留有出處的要求。
- **圖卡與簡報。** 19 張 PNG 包含十一張章封、七張引入圖及一張母片。ZIP 內的十一張章封與外層相同。章封提供招式名稱；來源介紹圖將官方、社群與台灣單一線路實測區分，這個差異保留在表中。
- **21 段課程錄音，合計約 66 分鐘。** 全部在本機以語音辨識轉成文字，按章與 PDF 對讀。辨識稿的英文產品名與中文同音字有誤差，因此沒有用作逐字引語。第七式有一段短檔是下課預告；第九式也有分段銜接，檔案數不代表案例數。招式名稱沿用在標題，情境及處理步驟重新撰寫。口述中的單次測試、帳號故事及工具品牌不構成獨立驗證。
- **聊天備份。** 25 份聊天跨越 Claude 與其他主題，另有記憶及個人設定檔。與本題直接相關的討論集中在養號建議、台灣網路環境、社群貼文解讀及帳號驗證。相同建議在聊天、簡報和專欄重複，只算同一條線索。其他平台的規則、個人檔案與課程商業規劃均未作為 Claude 規則的證據。

## 怎麼提交勘誤

在專案的 Issue 或 Pull Request 附上**招式編號、原句、建議改文、一手來源連結及查閱日期**。個案請標明產品與方案，例如個人網頁版或 Console API；若官方頁面因地區而異，也請寫明所見版本。個人申訴請走官方私密管道，公開勘誤只需要遮蔽個資後的必要資訊。
