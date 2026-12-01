# Lesson 5 · Steady Connection | Stick to One Clean IP

**English** · [简体中文](../../../docs/lessons/lesson-05.md) · [繁體中文](../../../zh-TW/docs/lessons/lesson-05.md)

Presented by Mr. Claude Taiwan · Course script for *Claude Account Safety: 11 Lessons*, pp. 12–13.

When three sites give the same connection different scores, which one should you trust? This lesson uses examples involving fixed connections and residential IPs to show how to read the conditions behind the measurements and what the scores can tell you.

> **Reading note**　The score ranges in the transcript reflect the instructor’s experience with third-party tools. Each site uses its own scale. [Sources and further reading](#references)

![Cover for Lesson 5, Steady Connection, showing the instructor holding a compass with a router on the table](../assets/lessons/lesson-05.webp)

## Lesson transcript

Your account uses one IP today, jumps to a different one tomorrow, then shows up in another city the day after. You might call that flexibility. To the system, it looks unusual.

This is lesson five, Steady Connection. The idea is simple. Give each account one network exit and stick with it. I’ll give you practical benchmarks in this lesson so you can check your setup directly.

### Fixed connections and the residential label

First, remember the order of priorities. Stability comes first, then a clean IP, then the residential label. A lot of people get that order backward. They chase the word “residential,” switch between different residential IPs every day, and think the switching makes them safer. One fixed, clean network exit is far better than ten residential IPs you rotate between. “Residential” is a label and offers no guarantee. Start with stability, check that the IP is clean, then look at the label.

### How to read three sets of results

Second, cross-check three sources. One website alone gives you too little to go on. Here are my benchmarks. A Scamalytics score from 0 to 20 is relatively safe. If it’s above 50, hold off on logging in and replace the IP first. The IPQS score should be below 25, and the AbuseIPDB score should be below 10 percent. Then use ipinfo to confirm that `type` equals `isp`. I’d call an IP clean only if it passes all three checks. If even one source raises a red flag, hold off on logging in. Once the login is on record, it’s hard to explain later.

Remember that these thresholds come from community practice. Anthropic has never published an official score that marks an IP as safe. Cross-checking three sources reduces the chance that a single tool gets it wrong.

### Examples involving sign-up, login, and subscriptions

Third, some actions get more scrutiny than others. Logging in, signing up, and subscribing for the first time all get much stricter checks than day-to-day use. For all three, use the same network exit you’ll use every day. Avoid signing up on one IP and switching to another just to pay. Treat any IP previously used by a banned account as high risk. Using another account is no reason to reuse that exit. Anthropic has never published a policy saying accounts are penalized for sharing an IP. This is risk management advice, and it would be misleading to present shared-IP penalties as official policy.

Here’s an example of what can go wrong. A student bought an expensive residential IP with a very good single-digit score. To save money, he rotated three accounts through the same exit and switched nodes frequently. A month later, all three accounts ran into trouble at once. The IP itself was fine. The student hadn’t kept his setup stable. Another student started with an unremarkable IP but used one fixed exit for one account, from sign-up through subscription and everyday use. That setup was much more stable.

One habit to build into your routine is checking the exit periodically. The purchase is only the beginning. After you’ve used the same IP for a while, its score and the sources’ assessments can change. Cross-check the three sources again periodically to make sure it’s still in the safe range. Keep a record of which exit you used to sign up, log in, and subscribe. Two months later, you’ll have a hard time remembering exactly which one you used. Three columns are enough: date, exit, and test results. A steady connection gives you both a consistent IP and a trail you can look up and explain when something goes wrong.

Another question I get is whether to rotate through a few exits on purpose so your activity looks natural. My answer is simple. Keep the same exit. Rotation might be useful in other situations. For keeping an account in good standing, stability is what comes naturally. A typical user stays on the same home or office connection for a long time. Introducing deliberate changes produces a record that looks anything but natural. Think of an ordinary person who goes online from the same place every day. The closer you are to that routine, the safer you’ll be.

Here’s what to remember from lesson five. First look for stability, then a clean IP, then the residential label. Cross-check scores with three sources and stop if Scamalytics is above 50. Use the same exit to sign up, log in, and subscribe for the first time, and avoid reusing an IP tied to a banned account. That gives your account a stable home. Next is lesson six, Three Essentials. We’ll look at how to keep your email, phone, and payment details consistent with one another. See you there.

<a name="references"></a>

## Sources and further reading

Use your existing email address to sign in to the same account on a phone or new computer. If you request a sign-in email on a computer and open it on your phone, follow the email’s instructions and enter the code on the original computer. If you see an unfamiliar device under Settings → Account, you can end that session. Locations are estimated from IP addresses. A mobile or company network can be listed in a different city. The official guidance reviewed here supports signing in across devices without requiring you to buy a fixed IP or a residential connection. [Signing in across devices](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) · [Viewing signed-in devices](https://support.claude.com/en/articles/13124001-managing-your-active-sessions) · [MaxMind on geolocation accuracy](https://support.maxmind.com/knowledge-base/articles/maxmind-geolocation-accuracy)

Yu Wen prefers to manage his own connection and suspects that a shared IP or a time zone might play a part in account deactivation. His assessment draws on personal and community experience. If you see an unfamiliar sign-in city, start by checking the device, browser, and time of last activity to identify the session. [The author’s case and fact-check](../evidence.md#yuwen-x)

[Previous lesson · Three Layers](lesson-04.md) · [Course home](../../README.md#lessons) · [Next lesson · Three Essentials](lesson-06.md)
