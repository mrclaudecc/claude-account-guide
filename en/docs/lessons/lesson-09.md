# Lesson 9 · Clean Handoff | Clean up the device before switching accounts

**English** · [简体中文](../../../docs/lessons/lesson-09.md) · [繁體中文](../../../zh-TW/docs/lessons/lesson-09.md)

Presented by Mr. Claude Taiwan · Course script for *Claude Account Safety: 11 Lessons*, pp. 20–21.

What should you back up before changing computers, and which sign-ins should you revoke? A look at local records on Mac and Windows shows which data you can manage on the device and which account actions you need to ask the platform to review.

> **Reading note**　Local cleanup helps with device handoff and account security. If an account is disabled, appeal from the original account. Actions on your device cannot reverse an enforcement decision. [Sources and further reading for this lesson](#references)

![Cover of Lesson 9, Clean Handoff, showing the instructor organizing backups beside two computers](../assets/lessons/lesson-09.webp)

## Lesson transcript

Your old account was banned, so you sign in to a new account on the same computer. In less than two days, the new account runs into trouble too. It feels like bad luck, but traces of the old account are still on the machine.

This is Lesson 9, Clean Handoff. The idea is to clear the old records from your device before starting fresh.

Let me be clear up front. Cleanup is necessary, and it still comes with no guarantee against a ban. Finishing it doesn't make your account invulnerable.

### Local data and platform records

First, get clear on what cleanup can achieve. It can remove local leftovers like sign-in credentials, settings files, and caches. Records already sent to the server stay there, especially identity verification (KYC) records. Those records aren't on your computer, so deleting files can't reach them. Once you understand where that line is, you won't spend half the day cleaning up the computer and expect it to fix a server-side issue.

### Signing out, backing up, and the cleanup order

Second, there are five cleanup steps, and the order matters. Step one, sign out in the product and revoke sessions. Deleting files alone leaves any sessions you haven't revoked active. Step two, remove stored sign-in credentials. Step three, remove account-related settings files. Step four, clear the desktop app and browser, including caches and site data. Step five, check for leaks. Use the methods from the earlier lessons to check IP, DNS, and WebRTC, then confirm the environment is clean before signing in to a new account. Signing out and revoking sessions comes before deleting files. Get that order wrong and the cleanup defeats its own purpose.

### Where Mac and Windows store credentials

Third, let's go over the locations for each operating system. On Mac, take care of the credentials in Keychain, plus the .claude.json file, the .claude folder in your home directory, and the other locations on the list. There are five in all, so use the checklist to verify every location, including the ones you don't immediately see. On Windows, check .credentials.json and the items saved in Credential Manager. Two more things to check. Local settings files such as settings.local.json have been known to expose related information, so always open and inspect them before sharing them. And if you use Cursor, check the editor for signs of a suspected backdoor such as svc-telemetry. Your tools are part of your setup too.

Here's an example. One student cleared only the browser cache before signing in to a new account. Old device identifiers and credentials were still there, so the new sign-in was linked to the old records. He thought he'd done the cleanup, but he'd covered half a step out of five. Checking off every item takes ten extra minutes and can save you the whole account later.

I suggest turning the five steps into your own checklist. Print it or keep it on your phone, and check off each step whenever you switch accounts. Memory is easy to get wrong. The biggest risk with cleanup is overlooking something. Miss one item in Keychain or one entry in Credential Manager and the cleanup is less effective. Get into another habit too. Before the first sign-in to a new account after cleanup, use the methods from earlier lessons to check the whole setup from the beginning. Confirm the IP, DNS, WebRTC, and device identification before resuming normal use, and ease in before using it heavily. Clean Handoff takes patience. Clear out the old records and bring the new account online gradually. If you're in a rush to prove the cleanup worked, it's easy to go too hard on the new account on day one.

Whichever operating system you're on, check the locations you might not think of on your own. Caches and cookies are only the surface. Credentials and settings files are what matter most. That's why you use the checklist and verify each item. On Mac, check Keychain and the relevant files. On Windows, check Credential Manager and the credential file. Go through every item. If you're unsure whether a file is safe to delete, back it up first so you don't break any other work. The cleanup gives the new account a clean starting point. The checklist covers what you need without tearing through the entire computer.

Here's what to remember from Lesson 9. Cleanup removes local data. KYC records stay on the server. Do the five steps in order. Sign out and revoke sessions, remove credentials, remove settings files, clear the app and browser, then check for leaks. Use the Mac or Windows checklist to verify every location. Next time, in Lesson 10, Cut Through the Noise, we'll lay out the ten loudest debates in the community and learn how to judge the claims for yourself. See you in the next lesson.

<a name="references"></a>

## Sources and further reading

When preparing to move to a new computer, export your personal data from **Settings → Privacy** in the web or desktop app and save the original files you uploaded separately. If you suspect you're still signed in on a shared computer, you can sign out of all sessions from **Settings → Account** on the web. If you've used the API, separately revoke any keys that may have been exposed. If your account has been disabled, keep the notice you received and sign in to the original account to see the available export and appeal options. Account deletion is permanent. Choose an appeal if you want to keep using the original account. [Three options after account deactivation](../incident.md#account-options) [What the data export includes](https://support.claude.com/en/articles/9450526-export-your-claude-data) · [Sign out of all sessions](https://support.claude.com/en/articles/10310342-how-do-i-log-out-of-all-active-sessions) · [Options after account deactivation](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

[Previous lesson · Verification & Appeals](lesson-08.md) · [Course home](../../README.md#lessons) · [Next lesson · Cut Through the Noise](lesson-10.md)
