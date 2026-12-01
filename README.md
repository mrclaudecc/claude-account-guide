# Claude防封號11式

![台灣克勞德先生的 Claude 防封號 11 式橫幅，涵蓋註冊準備、日常排查與帳號復原](docs/assets/claude-account-guide-banner.png)

Claude 顯示用量已滿，先看用盡的是五小時還是整週額度，以及那一欄的重設時間。畫面若寫著帳號已停用，則要從原帳號申請複查。從這一行字開始，就能決定下一步該等、該查帳單，還是該聯絡支援。

這是一份寫給中文讀者的獨立指南，適用於 Anthropic 官方支援的國家和地區。十一式沿用原課程的章名，涵蓋註冊、日常使用與帳號復原。指南以繁體中文撰寫，十一章課文與每日專欄採用簡體中文。

遇到「收到復權信，但不能傳訊息」或「扣款後仍是 Free」，可直接查[社群原帖與排查方式](docs/community.md)。

想從頭讀，可以從遠端工作、手機驗證和付款的實際情境入手。每章附官方出處，查證頁也列出原教材頁碼。[十一章課程專欄](docs/course-text.md) · [逐章核對教材](docs/evidence.md)

<a name="daily"></a>

## 每日專欄｜Claude 帳號觀察

**[2026 年 12 月 1 日｜苹果收了钱，Claude 开通了吗？](docs/daily-2026-12-01.md)**　同一天，兩位 Apple 訂閱用戶一位仍在等退款，一位完成驗證後已能使用。另一位讀者回到前一天的帖子，補上退款到帳、帳號仍可使用 Free 的結局。本期也追蹤了 Mac 版 Office 外掛事件結案，以及新版 Claude Code 能辨認的支出上限錯誤。

每期以台北時間一個完整日為範圍，標出官方公告、當事人後續與當天能查到的來源。

## 現在用不了，先找你的情況

