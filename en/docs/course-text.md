# Claude Account Safety: 11 Lessons · Case Studies

**English** · [简体中文](../../docs/course-text.md) · [繁體中文](../../zh-TW/docs/course-text.md)

By Mr. Claude Taiwan (mrclaudecc)

This page collects the course's case studies. [Read the official transcripts for all eleven lessons](../README.md#lessons)

You can still chat on your phone, but the computer asks you to sign in again. Your bank sends a payment notification, but Claude still shows Free. It's easy to think “Have I been banned?” The course starts with a question that's easier to answer. **What exactly does the screen say?** Once you have the exact wording, you can work out whether to contact your bank, your network administrator, product support, or the team that handles account appeals.

This revision follows the order of the eleven articles originally published on Xiaobaotong for *Claude Account Safety: 11 Lessons*. It keeps the lesson names, classroom questions, and exercises. Each chapter explains where the original course's network configurations, account stories, and fourteen-day schedule came from and what evidence supports them. The official documentation in effect at the time defines where the policies apply. To compare wording, consult the original course page numbers for each chapter or the previously published version. [Original course page numbers and basis for revisions](evidence.md) · [Previously published version](https://github.com/mrclaudecc/claude-account-guide/blob/cc65d058ae48d80fc566bacd9557c8c4f5f0a33e/docs/course-text.md) · [Daily column](../README.md#daily)

