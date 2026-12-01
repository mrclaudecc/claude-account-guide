# Self-Check Guide and Appeal Template

**English** · [简体中文](../../docs/incident.md) · [繁體中文](../../zh-TW/docs/incident.md)

You can copy this checklist into your own notes. Keep your account email, billing information, and verification details within official private channels. [Back to the 11 lessons](../README.md)

## Three things to keep track of

| When | What to check | What to keep for your records |
| --- | --- | --- |
| First use, travel, or a change in work location | Check whether your actual location at the time and your organization’s circumstances meet the policy requirements. Make sure you’ll still be able to access your sign-in email later. | Date checked, policy link |
| Subscribing or changing plans | Check where you bought the subscription, the plan, the renewal date, and who is responsible for payment. If you use Team, ask your administrator to confirm your seat. | Purchase channel, plan, next billing date |
| Finishing important work or preparing to switch devices | Save the outputs you need and the original attachments somewhere you control. Review your devices in account settings and sign out of sessions you no longer use. | Most recent export date, source files still to back up |

You can use Day 0, Day 7, and Day 14 from the original course as dates to check in with yourself. Daily chat counts and waiting periods aren’t benchmarks you have to meet. [Usage limits](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [Exporting data](https://support.claude.com/en/articles/9450526-export-your-claude-data)

## When you run into a problem

1. **Keep the original wording.** Record the date, time, time zone, product, plan, and exact text on screen when it first happened. Conceal email addresses, payment details, and unrelated conversations in screenshots.
2. **Use the channel that fits the problem.** If you see a reset time, check Settings → Usage. If you get a failed-payment notice, check the original purchase channel. If several features are down, check service status for the same period. If a sign-in email is all that’s missing, check spam and your company’s email quarantine. [Claude status page](https://status.claude.com/) · [Troubleshooting sign-in](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)
3. **Respond to a formal enforcement notice.** If you received a warning and think it was a mistake, use the contact email in the “Warnings” section of the official enforcement guidance. If an individual account has been deactivated, sign in to the affected account and use the appeal form. For a suspended organization, select “Request a review” on the screen as directed. If you already received a notice that access was restored and you still can’t use the account, save the notice time, the time you tried signing in again, and the error you saw. Add those details to the same support case. [Official enforcement and appeal process](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [Other support options](https://support.claude.com/en/articles/9015913-how-to-get-support)

**Example (fictional)**　At 15:20 UTC on Tuesday, old chats still open on the web, but sending a new message shows that usage has reached its limit and will reset at 17:00. At 17:05, a new message goes through. That’s enough to record this as a usage-limit incident. If the same person later receives an account deactivation email, create a separate record for that notice.

<a name="refund-channels"></a>

## If you were charged, want a refund, or want to stop renewal

Open your most recent receipt to see who processed the payment. The refund channel for the original order stays the same if you switch phones or sign in on the web.

| Where the receipt came from | How to request or check on a refund |
| --- | --- |
| Claude on the web | Sign in to the account that paid. Open **Get help** from the account menu and select **Send us a message → Claude Refund Request**. Follow the prompts to check eligibility and next steps. [Claude refund guidance](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) |
| Apple App Store (iOS) | Sign in with the Apple Account you used to buy the subscription. Choose **Request a refund**, select the reason, and select the Claude subscription. Apple will review the request and reply. If you also want to stop renewal, cancel separately in Apple’s subscription settings. [Apple refund page](https://reportaproblem.apple.com/) · [Claude guidance on App Store refunds](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) |
| Google Play (Android) | Contact **Claude Support** to check refund eligibility. If the subscription has expired, find the GPA order number on your Google Play receipt or provide the email tied to Google Play. Share these details only with official support. If you also want to stop renewal, manage the original subscription separately in Google Play. [Contact Claude Support](https://support.claude.com/en/articles/9015913-how-to-get-support) · [Android refund guidance](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) |

<a name="api-429"></a>

## When the API returns 429, which two parts of the response should you check first?

Keep the `message` and `error.details.error_code` (if present) from the response body, plus the `retry-after` response header (if present). Even with the same 429 status and `rate_limit_error`, the wait can range from a few seconds to the following month. The guidance below applies to direct Claude API requests. [API limits documentation](https://platform.claude.com/docs/en/api/rate-limits)

| API response | What to do next |
| --- | --- |
| The message mentions requests per minute, input or output tokens, or a sharp increase in request volume over a short period | Slow down your requests and stagger large workloads. If `retry-after` is present, wait at least the stated number of seconds before retrying. [Rate and traffic limits](https://platform.claude.com/docs/en/api/rate-limits) |
| The message explicitly says the organization has reached the **monthly spend limit** for its API usage tier. The Messages API error code is `enforced_spend_limit_reached`, with no `retry-after` header. | Ask an organization administrator to check the usage tier and monthly limit in the Console. Stop automatic retries. Wait for the allowance to reset at 00:00 UTC (08:00 in Taipei) on the first day of the next month, or have the administrator request a higher tier if the organization needs one. [Spend limits](https://platform.claude.com/docs/en/api/rate-limits) |

If you have only the status code or a screenshot that omits the headers, get the error body first. A budget cap set by an organization or workspace can also return a 400. A Claude Code workspace that exceeds its own limit can return a 429 with `retry-after`. Check which limit the message names before deciding whether to ask the organization administrator or change how often you send requests. [Organization and workspace budget settings](https://platform.claude.com/docs/en/api/rate-limits)

<a name="account-options"></a>

## After deactivation, should you request a review, export data, or delete the account?

- **You want access restored.** Sign in to the original account that received the enforcement notice and open the appeal form on the restricted screen. If the screen identifies a suspended organization, select **Request a review** for that organization. [Enforcement for individual accounts and organizations](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)
- **You want to keep your existing data.** Look for self-service export options on the restricted screen. What you can export varies with the type of enforcement. The official guidance says some data may be restricted. [Export options after account deactivation](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [Export guide](https://support.claude.com/en/articles/9450526-export-your-claude-data)
- **You’ve decided to leave permanently.** The official guidance says deletion permanently removes access to your account, chats, projects, and other saved data. Export anything you need to keep first. To request restored access, use the appeal form above. [Permanently deleting your account](https://support.claude.com/en/articles/9028421-delete-your-claude-account)

<a name="check-restored"></a>

## After you receive a notice that access has been restored

| What to check | What to record privately |
| --- | --- |
| Sign in to the account that received the notice | When you received the notice, when you signed in, and whether a restriction message still appears. |
| Start a new chat and send an ordinary message | Whether you receive a reply, or the exact error text on screen. If all you can see is old chats, record “can sign in” for now. |
| Open the product originally affected, such as Claude Code | Whether the error is limited to that product. If the notice mentions an organization, record the affected workspace. |
| Check the plan through the original purchase channel | Whether the plan is Free or paid, the most recent receipt, and any refund or pending charge. Confirm what happened to the original subscription before deciding whether to pay again. |

If any of those checks still shows a problem, add that result to your original support case. For billing issues, check the receipt to identify the provider responsible. [Refund channels](#refund-channels) · [Original community cases](community.md)

## Appeal template

Replace the bracketed text with your own facts and remove any sentence that doesn’t apply. Enter account details in the fields provided by the official form. Leave ID documents, card numbers, sign-in links, verification codes, and keys out of the message field. [Official appeal form](https://claude.ai/restricted)

> Hello, I’m asking the team to review the decision to deactivate this account.
>
> On [date, time, and time zone], while using [product and plan], I saw “[exact wording of the notice].” At the time, I was [briefly describe the work you were doing or the steps that brought up the notice].
>
> I’m requesting a review because [state the specific facts you believe are incorrect or need clarification]. I’ve confirmed [checks relevant to this case that you have actually completed].
>
> If you need more information, please let me know which official channel I should use to submit it. Thank you.

After submitting, keep a private record of the submission date, case number (if any), and later replies. This public guide records the steps that can be verified. Consult your official case notice for the actual timeline and outcome.