| 你看到什麼 | 先做什麼 |
| --- | --- |
| 只有一個問題被拒答，仍能開啟其他對話 | 核對使用政策與請求內容，見[第三式](#form-03)。 |
| 訊息有額度重設時間，或提示這串對話太長 | 打開「設定 → 用量」，或把工作摘要帶到新對話，見[第七式](#form-07)。 |
| 新裝置收不到登入信、連結打不開 | 檢查原信箱、垃圾郵件與服務狀態，見[第五式](#form-05)。 |
| 同一時間手機能開 Claude，公司電腦或遠端主機卻連不上 | 在出問題的裝置上核對出口與 DNS，見[第四式的工具對照表](#form-04)。 |
| 卡片遭拒、續訂失敗或帳號變回免費版 | 確認原購買管道、帳單與銀行驗證，見[第六式](#form-06)。 |
| 收到復權信後仍不能聊天，或只有 Claude Code 無法使用 | 分別確認網頁、新對話、受影響的產品及目前方案，記下各自提示。[復權後的自查表](docs/incident.md#check-restored) |
| 多個功能同時出錯，畫面沒有帳號處分通知 | 查看使用的產品及相同時段有無公告。[Claude 狀態頁](https://status.claude.com/) |
| 收到身分驗證、警告、帳號停用或組織暫停通知 | 按通知類型處理，見[第八式](#form-08)。[事件紀錄與申訴範本](docs/incident.md) |

<a name="form-01"></a>

## 第一式・金鐘罩｜先確認人在合規地區

本指南所說的「合規地區」指 Anthropic 官方支援的國家和地區。註冊、日常使用或出差前，請查核本人當下或將前往的實際所在地。公司與組織還須核對註冊地、總部及多數所有權或控制關係。使用遠端電腦時，操作者也要按自己的實際所在地確認資格。[支援地區政策與完整名單](https://www.anthropic.com/legal/supported-regions)

<a name="form-02"></a>

## 第二式・看破｜讀懂「封了多少帳號」

看到「一次封了上千萬帳號」，先找報告的起訖日。Anthropic 列出的 1,140 萬個停權帳號涵蓋 **2026 年 1 月至 6 月**。同一期間另列約 39.8 萬件申訴、4.2 萬件撤銷處分。報告沒有給出你的帳號所屬族群、個案成因或每件申訴的對應關係，這些數字無法回答「我被誤封的機率是多少」。[Anthropic 透明度報告](https://www.anthropic.com/transparency/system-trust-reporting)

<a name="form-03"></a>

## 第三式・讀心術｜看條款與通知原文

個人帳號由本人使用，註冊資料應正確且保持更新。兩位同事若都需要長期使用，Team 可以各配一個具名席位。遇到模型拒答，先檢查這項請求是否符合使用政策；若收到正式警告，依通知檢視相關行為。官方說明列舉多次違反使用政策、從不支援地區建立帳號及違反條款等原因，沒有承諾每人先收到固定次數的警告。[個人條款](https://www.anthropic.com/legal/consumer-terms) · [使用政策](https://www.anthropic.com/legal/aup) · [Team 席位](https://support.claude.com/en/articles/12004354-purchase-and-manage-seats-on-team-plans) · [官方處分說明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

<a name="form-04"></a>

## 第四式・閉氣功｜把網路檢測用在連線排錯

「公司電腦連不上，手機卻能用」值得檢查網路。水獺會把出口地區、IP 類型、DNS、WebRTC 與服務連通性列成一組，另外檢視時區、語言等本機特徵。兩組分數由該站計算，FAQ 也說明它看不到帳號歷史、付款來源或使用內容。記下哪項連線失敗、發生時間和當時使用的網路，就足以開始向網管查詢；分數本身無法預測 Claude 的停權決定。[水獺檢測與 FAQ](https://shuita.xyz/check) · [Claude 狀態頁](https://status.claude.com/)

### 依症狀選 IP 測試工具

如果你從筆電操作遠端 Mac，請在**出問題的那台裝置**開測試頁。在筆電開 IPinfo，看到的是筆電瀏覽器連到該站的出口。在遠端 Mac 開，看到的是遠端瀏覽器的出口。若故障只發生在 Claude Code，請另外記下終端機的錯誤原文，瀏覽器和終端機可能使用不同的代理設定。

| 你想查什麼 | 工具 | 怎麼讀結果 |
| --- | --- | --- |
| 這個瀏覽器從哪個網路連出去？ | [IPinfo](https://ipinfo.io/what-is-my-ip) | 看公開 IP、國家與自治系統編號（ASN，可用來查是哪個網路在公告這段位址）。城市是資料庫估計值。 |
| 只有 Claude 相關網址打不開？ | [Net.Coffee Claude 檢測](https://ip.net.coffee/claude/) | 先看哪個網域的連通性測試失敗。站方的「信任分」越高，代表它對這個環境的評價越高。 |
| 想查某個公開 IP 的詐欺風險評價？ | [Scamalytics](https://scamalytics.com/) | 輸入想查的公開 IP。分數越高代表站方評估的詐欺風險越高。80 分不能解讀成 80% 的 Claude 停權機率。 |
| 公司指定的 DNS 有沒有處理這次查詢？ | [DNSLeakTest](https://dnsleaktest.com/) | 執行 Standard test，將列出的 DNS 解析器與公司網管提供的預期結果比對。同一服務可能列出多台解析器。 |
| IPv4、IPv6 或 WebRTC 顯示了哪些位址？ | [IPLeak](https://ipleak.net/) | 分別看網頁連線、DNS 與 WebRTC 欄位。WebRTC 出現私有位址或以 `.local` 結尾的名稱，本身不足以證明另一個公開出口外洩。 |
| 網站讀得到哪些連線與瀏覽器資料？ | [CleanIP「網站眼裡的你」](https://cleanip.io/who-am-i) | 分開看網站直接讀到的資料，例如請求標頭，以及根據多項訊號推測的網路環境。 |
| 同一台裝置連不同站點，出口是否相同？ | [IPFinal](https://ipfinal.com/) | 比對各目標節點回報的出口與 IP 版本。記下有差異的目標、測試時間，以及是哪一項失敗。 |

向網管或主機商回報時，寫清楚裝置、網路、測試時間與時區、失敗的網域及錯誤原文。例如「09:10 UTC，遠端 Mac 的瀏覽器開不了 Claude，同時手機行動網路可開」。在公開 Issue 貼圖前，遮蔽完整 IPv4／IPv6、內部 DNS 位址與帳號資料。[分數、DNS 與共享 IP 的判讀依據](docs/evidence.md#network-readings)

余温在 X 記錄過一次網頁與 WebRTC 顯示不同公開位址的測試。兩種讀數可用來排查連線。判定能否使用 Claude 時，仍按實際所在地與適用的組織條件查官方地區政策。[作者個案與查核](docs/evidence.md#yuwen-x) · [支援地區政策](https://www.anthropic.com/legal/supported-regions)

<a name="form-05"></a>

## 第五式・定身術｜換網路、換裝置，先核對登入紀錄

在手機或新電腦上，用原本的電子郵件登入同一個帳號。若在電腦要求登入信、改用手機開啟，依信中的流程把驗證碼輸回原本的電腦。若「設定 → 帳號」列出陌生裝置，可終止該工作階段。地點是按 IP 估算的，行動網路與公司網路可能顯示別的城市。查到的官方指引支援跨裝置登入，沒有把購買固定 IP 或住宅線路列為必要條件。[登入與跨裝置說明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) · [查看登入裝置](https://support.claude.com/en/articles/13124001-managing-your-active-sessions) · [MaxMind 對定位誤差的說明](https://support.maxmind.com/knowledge-base/articles/maxmind-geolocation-accuracy)

余温偏好自己管理線路，並推測共享 IP 或時區可能影響停權。這是由個人與社群經驗提出的判斷。看到不熟悉的登入城市，先用裝置、瀏覽器與最近活動時間辨認該工作階段。[作者個案與查核](docs/evidence.md#yuwen-x)

<a name="form-06"></a>

## 第六式・三花聚頂｜逐項核對信箱、電話與付款

信箱要能持續收信。新建帳號需使用支援地區、能收簡訊的電話號碼完成驗證。官方列明 VoIP、Google Voice 與市話皆不適用。若刷卡失敗，確認帳單地址與銀行留存資料相符，且帳單地址所在國與發卡國一致並受支援，再看是否已完成銀行要求的 3D Secure 驗證。若從手機商店訂閱，從原商店查看付款狀態。需要退款時，iOS 訂單由 Apple 審核，Google Play 訂閱可聯絡 Claude 支援查詢資格。[各管道的退款入口](docs/incident.md#refund-channels) [手機驗證](https://support.claude.com/en/articles/8287232-verify-your-phone-number) · [刷卡失敗排查](https://support.claude.com/en/articles/9402418-why-was-my-card-declined) · [訂閱帳務說明](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs)

余温所用的 Gmail、美國門號與付款服務，是他的個人選擇。官方提供 Google 登入及電子郵件登入；新帳號驗證適用能收簡訊的支援地區合格門號。付款請填銀行留存的實際帳單地址，並按網頁或原商店查帳務。[作者個案與查核](docs/evidence.md#yuwen-x) · [官方登入方式](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)

<a name="form-07"></a>

## 第七式・別走火入魔｜額度、對話長度與 API 要分開查

使用 Claude 網頁或 App 時，看到重設時間就到「設定 → 用量」核對；只有一串對話過長時，整理已知條件與進度，帶到新對話繼續。開發者收到 API 的 HTTP 429，先讀錯誤正文。短時限流若附 `retry-after`，至少等待指定秒數；組織達到用量層級的月度支出上限，同樣可能收到 429，此時應查消息裡的恢復日期及組織限額。[429 判讀表](docs/incident.md#api-429) 接第三方工具時，先確認它使用的授權及計費途徑。官方列出 Console API 金鑰、支援的雲端及連結計費等方式，部分開啟用量點數的訂戶也可能獲准使用特定工具。不要把個人登入憑證交給他人代接。[用量與長度限制](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [API 限流](https://platform.claude.com/docs/en/api/rate-limits) · [訂閱與第三方工具](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)

如果已啟用使用點數，方案內額度用盡後可能轉為按量計費。購買或自動加值前，可核對點數到期日與居住地適用條件。[第七章的點數說明](docs/course-text.md#course-07)

<a name="form-08"></a>

## 第八式・過關斬將｜依畫面完成驗證或提出申訴

收到身分驗證要求時，從 Claude 產品內的提示進入合作方 Persona 的流程。個人驗證要備妥政府核發的實體照片證件，流程也可能要求即時自拍。若收到警告且認為有誤，依官方說明頁的「Warnings」段落聯絡安全團隊。若帳號明載已停用且你認為有誤，登入**收到通知的那個帳號**，從受限頁送出申訴。組織若被暫停，依組織提示選「Request a review」。寫下時間、產品、提示原文和你請求複查的具體事實。證件只提交給官方指定的驗證流程，公開討論時請移除個資。[身分驗證說明](https://support.claude.com/en/articles/14328960-identity-verification-on-claude) · [申訴流程](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [帳號申訴入口](https://claude.ai/restricted)

<a name="form-09"></a>

## 第九式・洗髓經｜換機前保存資料，發現陌生登入就撤銷

準備更換電腦時，先從網頁或桌面版的「設定 → 隱私」匯出個人資料，另行保存上傳過的原始檔。若懷疑共用電腦上還留著登入狀態，可從網頁版「設定 → 帳號」登出所有工作階段。用過 API 的人還要另行撤銷疑似外洩的金鑰。若帳號已停用，保留當下通知，從原帳號查看可用的匯出及申訴選項。刪除帳號後無法復原。仍希望使用原帳號時，應選申訴。[停權後三個選項](docs/incident.md#account-options) [資料匯出範圍](https://support.claude.com/en/articles/9450526-export-your-claude-data) · [登出所有工作階段](https://support.claude.com/en/articles/10310342-how-do-i-log-out-of-all-active-sessions) · [帳號停用後的選項](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

<a name="form-10"></a>

## 第十式・破迷陣｜遇到矛盾說法，找當事人、日期與產品

同一句「這樣用會被封」，可能指不同版本的 Claude Code、網頁訂閱或 API。2026 年 7 月 1 日（UTC+08:00），一位 Claude Code 團隊成員在 X 說明，一項針對未授權轉售與模型蒸餾的實驗已合併回退變更。另一位使用者在 GitHub 回報，收到復權通知後仍看到停用訊息。前者有具體版本背景，後者能證明有人回報這種落差；兩者都沒有公布通用風控公式。碰到類似貼文，先記錄它能回答的那一個問題。[X 原文](https://x.com/trq212/status/2072079729331777817) · [GitHub 當事人回報](https://github.com/anthropics/claude-code/issues/80918)

<a name="form-11"></a>

## 第十一式・養氣功｜把十四天工作表改成自己的使用紀錄

不用為了「養號」每天湊訊息數。第一次使用時，確認所在地、信箱與帳號歸屬；考慮付費時，依工作需要選方案、核對購買管道；遇到錯誤時才記錄時間、提示與處理結果。原教材的 Day 0–14 可以作為複查提醒。本次查到的官方資料沒有把帳齡滿十四天、每日對話配額或固定升級日列為免停權條件。[支援地區政策](https://www.anthropic.com/legal/supported-regions) · [用量如何計算](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [可複製的自查表](docs/incident.md)

## 查證與勘誤

想追查某條建議的來歷，或提供有新文件支持的更正，可查看[教材對照與來源紀錄](docs/evidence.md)。若是個人帳務或停權，請使用[官方支援](https://support.claude.com/en/articles/9015913-how-to-get-support)。

## 授權

本指南、每日專欄、查證整理、自查表與課程文字稿的原創文字採用 **CC BY 4.0**。分享或改作時，請標示作品名稱與作者 mrclaudecc，附上原始頁面及授權連結，並註明是否改過。外部引用與第三方商標的權利由各自的權利人保有。[授權全文](LICENSE) · [繁體中文授權摘要](https://creativecommons.org/licenses/by/4.0/deed.zh-hant)