| Getting started | Troubleshooting a specific problem | Keeping records |
| --- | --- | --- |
| [01 Can I use Claude where I am?](#course-01) | [04 Why does Claude work on my phone but fail on my computer?](#course-04) | [09 What should I keep before changing computers?](#course-09) |
| [02 What time period does “over ten million” cover?](#course-02) | [05 Why did my sign-in location change when I switched networks?](#course-05) | [10 Why do two screenshots lead to opposite conclusions?](#course-10) |
| [03 Was it a refusal, a warning, or a deactivation?](#course-03) | [06 Why is my account still on Free after I paid?](#course-06) | [11 What records should I review after fourteen days?](#course-11) |
| | [07 I've hit a usage limit. How long do I have to wait?](#course-07) | |
| | [08 I've been asked to verify my identity. How do I continue?](#course-08) | |

<a name="course-01"></a>

## Lesson 1 · Golden Bell | The computer is in a supported region. Where is the user?

You leave your work computer behind before a business trip and plan to connect to it remotely while you're away. The machine stays put while the person at the keyboard moves. To check whether you can use Claude, look for **the country or region where you are physically located when you use it** on the official list. Looking only at the server's address confuses those two locations. [Supported regions policy](https://www.anthropic.com/legal/supported-regions)

If you're using Claude on behalf of a company, make one more check. The policy covers organizations incorporated or headquartered in unsupported regions and organizations that are directly or indirectly majority-owned or controlled by people or entities in unsupported regions. It also applies to those organizations' users and personnel. The policy still applies through cloud platforms and authorized resellers. One employee's presence in a supported region is insufficient to determine eligibility for the whole company. [Who the policy covers](https://www.anthropic.com/legal/supported-regions)

The original lesson grouped common reasons for account deactivation into three categories. The official help page lists repeated Usage Policy violations, account creation in an unsupported region, and violations of the terms of service as examples. For your own case, refer to the notice you received and the applicable provision. Before traveling, save the destination, the date you checked, and the policy link in your itinerary. That gives you a more reliable record than an undated screenshot of the list. [Enforcement and appeals](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

<a name="course-02"></a>

## Lesson 2 · Look Closer | Put “over ten million bans” back in context

“Over ten million accounts banned” could be a headline or a line in a half-year report. Anthropic's transparency report covers **January through June 2026**. Over those six months, the platform deactivated about 11.4 million accounts and reported about 398,000 appeals and 42,000 reversals. A headline like “Ten million accounts banned overnight” leaves out the six months that give the figure its meaning. [Transparency report](https://www.anthropic.com/transparency/system-trust-reporting)

The course also discussed rumors about regions and identity documents from early October, late October, and mid-November. The six-month total comes from the platform, while those dates come from separate discussions. Putting them in chronological order gives you too little evidence to establish that the platform carried out four enforcement operations or to explain why a particular deactivation email went out. A post published today may describe something that happened two weeks ago. When you read about these cases, write down **the posting date, the event date, and the reporting period** on separate lines. [Original community posts and follow-ups](community.md)

Run the numbers once more. Dividing 42,000 by 398,000 gives about 10.6%. The report gives no case-by-case account of how those figures relate and publishes no odds of individual success by region, identity document, or grounds for appeal. The calculation checks your arithmetic. Your own enforcement notice is still the place to look to decide how to proceed. [Original table in the report](https://www.anthropic.com/transparency/system-trust-reporting)

<a name="course-03"></a>

## Lesson 3 · Read the Rules | Three kinds of notice and what to do about each

Claude refuses to answer one question, and you can still start another chat. Or an official warning arrives by email and cites the Usage Policy. Or you sign in and see a deactivation notice with a link to appeal. All three are frustrating, and each has its own next step. For a refusal, read the Usage Policy that applies to the request. If you disagree with a warning, follow the contact instructions in the official guide's Warnings section. For deactivation, sign in to the affected account and request a review. [Usage Policy](https://www.anthropic.com/legal/aup) · [Warnings and appeals](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

The course materials teach readers to check three documents. Keep that habit. The supported regions policy explains who can use Claude and where. The Usage Policy explains which uses are restricted. The consumer terms that apply to you cover account ownership and obligations. When you open a policy page, start with its version and effective date. The supported regions policy gives November 12, 2026, as its effective date, regardless of when someone reposted it. [Supported regions policy](https://www.anthropic.com/legal/supported-regions) · [Consumer Terms](https://www.anthropic.com/legal/consumer-terms)

You may hear that it takes three warnings to deactivate an account. The official guidance reviewed makes no promise about the number. The classroom diagram of warnings, rate limits, suspension, and termination gives no basis for expecting every account to follow that sequence. If two colleagues both need ongoing access, give each a separate seat on a Team plan so an organization or individual notice can reach the right administrator or account holder. [Team seat management](https://support.claude.com/en/articles/12004354-purchase-and-manage-seats-on-team-plans)

<a name="course-04"></a>

## Lesson 4 · Three Layers | Claude works on my phone but fails on my computer. Where do I start?

Say it's 9 a.m. You can chat on your phone over mobile data, but the web app won't open on your work computer. Before changing a batch of settings, ask a question you can check. “Does the problem only occur on the company network, or is it specific to one client on this computer?” Write down the device, time, network, and exact error, then look for service notices from the same period. [Claude status page](https://status.claude.com/)

The original lesson divided troubleshooting into three layers, the browser, the network, and the client. When a browser opens a test site, the site sees the public exit IP for that connection. A DNS test sends a separate domain query and checks which server responds. If the two results show different cities, they could reflect location estimates from two different network services. WebRTC can also list private addresses on the device. Check the expected exit point and DNS service with your network administrator first to see which result may warrant a closer look. [How DNS testing works](https://dnsleaktest.com/what-is-the-difference.html) · [WebRTC addresses explained](https://www.rfc-editor.org/rfc/rfc8828.html#section-3)

If you're connecting from a laptop to a remote host, record which machine ran the test. If the web app works and only Claude Code fails, record the terminal message separately. The tool table lists Shuita and seven test sites by symptom. Two sites can interpret the same “80” score in opposite ways. For an enforcement decision, consult the account notice itself. [Choose a test by symptom](lessons/lesson-04.md#network-tools) · [How to interpret scores and locations](evidence.md#network-readings)

**Firsthand test | Yu Wen checks his network.** Yu Wen reported seeing different public IP addresses in a standard web lookup and a WebRTC test. That shows why it matters which of the two fields you're reading. When troubleshooting, start by noting which client failed and which test results differed. Claude's official eligibility criteria depend on the operator's physical location and any applicable requirements for their organization. The time zone and detected exit point only describe the device or network at the time of the test. [Yu Wen's original post](https://x.com/gkxspace/status/2101993381303820704) · [Official supported regions policy](https://www.anthropic.com/legal/supported-regions)

<a name="course-05"></a>

## Lesson 5 · Steady Connection | An unfamiliar city in your sign-in history

You're sitting at home, but your account settings show a sign-in from a neighboring city. Start with the device, browser, and last active time. Think back to whether you were using your work network, home broadband, or a phone. The account page shows an approximate location. Carrier exit points, mobile networks, and geolocation databases can all affect which city appears. End the session if the device or the time truly doesn't match. [Manage signed-in devices](https://support.claude.com/en/articles/13124001-managing-your-active-sessions) · [IP geolocation accuracy](https://support.maxmind.com/knowledge-base/articles/maxmind-geolocation-accuracy)

The original course compared several connections by static IP, connection type, and third-party scores. These measurements can tell you where a connection exited that day or which connection returned an error. It would take corresponding official enforcement data to establish a score under which it's safe to sign in. To keep the classroom exercise, set up three columns for **the date, the network, and the actual result**. You'll have something to compare the next time the problem only shows up on the computer. [Testing tools and how to read the results](evidence.md#network-readings)

Did you request a sign-in email on a new computer and open the inbox on your phone? Follow the email's instructions and enter the verification code on the computer you're signing in on. If only the VS Code extension keeps signing you out, check the extension version. The Claude Code v2.1.333 release notes include a fix for renewing sign-ins on slow connections. [Sign-in steps](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) · [v2.1.333 release notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)

**Author's assessment | Static connections and time zones.** Yu Wen favors using a network he manages himself and regards shared exit points and time zones as factors that might affect deactivation. His article draws on his own experience and other authors' practices. The observations lack controls that could isolate those factors, and the grounds for enforcement in individual cases are unavailable publicly. When checking unfamiliar activity, start by matching the device, browser, and last active time. Claude estimates sign-in location from the IP address. If you see a new city after switching networks, check those details before deciding whether to end the session. [Original article compared with official policy](evidence.md#yuwen-x) · [Manage sessions](https://support.claude.com/en/articles/13124001-managing-your-active-sessions)

<a name="course-06"></a>

## Lesson 6 · Three Essentials | Why is my account still on Free after I paid?

A receipt can tell you who processed the transaction, and it may give you no way to tell which Claude account you're signed in to now. Check whether the receipt came from the web, Apple, or Google Play. Then open Claude using your original sign-in method and check your plan and subscription status. If you hid your email through Apple, be sure to use the sign-in method you originally chose. [Subscriptions and billing](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) · [Sign-in guide](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)

The course covers email, phone, and payment in one chapter. Check each separately. Your email determines whether you can receive sign-in messages later. A phone number for a new account must be from a supported region and able to receive SMS. The official list of ineligible numbers includes VoIP, app-generated numbers, Google Voice, and landlines. If a card is declined on the web, check that the issuing country matches the billing address country and that both are supported. Also check that the address matches the bank's records and that you've completed any verification the bank requires. [Phone verification](https://support.claude.com/en/articles/8287232-verify-your-phone-number) · [Troubleshoot a declined card](https://support.claude.com/en/articles/9402418-why-was-my-card-declined)

If you were charged and the plan hasn't appeared, save the receipt and a screenshot of your account. Then contact the original purchase provider, and hold off on paying again while you find out what happened. Apple reviews iOS refund requests. For a Google Play subscription on Android, contact Claude Support to check refund eligibility. To stop future renewals, confirm that the original subscription has been canceled. Track the receipt, refund, and current plan as three separate records. [Refund instructions](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) · [Find the right channel from your receipt](incident.md#refund-channels)

**Author's experience | Check email, phone, and payment individually.** Yu Wen says he signed up with Gmail and mentions a US phone number and a card issuer he used. The official sign-in page offers both Google and email sign-in. Phone verification requires an eligible number from a supported region that can receive SMS. When paying on the web, enter the actual billing address your bank has on file and check that the issuing and billing countries match and are supported. If your receipt came from Apple or Google Play, look up the payment record in that store. The email, number, and card the author used provide no basis for deciding whether someone else is eligible to sign up, whether their payment will go through, or why an account action took place. [Sign-in options](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) · [Phone verification](https://support.claude.com/en/articles/8287232-verify-your-phone-number) · [Consumer Terms](https://www.anthropic.com/legal/consumer-terms) · [Troubleshoot a declined card](https://support.claude.com/en/articles/9402418-why-was-my-card-declined) · [Original article compared with official policy](evidence.md#yuwen-x)

<a name="course-07"></a>

## Lesson 7 · Know Your Limits | Check which limit you've reached first

Suppose you send the first message of a usage window at 9 a.m. and see a usage notice before lunch. On plans with a five-hour limit, the five-hour usage window starts with the first message in that window, so this one resets at 2 p.m. Your weekly allowance has its own fixed reset time. If you've used up the weekly allowance as well, only one of the two resets at 2 p.m. Read both times under “Settings → Usage” for a better guide than someone else's daily message count. [Usage limits and conversation length](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) Verified Ultra accounts have no five-hour limit. A temporary limit applies until verification, and weekly limits still apply. [Ultra plan details](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)

A long conversation can also run out of space for new material while other chats still work. Carry the confirmed facts, open tasks, and essential attachments into a new conversation to continue. When connecting a third-party tool, check what authorization it uses and how billing works. Personal subscriptions, usage credits, and the developer API are billed separately. Keep your sign-in credentials to yourself. [Usage guide](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [Third-party tools and sign-in authorization](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)

**Readers writing API clients can also encounter 429 errors.** If you're sending requests too quickly, read the response body. If you see `retry-after`, wait at least the specified number of seconds. If the Messages API returns `enforced_spend_limit_reached`, your organization has hit the monthly spending limit for its usage tier. That response omits the header above. Check the date in the message for when access resumes, or have your administrator look up the usage tier. Claude Code Gateway uses a similar error code for per-user spending caps, so use the full product name when looking it up. [API rate limits documentation](https://platform.claude.com/docs/en/api/rate-limits) · [429 error reference](incident.md#api-429)

After you use up your plan allowance, later requests may be billed based on usage if you've opted into usage credits. Check “Settings → Usage” before you buy credits. Under the consumer usage credit terms, credits purchased on or after December 7, 2026, including auto-reloads, generally expire twelve months after purchase. Credits purchased before that date generally have no expiration date. For residents of Japan, credits purchased on or after September 10, 2026, expire after six months. Credits purchased by residents of Canada and Taiwan have no expiration date. Check the terms under which any promotional credits were issued. These expiration rules apply to separately purchased credits. The five-hour and weekly allowances included in the subscription still reset on their own schedules. [Consumer credit terms](https://www.anthropic.com/legal/consumer-credit-terms) · [Credit settings and expiration](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans)

<a name="course-08"></a>

## Lesson 8 · Verification & Appeals | Where to go for verification, warnings, and appeals

You're about to start work when the screen asks you to photograph your ID. The first question is usually “Why now?” The official guide lists access to certain features, routine checks, and safety and compliance needs as possible circumstances. The original course describes people seeing a verification prompt around the time they purchased or upgraded a plan or changed a payment method. The timing alone is insufficient to identify the trigger or predict when anyone else will see a prompt. [Identity verification guide](https://support.claude.com/en/articles/14328960-identity-verification-on-claude)

Start verification from the prompt in Claude. The official guide names Persona as the verification partner. The individual process requires a valid, physical, government-issued photo ID and may also ask you to take a live selfie with your phone. Follow the instructions on your screen and keep the ID within the designated private process. When you finish, record the verification result and separately check whether you can open the product, send a message, or see your existing subscription. [Verification requirements and steps](https://support.claude.com/en/articles/14328960-identity-verification-on-claude)

If you see a deactivation notice, sign in to the original affected account and request a review. If your personal account works and the screen lists a suspended organization separately, choose **Request a review** next to that organization. Include the time, the product, the exact wording of the notice, and why you are requesting a review. Save a record of the submission. The original lesson recommends taking care with the first appeal. The public guide gives no guarantee about the number of submissions it takes or how long a response will take for an individual case. [Enforcement and review](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [Copyable appeal example](incident.md)

<a name="course-09"></a>

## Lesson 9 · Clean Handoff | Changing computers, switching sign-ins, and deleting an account

Before returning your old computer to work, think about what you'll need next week. That could include a half-finished interview draft, the original attachments you sent to Claude, and conclusions you've organized in a project. With an individual account, you can request a data export from the privacy settings in the web or desktop app. Save uploaded originals separately. Make sure you can open your copies before signing out on the old device. If credentials may have been exposed, revoke any affected keys separately. [What you can export and where](https://support.claude.com/en/articles/9450526-export-your-claude-data) · [Manage sign-in sessions](https://support.claude.com/en/articles/10310342-how-do-i-log-out-of-all-active-sessions)

The original lesson lists steps for cleaning up local browsers and clients. They can help you exit your personal workspace before handing over a device. If you've already received a deactivation notice, the platform holds the enforcement decision. Sign in to the account that received the notice to keep the case available and ask for a review. Under the official guidance, eligible accounts can see an export option on the restricted account page. The available export may be limited. [Options for restricted accounts](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

The same page may show a “Delete account” option. Deleting an account is permanent and ends access to chats, projects, and saved data. If you want to keep using the account or ask for a decision to be corrected, put your goal in a sentence. “I want the team to review this deactivation.” That points you to the appeal form and helps you avoid an irreversible step. [Account deletion guide](https://support.claude.com/en/articles/9028421-delete-your-claude-account) · [Account appeals](https://claude.ai/restricted)

<a name="course-10"></a>

## Lesson 10 · Cut Through the Noise | What happened between those two screenshots?

A user posts a notice that their account has been restored, then shares another screenshot showing they still can't send a message. Both can be true. One GitHub report describes exactly this situation. The user received a restoration notice and still had restricted access when signing in. The two details worth keeping are the time the platform sent the notice and the time the user last tried to access the account. The screenshots alone can't explain why access remained restricted. [Firsthand report on GitHub](https://github.com/anthropics/claude-code/issues/80918)

The original lesson covered time zones, browsers, the command line, card providers, cloud computers, intermediary services, plan upgrades, app-store payments, a purported points system, and using Chinese. The same five questions apply across all ten topics. **Who saw it firsthand? When? How many independent accounts were involved? Which conditions changed at the same time? Did anyone get the opposite result?** A reply forwarded to ten groups still comes from one source. When a team member explains an experiment in an older version, read their explanation alongside the version and release date. [Team member's explanation at the time](https://x.com/trq212/status/2072079729331777817) · [Case notes from across platforms](community.md)

Write up your own observations the same way. “I successfully started a new chat on the web, and only the CLI said my organization was suspended” gives you two facts you can check beyond “Claude banned me.” Before posting publicly, redact email addresses, invoice numbers, credentials, and unrelated conversations. Use private support channels for investigations involving individual accounts. [Official support](https://support.claude.com/en/articles/9015913-how-to-get-support)

<a name="course-11"></a>

## Lesson 11 · Build Steady Habits | What should you have written down after fourteen days?

When you reach the last page of the worksheet, ask “Has the original problem been resolved? Which step helped?” The number of messages you sent that day tells you less. The original lesson schedules exercises for sign-up day, Days 1–3, Days 4–7, and Days 8–14. You can use that same timetable to organize your notes. The subscription and usage documentation reviewed gives no required day to upgrade or daily message count that can protect an account. [Billing and subscriptions](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) · [Plan usage](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)

| When to open the worksheet | One thing you can record |
| --- | --- |
| Sign-up day | Note the physical location you verified and a sign-in email you expect to keep using. Business users should also check their organization's eligibility. |
| The first device change or business trip | Can you finish signing in? If something goes wrong, note the device, time, and the exact words on the screen. |
| When you decide to pay | Record the original purchase channel, the actual plan, and the next billing date. Choose a subscription that fits your work. |
| Day 14, or after resolving any issue | Add the outcome to the original note. For example, “I could send messages again after access was restored the following week.” If something is still unresolved, say what it is. |

Leave the worksheet blank on days when everything works as usual. If you receive an email about an issue and regain access later, both entries are worth recording. The next time something unexpected happens, you'll already know what evidence to keep. [Copyable self-check worksheet](incident.md) · [Back to the eleven lessons](../README.md)

## License

The original text of the course and this revised column is licensed under CC BY 4.0 with attribution to mrclaudecc. If you share or adapt it, include the original text, a link to the license, and a note describing any changes. Third-party articles, screenshots, and trademarks belong to their respective rights holders. [Full license](../../LICENSE)
