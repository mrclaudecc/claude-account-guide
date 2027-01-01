# 自查表與申訴範本

[English](../../en/docs/incident.md) · [简体中文](../../docs/incident.md) · **繁體中文**

這份表可以複製到自己的筆記。帳號電子郵件、帳單和驗證資料請留在官方私密流程。[返回十一式](../README.md)

## 平時只需要記三件事

| 時機 | 自查 | 自己留存的紀錄 |
| --- | --- | --- |
| 首次使用、旅行或工作地點改變 | 看當時實際所在地及組織條件是否符合政策；確認日後能開啟登入信箱。 | 查核日期、政策連結 |
| 訂閱或更換方案 | 看購買管道、方案、續訂日期及負責付款的人；Team 使用者找管理員確認席位。 | 管道、方案、下一次扣款日期 |
| 完成重要工作或準備換機 | 把必要成果與原始附件存到自己控制的位置。在帳號設定檢視裝置，登出不再使用的工作階段。 | 最近匯出日期、仍需備份的原始檔 |

原課程的 Day 0、Day 7、Day 14 也可用作自行複查的日期。每天的聊天次數與等待天數無須記成達標條件。[用量說明](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [匯出資料](https://support.claude.com/en/articles/9450526-export-your-claude-data)

## 遇到問題時

1. **保留原文。** 記下第一次發生的日期、時間、時區、產品、方案和畫面原文。截圖先遮住電子郵件、付款資料及不相干的對話。
2. **找相符的處理管道。** 有重設時間就查「設定 → 用量」；收到扣款失敗通知就查原購買管道；多個功能都中斷先看同時段的服務狀態。若是單純收不到登入信，查垃圾郵件及公司信件隔離區。[Claude 狀態頁](https://status.claude.com/) · [登入疑難排解](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)
3. **處理明確的處分。** 收到警告且認為有誤，請使用官方處分說明頁「Warnings」段落所列的聯絡信箱。個人帳號若已停用，登入受影響帳號並使用申訴表。組織遭暫停時依畫面選「Request a review」。如果先前已收到復權通知但仍無法使用，保存通知時間、再登入的時間及當下錯誤，接續同一件支援紀錄。[官方處分與申訴流程](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [其他支援](https://support.claude.com/en/articles/9015913-how-to-get-support)

**示例（虛構）**　週二 15:20（UTC）網頁版仍可開啟舊聊天，送出新訊息時顯示用量已滿，預計 17:00 重設。17:05 可以正常送出。這份紀錄已足以歸為用量事件。若同一人之後收到帳號停用信，再為那次通知另開一筆紀錄。

<a name="refund-channels"></a>

## 有扣款、想退款或停止續訂

先打開最近一張收據，確認付款由誰經手。改用另一台手機或登入網頁，不會改變原訂單的退款管道。

這次跨年 iOS 購買故障中，官方請已扣款但仍看不到方案的讀者重新開啟 Claude，選 **Settings → Billing → Restore purchases**。若第一次未成功，等幾分鐘再試，避免重複購買。[官方事件說明](https://status.claude.com/incidents/69zc2j27fhhf)

| 收據來源 | 退款申請與查核方式 |
| --- | --- |
| Claude 網頁 | 以付款帳號登入，從帳號選單開啟 **Get help**，選 **Send us a message → Claude Refund Request**。依提示查退款資格及後續處理。[Claude 退款說明](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) |
| Apple App Store（iOS） | 用當時購買的 Apple 帳號登入，選擇 **Request a refund**、理由及 Claude 訂閱。Apple 審核並回覆。若也要停止續費，另在 Apple 訂閱管理中取消。[Apple 退款入口](https://reportaproblem.apple.com/) · [Claude 對 App Store 退款的說明](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) |
| Google Play（Android） | 聯絡 **Claude Support** 審查退款資格。訂閱已失效時，從 Google Play 收據找出 GPA 訂單號，或提供與 Google Play 綁定的電郵；這些資料只交給官方支援。若也要停止續費，另在 Google Play 管理原訂閱。[Claude 支援入口](https://support.claude.com/en/articles/9015913-how-to-get-support) · [Android 退款說明](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) |

<a name="api-429"></a>

## API 回傳 429 時，先讀哪兩項資料？

保留錯誤正文的 `message`、`error.details.error_code`（如有）和回應標頭 `retry-after`（如有）。即使同樣回傳 429 和 `rate_limit_error`，等待時間也可能從幾秒到下個月。下列判讀適用於直接使用 Claude API 的請求。[API 限額文件](https://platform.claude.com/docs/en/api/rate-limits)

| API 回應 | 下一步 |
| --- | --- |
| 訊息提到每分鐘請求數、輸入或輸出 token 數，或請求量在短時間內增長過快 | 降低發送頻率、錯開大量工作。有 `retry-after` 時，至少等待標示的秒數再重試。[速率與流量限制](https://platform.claude.com/docs/en/api/rate-limits) |
| 訊息明指組織已達 API 用量層級的**每月支出上限**；Messages API 的錯誤細碼為 `enforced_spend_limit_reached`，且沒有 `retry-after` | 請組織管理員到 Console 核對用量層級與每月上限。停止自動重試；等到次月 1 日 00:00 UTC（台北 08:00）額度重設，或由管理員依組織需要申請更高的層級。[支出上限說明](https://platform.claude.com/docs/en/api/rate-limits) |

如果只有狀態碼或只有缺少標頭的截圖，先補齊錯誤正文。組織或工作區自行設定的預算上限還可能回傳 400；Claude Code 專用工作區超過其上限，亦可能回傳帶 `retry-after` 的 429。先核對訊息寫的是哪一種上限，再決定要找組織管理員或調整請求頻率。[組織與工作區預算設定](https://platform.claude.com/docs/en/api/rate-limits)

<a name="account-options"></a>

## 停權後要複查、匯出，還是刪除？

- **希望恢復使用。** 登入收到處分的原帳號，開啟受限畫面的申訴表。若畫面指出一個組織遭暫停，在該組織項目選 **Request a review**。[個人與組織處分說明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)
- **希望保留現有資料。** 在受限畫面查可用的自助匯出選項。可匯出範圍會依處分類型而異；官方說明提醒部分資料可能受限。[停權後的匯出選項](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [匯出指引](https://support.claude.com/en/articles/9450526-export-your-claude-data)
- **確定永久離開。** 官方說明指出，刪除後無法恢復帳號、對話、專案和其他已儲存資料。需要保留的資料先匯出；若目的是請求復權，應選上面的申訴入口。[永久刪除帳號](https://support.claude.com/en/articles/9028421-delete-your-claude-account)

<a name="check-restored"></a>

## 收到復權信之後

| 檢查 | 私下記下 |
| --- | --- |
| 用收到通知的帳號登入 | 復權通知時間、登入時間、是否仍有受限提示。 |
| 開一個新對話，送出一則普通訊息 | 實際收到回覆，或畫面顯示的錯誤原文。只看到舊聊天時，先記為「可登入」。 |
| 開啟原本受影響的產品，例如 Claude Code | 是否只有這個產品出錯。若通知提到組織，記下受影響的工作區。 |
| 到原購買管道核對方案 | 目前是 Free 或付費方案、最近一張收據、是否有退款或待處理扣款。先釐清原訂閱，再決定是否重新付款。 |

若其中一項仍異常，把該項結果接到原支援紀錄。帳務問題可依收據確認負責處理的服務商。[退款管道](#refund-channels) · [社群原始案例](community.md)

## 申訴文字

將方括號換成自己的事實，刪去不適用的句子。在官方表單指定欄位填寫帳號資料；文字欄毋須重複附上證件、信用卡號、登入連結、驗證碼或金鑰。[官方申訴表](https://claude.ai/restricted)

> 您好，我想請團隊複查這個帳號的停用決定。
>
> 我在［日期、時間與時區］使用［產品與方案］時，看到「［通知原文］」。當時正在［簡述實際工作或觸發畫面的步驟］。
>
> 我想請求複查的具體理由是［說明你認為有誤或需要釐清的事實］。我已確認［與本案有關、且確實已完成的檢查］。
>
> 若需要補充資料，請告知應透過哪個官方管道提交。謝謝。

送出後，私下保留提交日期、案件編號（如有）與後續回覆。公開指南只記載可核對的流程，實際處理時間與結果以官方個案通知為準。
