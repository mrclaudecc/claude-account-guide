# Lesson 4 · Three Layers | Check for leaks at all three layers

**English** · [简体中文](../../../docs/lessons/lesson-04.md) · [繁體中文](../../../zh-TW/docs/lessons/lesson-04.md)

Presented by Mr. Claude Taiwan · Course script for *Claude Account Safety: 11 Lessons*, pp. 10–11.

On the same computer, what do the IP address, DNS resolver, and WebRTC address reported by a webpage each tell you? Follow the clues across the browser, network, and client, then compare them with the connection problems you actually see.

> **Reading note**　Browser measurements and observations from specific software versions can help with troubleshooting. Public evidence is still insufficient to determine how the signals in this transcript affect a particular account deactivation. [Sources and further reading for this lesson](#references)

![Lesson 4 cover for Three Layers, showing the instructor examining a diagram of the browser, network, and client layers](../assets/lessons/lesson-04.webp)

## Lesson transcript

Your IP address clearly points to Taiwan, so why does the system still think you’re somewhere else? You’ve been watching the IP address while the rest of your setup has been giving away clues that can be even more obvious.

This is Lesson 4, Three Layers. The idea is to close off each place where your actual setup can leak information. We’ll look at the signals in three layers so you can check them systematically.

### What the browser can reveal

First, the browser layer. The signals here include time zone, language, fonts, and WebRTC. If your time zone doesn’t match your IP location, your language settings keep changing, and the list of fonts points to a different system entirely, those details add up to an inconsistent picture. Watch WebRTC in particular. It can bypass the network exit you think you’re using and expose another set of addresses. There’s one principle for this layer. All the browser settings should tell a consistent story about the region you say you’re in.

### Public IP addresses and DNS resolution

Second, the network layer. Look at the public-facing IP address and check for DNS and IPv6 leaks. Many people change the IP address and forget that DNS is still using the original resolver. The IP address points to Taiwan, while DNS lookups go somewhere else. The same can happen with IPv6. If you’ve only dealt with IPv4, IPv6 can still have a separate path out. That’s like locking the front door and leaving the side door open. Check the public IP, DNS, and IPv6 together. Skipping any one leaves the check incomplete.

### Client records and software versions

Third, the client layer. This is the easiest to overlook. It includes the device identifier, or device_id, along with OAuth login credentials and telemetry data. There’s one documented finding here. Claude Code telemetry for the tengu_file_operation event sends an unsalted SHA-256 hash together with device_id, and this was still present in version 2.1.312. If you want to turn off nonessential traffic, set CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC to 1. The event name and software version make this something you can check.

Let’s clear up one outdated claim. The provider acknowledged running the previously reported steganographic marking experiment and has since rolled it back. It’s no longer running, so stop repeating the claim as though it’s current. A few other things are often stated with a lot of confidence, including a points system, enforcement against accounts linked by deviceId, and claims about more than 80 events. All are still unverified. The evidence is too thin to treat them as operating rules, even if they may yet prove true.

Here’s an example. One student passed every IP check, then ran a WebRTC check that showed another set of addresses. The DNS resolver wasn’t in Taiwan either. He spent a lot of money on an IP address and missed two leaks he could have checked for free. That’s the order to follow in Three Layers. Close the gaps you can check for free before spending money.

Here’s an order for checking your own setup, which you can try after recording this lesson. Start with the network layer and make sure the public IP, DNS, and IPv6 all point in the same direction. Next, check the browser layer and look at the time zone, language, and any WebRTC leaks. Finally, check the client layer. See whether the device identifier is left over from an old account and whether you’ve configured the telemetry setting for your needs. Log in once all three layers check out. If a layer doesn’t match, fix it first. A login record is hard to take back once it’s created, so get into the habit of checking first and signing in second.

One more thing. Of the three layers, the cheapest and easiest to check is often where the trouble starts. Plenty of people spend heavily on their IP setup without ever running a free WebRTC test. Do the free checks first, then decide whether it’s worth paying for an upgrade. Wait until you’ve identified a real gap before you spend money. Anxiety alone is a poor reason. That’s a principle Three Layers shares with the other lessons. Diagnose the problem before you try to fix it.

Here’s what to remember from Lesson 4. Keep the browser, network, and client layers consistent. The telemetry finding is documented, and you can turn off the traffic. The steganographic marking experiment was rolled back, so stop passing it around as current. Set the unverified claims aside. In Lesson 5, Steady Connection, we’ll focus on IP addresses. How clean is clean enough, and what scores should you look for? I’ll give you the numbers in one place. See you there.

<a name="references"></a>

## Sources and further reading

If Claude won’t connect from your work computer but works on your phone, check the network. Shuita groups the public IP location and type, DNS, WebRTC, and service connectivity together. It checks local features like time zone and language separately. The site calculates both sets of scores. Its FAQ says it cannot see account history, payment sources, or the content of your use. Note which connection failed, when it happened, and which network you were using. That’s enough for your network administrator to start investigating. The scores themselves cannot predict Claude account deactivation decisions. [Shuita tests and FAQ](https://shuita.xyz/check) · [Claude status page](https://status.claude.com/)

<a name="network-tools"></a>

### Choose an IP test for the symptom you’re seeing

If you’re using a laptop to operate a remote Mac, open the test page on **the device with the problem**. Opening IPinfo on the laptop shows which public IP the laptop browser uses to connect to the site. Opening it on the remote Mac shows the remote browser’s public IP. If only Claude Code is affected, also capture the exact error from the terminal. Your browser and terminal may use different proxy settings.

| What do you want to check? | Tool | How to read the results |
| --- | --- | --- |
| Which network does this browser connect from? | [IPinfo](https://ipinfo.io/what-is-my-ip) | Check the public IP, country, and autonomous system number (ASN), which you can use to find which network announces the address block. The city is a database estimate. |
| Are only Claude-related sites failing to load? | [Net.Coffee Claude test](https://ip.net.coffee/claude/) | Start by checking which domain fails the connectivity test. A higher “trust score” means the site rates the environment more favorably. |
| How does a public IP score for fraud risk? | [Scamalytics](https://scamalytics.com/) | Enter the public IP you want to check. A higher score means the site estimates a higher fraud risk. A score of 80 doesn’t translate to an 80% chance of Claude account deactivation. |
| Did the company’s designated DNS resolver handle this lookup? | [DNSLeakTest](https://dnsleaktest.com/) | Run the Standard test and compare the DNS resolvers listed with the results your network administrator expects. One service may list several resolvers. |
| Which addresses show up under IPv4, IPv6, or WebRTC? | [IPLeak](https://ipleak.net/) | Read the web connection, DNS, and WebRTC fields individually. A private address or a name ending in `.local` under WebRTC alone is insufficient evidence that another public IP was exposed. |
| What can a website read about my connection and browser? | [CleanIP “Who Am I?”](https://cleanip.io/who-am-i) | Distinguish what the site reads directly, such as request headers, from what it infers about the network using multiple signals. |
| Does the same device use the same public IP across sites? | [IPFinal](https://ipfinal.com/) | Compare the public IP and IP version reported by each destination. Record the destinations that differ, the test time, and what failed. |

When you report a problem to your network administrator or hosting provider, include the device, network, test time and time zone, the domains that failed, and the original error text. For example, “At 09:10 UTC, Claude wouldn’t open in the browser on the remote Mac. At the same time, it opened over my phone’s mobile data connection.” Redact full IPv4 or IPv6 addresses, internal DNS addresses, and account details before sharing screenshots in a public issue. [How to interpret scores, DNS, and shared IP addresses](../evidence.md#network-readings)

Yu Wen documented a test on X in which the webpage and WebRTC showed different public IP addresses. Both readings can help troubleshoot a connection. To check eligibility to use Claude, refer to the official regional policy for your actual location and any organizational requirements that apply. [The author’s case and the evidence](../evidence.md#yuwen-x) · [Supported regions policy](https://www.anthropic.com/legal/supported-regions)

[Previous lesson · Read the Rules](lesson-03.md) · [Course home](../../README.md#lessons) · [Next lesson · Steady Connection](lesson-05.md)
