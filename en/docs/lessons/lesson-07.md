# Lesson 7 · Know Your Limits | Stay Within Usage Limits

**English** · [简体中文](../../../docs/lessons/lesson-07.md) · [繁體中文](../../../zh-TW/docs/lessons/lesson-07.md)

Presented by Mr. Claude Taiwan · Course script for *Claude Account Safety: 11 Lessons*, pp. 16–17.

Can you switch to Claude Code and keep working after you hit the web usage limit? Use the five-hour and weekly limits to understand reset notices, then look at how subscriptions, API billing, and authorization for third-party tools work.

> **Reading note**　The transcript preserves the plan names, prices, and descriptions of tools from the time of recording. Check the current plan, usage limits, and tool permissions shown for your account. [Sources and further reading](#references)

![Cover for Lesson 7, Know Your Limits, showing the instructor looking at an hourglass and a usage meter](../assets/lessons/lesson-07.webp)

## Lesson transcript

Once you finally get your account on steady footing, it’s tempting to wonder whether you can route your subscription through a few other tools, run them all at once, or even share access with other people. That’s where things can get out of hand.

This is lesson seven, Know Your Limits. We’ll cover where the limits are and which shortcuts look smart but are most likely to cause trouble.

### Five-hour and weekly usage limits

First, Claude has two usage limits. One applies to a rolling five-hour window. It caps how much you can use in a short period, and capacity comes back as the window rolls forward. The other caps your overall weekly usage. More importantly, the claude.ai website, Cowork, and Claude Code draw from one shared allowance. If you spend a lot of time chatting on the web and then find you have too little usage left for Claude Code that afternoon, you may simply have used up part of that shared allowance.

### How to use community estimates

Second, Claude doesn’t publish exact message counts. The charts you see online that give message or token counts by plan are all community estimates. Different people come up with different figures.

You can use them as a rough guide to plan your work. Avoid promising those numbers to someone else or designing your workflow around the very edge of an estimate. There’s also a naming change worth mentioning. Max is now called Ultra, and the two price tiers are still $100 and $200. The old name refers to the same plan.

### Routing subscriptions through other tools and authorizing plugins

Third, this is where I want to be especially clear. Using tools like Sub2API or New API to turn your subscription into an API for your own use, for sharing, or for forwarding is over the line. Subscriptions are for the product interfaces. The API has its own prices and rules. Turning one into the other changes the nature of what you’re doing. Be careful with MCP and third-party marketplaces, too. Tools and plugins from unknown sources may contain backdoors. Installing one for a single extra feature can give a stranger access to your account environment. Put security first.

Here’s an example of what can go wrong. A student with a stable account heard from a friend that he could route the subscription into another tool to run several tasks at once. Within a few days he was hitting usage limits frequently. Then a warning arrived. He asked me if his IP had gone bad. The IP was fine. The way he was using the subscription crossed the line. For a few days it feels like you’ve doubled your productivity. Then the consequences arrive all at once.

Here’s a practical way to plan your usage. Since all three products draw from the same allowance, group the heavy work together and schedule lighter tasks separately. If you spend the morning chatting aimlessly on the web, you may find you’re near the limit when you actually need to write code that afternoon. Decide what matters most today and save your allowance for it. Leave casual chats and small tests for later. If you hit a limit, stop and wait for the window to roll forward. Avoid switching accounts or tools to force your way through. Those attempts are worse for your account than waiting. Trouble usually comes from accumulating small violations. Keeping a steady work rhythm will help you stay within the limits.

I know a lot of people ask whether buying a higher-tier plan means they can use it freely. A higher tier gives you a larger allowance. The two usage limits and the shared allowance still apply. The plan tier determines how much room you have for ordinary use. Staying within the rules keeps your account viable over time. Avoid using the subscription price to justify a use that crosses the line. Your account is worth far more than a month’s subscription.

When you hit a usage limit, take it as a signal to slow down and wait for the reset.

Here’s what to remember from lesson seven. Usage has a five-hour limit and a weekly limit. All three products draw on the same allowance, and message counts are community estimates. Routing subscription usage through API tools crosses the line. Avoid installing MCP tools from unknown sources. Steady use matters much more than getting more done at any cost. Next is lesson eight, Verification & Appeals. We’ll talk about the part that makes people nervous: when Persona KYC can appear and how to write an appeal if your account is banned. See you there.

<a name="references"></a>

## Sources and further reading

Verified Ultra accounts have no five-hour limit. A temporary limit applies until verification, and weekly limits still apply. [Ultra plan details](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)

If Claude shows a reset time on the web or in the app, check Settings → Usage. If the problem is that a single conversation has grown too long, summarize the known requirements and progress and carry them over to a new chat. If you’re a developer and the API returns HTTP 429, read the error body first. When a short-term rate limit includes `retry-after`, wait at least the specified number of seconds. An organization can also receive a 429 when it reaches its monthly spend limit for its usage tier. Check the reset date in the message and the organization’s limits. [How to read a 429 response](../incident.md#api-429) Before connecting a third-party tool, check how it is authorized and billed. Official documentation lists Console API keys, supported cloud providers, and linked billing among the options. Some subscribers who have enabled usage credits may also be authorized to use specific tools. Keep your personal login credentials to yourself. [Usage and length limits](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [API rate limits](https://platform.claude.com/docs/en/api/rate-limits) · [Subscriptions and third-party tools](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)

If you’ve enabled usage credits, you may switch to usage-based billing once the allowance included in your plan runs out. Check when credits expire and whether the terms apply where you live before buying credits or setting up automatic top-ups. [Usage credits in Chapter 7](../course-text.md#course-07)

[Previous lesson · Three Essentials](lesson-06.md) · [Course home](../../README.md#lessons) · [Next lesson · Verification & Appeals](lesson-08.md)
