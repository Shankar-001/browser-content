# Build a Work Browser, Not a Chrome Rival

**Product discovery report for a first-time founder. Information as of 2026-11-29.** Prepared from ten research notes (browser basics, engines and technical decisions, major competitors, challengers, AI browsers, market and business models, user pain points, segments and startup lessons, UX patterns, legal and compliance). Not legal, security or investment advice.

## Executive summary

**A general-purpose consumer browser is a poor bet in late 2026. A narrow, paid "work browser" built as a thin layer on Chromium is a defensible but risky one.** Chrome holds **68.79%** of global page views and Safari **16.59%** ([StatCounter, Oct 2026](https://gs.statcounter.com/browser-market-share)). A vendor-commissioned US survey found **54%** of people have not seriously considered switching ([PPC Land on the Shift survey, 2026-11-12](https://ppc.land/smarter-not-in-charge-shift-survey-finds-64-want-a-browser-they-steer/)). Almost every recent attempt to win mainstream users with a nicer interface or an AI assistant has been closed, given away or sold. OpenAI shut Atlas on 2026-08-09 ([TechCrunch, 2026-07-09](https://techcrunch.com/2026/07/09/openai-is-shutting-down-atlas-but-its-ai-browser-ambitions-are-still-growing/)). Arc stops working on 2026-12-22 ([TechCrunch, 2026-10-22](https://techcrunch.com/2026/10/22/arc-browser-sunsets-december-22-as-the-browser-company-doubles-down-on-dia/)). Kagi dropped Orion for Windows and Linux ([Digital Trends, 2026-10-05](https://digitaltrends.com/computing/kagi-is-pulling-orion-from-windows-and-linux-leaving-its-cross-browser-extension-dream-behind/)). What still looks open is one specific job for one specific user: professionals who juggle many client or work accounts and dozens of tabs, are tired of nags and forced AI, and can be charged per seat. Money and attention are moving to work-focused browsers: Island raised $400M at a $6.4B valuation on 2026-09-24 ([SiliconANGLE](https://siliconangle.com/2026/09/24/enterprise-browser-developer-island-raises-400m-at-6-4b-valuation/)), and Dia now targets "knowledge workers". We recommend the **productivity-focused direction, narrowed to multi-account professionals**: separate workspaces per client or project, a trustworthy "find anything I saw" layer, built-in tracker blocking, and AI that stays off until the user asks. Build it for Windows and macOS only, fund it with subscriptions (not ads or search deals), and **stage-gate it**: spend about three months testing demand with real users before hiring a browser-engineering team, because the engineering bill never ends (Chrome now ships a new major version every two weeks, about 26 a year). Confidence is medium-low: the notes contain no Reddit data, no retention data from any competitor, and no market-size report.

### Headline answers

| Question | Short answer | Confidence |
|---|---|---|
| Is there a meaningful opportunity to launch a new browser in 2026? | Not for a general consumer browser. Yes, conditionally, for a narrow paid work product. | Medium |
| First segment? | Multi-account professionals (agencies, consultants, virtual assistants, research-heavy knowledge workers). | Medium-low |
| Main value proposition? | "One calm place for all your work accounts. Nothing lost, nothing nagging, AI only when you ask." | Medium |
| Most promising direction? | Productivity-focused, with trust-first design rules. Not AI-first, not "privacy" alone, not all-in-one. | Medium |
| First version? | Windows and macOS, Chromium-based, workspaces with account separation, session memory and search, tracker blocking, import, sync (encrypted), updates. | Medium |
| Avoid at first? | Autonomous AI agents, own engine, iOS, Linux, ads, search deals, crypto, built-in password manager, kitchen-sink features. | High |
| Biggest challenges? | Permanent security-patch treadmill; getting people to switch; incumbents copying features free; paying for AI use. | High |
| Biggest decision before hiring? | Engine and platforms, trust model for sync and AI, pricing model, and who owns security and legal reviews. | High |

### Late-2026 developments that should change your plans (as of 2026-11-29)

| Date | What happened | Weak idea it challenges |
|---|---|---|
| 2026-08-09 (announced 2026-07-09) | OpenAI shut ChatGPT Atlas after about 9.6 months | "An AI browser is a destination" |
| 2026-12-22 (announced 2026-10-22) | Arc stops working; Dia is repriced to $20 and $100 for AI (2026-08-17) | A novel interface as the product; free-to-paid AI for everyone |
| 2026-01-28 and 2026-04-07 | Chrome adds a Gemini side panel, paid auto browse, and vertical tabs | Any feature a giant can ship in a release |
| 2026-09-08 | Chrome moves to a two-week release cycle (Chrome 153) | A small team forking Chromium without a permanent patch budget |
| 2026-08-31 | Google removes the last Manifest V2 extensions from its store | Promising "uBlock Origin works" |
| 2026-10-21 and 2026-12-01 | DOJ cross-appeal seeks a ban on default-search payments; Mozilla's Google agreement was due to expire (renewal unknown) | Funding a browser from search deals |
| 2026-11-23 | Ladybird ships a first alpha with "no security promises" after about seven years | Building your own engine |
| 2026-10-02 | Kagi drops Orion for Windows and Linux | Multi-platform launch for a tiny team |
| 2026-06 to 2026-11 | No non-WebKit engine has shipped on iPhone; EU advocacy letters continue | iPhone-first |
| 2026-09-11 and 2027-01-01 | EU CRA incident reporting is in force; California requires a browser opt-out signal | "We will handle compliance later" |
| 2026-09-24 | Island raises $400M at $6.4B | Enterprise looks rich, but it is crowded and sales-led |

## How to read this report

Every claim from the research notes carries a source link and a date. Tags show how much to trust it:

| Tag | Meaning |
|---|---|
| [Verified] | Stated on an official or primary page, or confirmed by several sources in the notes. |
| [Single source] | One secondary source only (press, Wikipedia, analyst). |
| [Vendor claim] | Comes from a company, or someone with a commercial interest, describing itself or a rival. |
| [Snippet only] | The researchers saw only a search-result summary, not the page. |
| [Conflict] | Sources disagree. The report says which version is better supported and why. |
| [Estimate] | Arithmetic or judgment based on numbers in the notes. |
| [Assumption] | My working guess. It must be tested. |
| [General knowledge, not verified in this research] | Background I added. Treat as unchecked. |

Plain-English analogies and glossary definitions are teaching aids, not factual claims. Where the notes did not cover a required item, the report says "not verified in this research". Legal topics are **not legal advice**; Part 10 lists what needs a professional.

## Table of contents

1. Browser industry 101
2. Competitor analysis (with comparison matrix)
3. Market opportunity report
4. Product strategy (seven directions, one recommendation)
5. Feature prioritization and roadmap
6. UX/UI blueprint
7. Technical decision brief
8. Business model analysis
9. Risk assessment
10. Initial product requirements document (PRD), including legal, privacy and compliance
11. Strategic recommendations (ten direct answers)
12. Research limitations and open questions
13. Glossary

---

## Part 1. Browser industry 101: the engine is the kitchen, but the product is the whole restaurant

### 1.1 What a browser is

A browser is a program that fetches web pages and turns the code in them into something you can read and click. Think of a restaurant. The **kitchen** (the "engine") turns a recipe (website code) into a dish (the page). Customers also need a front door, a dining room, waiters, a cashier, a security guard and a delivery service. Those are the address bar, tabs, settings, sync, updates and security. A new browser company spends most of its effort on everything except the kitchen.

Modern browsers run many small programs at once. One privileged "browser process" handles the address bar, bookmarks, network and file access. It manages many sandboxed "renderer" processes, one per site or tab, plus a graphics process ([Chrome for Developers, "Inside look at modern web browser", part 1](https://developer.chrome.com/blog/inside-browser-part1); series is undated, about 2018 inferred from the URL, so some details such as plugin processes are legacy) [Verified]. A **sandbox** is a locked, windowless room. Web code runs inside it and must ask the browser process for anything sensitive. Chrome's design assumes sandboxed code may be malicious ([Chromium sandbox design](https://chromium.googlesource.com/chromium/src/+/main/docs/design/sandbox.md)) [Verified]. A from-scratch engine ends up with the same shape: Ladybird's October 2026 newsletter describes sandboxed renderers, per-site processes and partitioned caches ([Ladybird, 2026-10-31](https://ladybird.org/newsletter/2026-10-31)) [Verified].

The trade-off is memory. Separate rooms duplicate shared machinery, and Chrome's "Site Isolation" cost roughly 10-13% more memory with many tabs when launched ([Chromium site isolation](https://www.chromium.org/Home/chromium-security/site-isolation/)) [Verified, older figure].

The Chromium open-source project is about **39 million lines of code** ([Wikipedia: Chromium](https://en.wikipedia.org/wiki/Chromium_(web_browser))) [Single source]. That figure includes tests and third-party code, so it overstates what a small team must understand; the Blink rendering part is about 3 million lines per an Open Hub page seen only as a search snippet [Snippet only].

### 1.2 The parts of a browser, and which ones you would build

| Part | What it does in plain words | Who supplies it if you build on Chromium | Why a founder cares |
|---|---|---|---|
| Rendering engine (Blink) | Turns page code into pixels | Inherited free | Same as Chrome, so sites mostly work |
| JavaScript engine (V8) | Runs the page's programs | Inherited free | Speed is equal across Chromium browsers |
| Networking, security sandbox | Fetches pages, locks away risky code | Inherited free | But you must ship every fix quickly |
| **UI shell** (tabs, address bar, sidebar, settings) | What the user touches | **You build** | This is your product |
| Extensions system | Add-ons | Inherited, but store access is not guaranteed | Needed for ad blockers, password tools |
| **Sync** (bookmarks, tabs, passwords across devices) | Same data on every device | **You run servers** | Google cut Chrome Sync off for other Chromium browsers on 2021-03-15 |
| **Auto-update** | Keeps users safe | Open-source updater exists; **you run the server** | Security depends on it |
| Crash reports, usage data | Find bugs | You build or buy | Has privacy-law consequences |
| Safe Browsing (bad-site warnings), video DRM, some codecs | Warnings; Netflix-style playback | Google or others license these | Not freely usable in a commercial fork |

Sources: Chrome versus Chromium differences (updates, sync keys, Widevine DRM, licensed codecs) are in [Wikipedia: Chromium](https://en.wikipedia.org/wiki/Chromium_(web_browser)) [Single source]; the 2021 sync cutoff is in [Computerworld](https://www.computerworld.com/article/3603917/google-to-cut-off-other-chromium-based-browsers-from-access-to-services-such-as-sync.html) and [OMG! Ubuntu](https://www.omgubuntu.co.uk/2021/01/chromium-sync-google-api-removed) [Verified, older fact]; the updater is in [Chromium updater design doc](https://chromium.googlesource.com/chromium/src.git/+/HEAD/docs/updater/design_doc.md) [Verified]; API keys and Safe Browsing terms are in [Chromium API keys](https://www.chromium.org/developers/how-tos/api-keys/) and [Google Safe Browsing terms](https://developers.google.com/safe-browsing/terms) [Verified].

### 1.3 What happens when you type a web address

```
You type  example.com  and press Enter
   |
   v
[1] Address bar decides: is this a web address or search words?
   |
   v
[2] DNS lookup: "What is the numeric address of example.com?"   (phone book)
   |
   v
[3] Connect and lock: TCP handshake, then TLS (agree a secret code)
   |    fresh HTTPS connection = 2 round trips (TLS 1.3) or 3 (TLS 1.2)
   v
[4] HTTP request: "Please send the page"  ->  server sends HTML
   |
   v
[5] Browser picks (or starts) a sandboxed renderer for this site
   |
   v
[6] Parse: HTML becomes the DOM (tree of page parts); CSS becomes style rules
   |    JavaScript can pause or change any step
   v
[7] Layout: where does each box go, how big is it?
   |
   v
[8] Paint: list of draw instructions  -->  [9] Composite: layers sent to the GPU
   |
   v
You see the page.  Goal: a fresh picture every 16.7 ms (60 per second)
```

Why this matters: a "round trip" is one message to the server and back, so distance to the server, not just download speed, delays the first pixel. The first chunk of HTML is only about **14 KB**, so what a page needs to start drawing should fit there. A smooth frame must finish in about **16.7 ms**, and long JavaScript tasks block drawing and cause "jank" ([MDN, How browsers work](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work); [Chrome for Developers, parts 2 and 3](https://developer.chrome.com/blog/inside-browser-part2)) [Verified]. HTML parsing is forgiving: badly nested tags are repaired rather than rejected, which is one reason copying other engines' quirks is so hard ([part 3](https://developer.chrome.com/blog/inside-browser-part3)) [Verified]. The notes did not cover HTTP/3 (QUIC) or DNS-over-HTTPS; those are not verified in this research.

### 1.4 Engines: only three are alive at full strength

| Engine (JavaScript engine) | Owner | Used by | Status as of 2026-11-29 |
|---|---|---|---|
| **Blink** (V8) | Google (inside Chromium) | Chrome, Edge, Brave, Opera, Vivaldi, Arc/Dia, Samsung Internet, Electron, CEF | Dominant. Blink was forked from WebKit in 2013 |
| **WebKit** (JavaScriptCore) | Apple | Safari, and every iPhone browser outside narrow EU/Japan exceptions | Apple-controlled |
| **Gecko** (SpiderMonkey) | Mozilla | Firefox, Zen, Floorp, LibreWolf, Mullvad and Tor | Mozilla calls it "the only independent browser engine left" |
| LibWeb (LibJS) | Ladybird, a non-profit | Ladybird | First alpha 2026-11-23, "no security promises" |
| Servo | Linux Foundation Europe; Igalia maintains | Embedding; no consumer browser | 0.1.0 on crates.io 2026-04-13; donation and grant funded |
| Flow | Ekioh (company) | Set-top boxes | About 90% of web-platform tests in 2025, "far from a daily driver" |

Sources: [Wikipedia: Browser engine](https://en.wikipedia.org/wiki/Browser_engine) [Single source]; [Mozilla blog, 2025-09-08](https://blog.mozilla.org/en/mozilla/internet-policy/defending-an-open-web/) [Verified, Mozilla's own claim]; [Ladybird alpha post](https://ladybird.org/posts/alpha) and [servo.org](https://servo.org/) [Verified]; [The Register, 2025-04-30](https://www.theregister.com/2025/04/30/flow_browser_web_tests/) [Single source].

**Engine usage.** StatCounter publishes browser shares, not engine shares. Adding up October 2026 browsers by engine gives about **78% Blink** (Chrome 68.79 + Edge 5.36 + Opera 2.16 + Samsung 2.05), **16.6% WebKit** and **2.6% Gecko** [Estimate, my arithmetic from [StatCounter](https://gs.statcounter.com/browser-market-share)]. True WebKit share is higher because Chrome and Firefox on an iPhone are WebKit underneath ([MacRumors, 2026-06-17](https://www.macrumors.com/2026/06/17/webkit-rule-costs-ios-users-browser-performance/)) [Single source]. Any new engine starts near 0% of a world where websites are tested on Blink and Safari first.

### 1.5 "Frameworks": ways to put an engine inside your own app

"Browser framework" has no formal definition in the notes. In practice it means a kit that lets you embed an engine. The engine is a car engine, the framework is an engine crate with a mounting kit, and the browser is the finished car.

| Kit | What it is | Notes |
|---|---|---|
| Electron | Desktop-app framework that bundles Chromium and Node.js ([Electron docs](https://www.electronjs.org/docs/latest/)) | Slack is cited as an Electron app. You ship your own Chromium: consistent but heavy |
| CEF (Chromium Embedded Framework) | Embeds Chromium in native apps | Spotify's desktop client uses it. Its maintainer said most embedders will not adopt a two-week cycle ([chromium-dev thread, Mar 2026](https://groups.google.com/a/chromium.org/g/chromium-dev/c/5vUehrJFTlA)) |
| WebView2 | Microsoft's way to embed Edge's engine in Windows apps | Evergreen mode (always updated) or Fixed Version mode ([Microsoft Learn, updated 2026-10-02](https://learn.microsoft.com/en-us/microsoft-edge/webview2/)) |
| Android WebView | Updatable Chromium component on Android | Four release channels ([Chromium docs](https://chromium.googlesource.com/chromium/src/+/main/android_webview/docs/prerelease.md)) |
| WKWebView | Apple's embedded web view | Not verified in this research. [General knowledge, not verified in this research]: it is WebKit-based |
| Qt WebEngine | Chromium wrapper for Qt apps | Named by Igalia as a "hybrid runtime" ([Igalia, 2024-03-05](https://blogs.igalia.com/dape/2024/03/05/maintaining-downstreams-of-chromium-why-downstream/)) |

**Founder takeaway.** Wrapping a web view gives you a window onto someone else's browser, not a browser. It also hits a Google rule: since 2021-09-30, Google blocks its own sign-in inside embedded web views (`disallowed_useragent`) ([Google Developers blog](https://developers.googleblog.com/en/upcoming-security-changes-to-googles-oauth-20-authorization-endpoint-in-embedded-webviews/)) [Verified, older fact]. A work browser must let people sign in to Google Workspace, so this path is out. The notes did not test whether the rule affects a full Chromium-based browser; they note only that sign-in to unmodified Chromium builds "generally fails" without allow-listed keys ([Chromium API keys](https://www.chromium.org/developers/how-tos/api-keys/)) [Verified]. That must be tested early.

### 1.6 Why browsers on the same engine still feel different

Most challengers share the engine and differ in the layers around it. Picture a layer cake:

```
+-----------------------------------------------------------+
| 5. Brand, distribution, defaults  (who installs you, why) |
| 4. Cloud services: account, sync, AI, search deal, store  |
| 3. UI shell: tabs, sidebar, address bar, settings         |
| 2. Your patch layer: privacy, ad blocking, built-in tools |
| 1. Engine and platform: Chromium (identical for everyone) |
+-----------------------------------------------------------+
```

Igalia lists why companies keep Chromium downstreams: changes upstream will not accept, differentiation in UX, security or privacy, brand, and OS adaptation. Its examples are Brave (privacy choices), Arc (user experience) and Edge (Windows integration and corporate features) ([Igalia, 2024-03-05](https://blogs.igalia.com/dape/2024/03/05/maintaining-downstreams-of-chromium-why-downstream/)) [Verified]. Brave keeps its changes in a "brave-core" repository and patches Chromium where needed ([brave-core](https://github.com/brave/brave-core)) [Verified]. Vivaldi's maintainer says its changes sit mostly in a separate module.

The thicker your patch layer (layer 2), the more it costs to re-apply it on every Chromium release. Vivaldi reports that about **10% of patched files** hit merge conflicts, a rebase takes several workdays, build fixes several more, and testing weeks. It estimates that keeping up with a four-week cycle with many patches would need "at least two full teams" ([Vivaldi, undated](https://vivaldi.com/?p=441493)) [Verified, vendor's own account]. Most "innovation" in Arc, Dia, Brave and Vivaldi sits in layers 2 to 4, and the lesson for a small team is to **keep layer 2 thin**.

### 1.7 Build from scratch, fork, or wrap? Honest costs

| Option | What it means | Public anchors for time and team | Main benefit | Main danger |
|---|---|---|---|---|
| Wrap a system web view or Electron/CEF | Your app shows web content with someone else's engine | Weeks to months, handful of engineers [Estimate] | Fastest | Not a real browser; Google sign-in rule above; limited control |
| **Fork Chromium (thin shell)** | Copy Chromium, add your layers, re-apply on each release | First usable build in months [Estimate]; a 5-15 person team can maintain a thin shell on 1-2 desktop platforms [Estimate]; Vivaldi has about 60 staff, Brave an estimated 340-357 | Best web compatibility on day one | Permanent upgrade treadmill; Google leverage (keys, Safe Browsing, DRM, store) |
| Fork Gecko (Zen model) | Copy Firefox's engine | Zen: small volunteer team, about 500K users after two years [Vendor claim, no telemetry] | Independence; full ad-blocker extensions | Mozilla trademark rules; compatibility gaps; Mozilla's funding depends on Google |
| WebKit-based (Orion model) | Use Apple's engine | Orion: six developers, then dropped Windows and Linux in Oct 2026 | Fast on Apple devices | Apple platforms only in practice |
| **Build an engine from scratch** | Write everything | Ladybird: started 2019, first alpha 2026-11-23, 4-8 full-time engineers since 2024, non-profit, beta 2027 and stable 2028 planned [Single source] | Independence | Years of donor money; alpha has crashes, broken sites, "no security promises" |

Sources: [Vivaldi](https://vivaldi.com/?p=441493); [Dealroom on Brave](https://dealroom.co/companies/brave/) [Snippet only, third-party estimate]; [Wikipedia: Vivaldi Technologies](https://en.wikipedia.org/wiki/Vivaldi_Technologies) [Single source]; [PiunikaWeb on Zen, 2026-06-11](https://piunikaweb.com/2026/06/11/zen-indie-browser-500000-users/); [Kagi/Orion blog](https://blog.kagi.com/orion); [Digital Trends](https://digitaltrends.com/computing/kagi-is-pulling-orion-from-windows-and-linux-leaving-its-cross-browser-extension-dream-behind/); [Ladybird](https://ladybird.org/) and [Wikipedia: Ladybird](https://en.wikipedia.org/wiki/Ladybird_(web_browser)); team size from [urandom.io, 2026-05-09](https://urandom.io/blog/2026-05-09-the-browser-with-no-ad-sales-department) [Single source; the Ladybird homepage says only "a small full-time engineering team"].

Two timing facts matter. First, **Chrome moved to a two-week stable release cycle starting with Chrome 153 on 2026-09-08** (announced 2026-03-03), with weekly security updates since 2023 ([Chrome for Developers](https://developer.chrome.com/blog/chrome-two-week-release)) [Verified]. Fork maintainers on the Chromium developer list say this "adds more strain" and that sites show "obsolete browser" warnings when a fork is two to three weeks behind ([chromium-dev thread, from 2026-03-04](https://groups.google.com/a/chromium.org/g/chromium-dev/c/5vUehrJFTlA)) [Verified]. Second, Brave publishes a schedule that ships within about 24 hours of each Chromium release ([Brave release schedule](https://github.com/brave/brave-browser/wiki/Brave-Release-Schedule)) [Verified]. **That is the standard a fork is measured against.** About 26 major rebases and about 52 security windows a year follows from the cadence [Estimate].

### 1.8 The biggest challenges of launching a browser

1. **Web compatibility.** Sites are built for Chrome first. Google Workspace says Chrome is "fully supported" and Firefox and Safari "work well" but lack offline mode ([Google Workspace](https://knowledge.workspace.google.com/admin/support/troubleshooting/supported-browsers-for-google-workspace)) [Verified]. Vivaldi had to send a Chrome-like user-agent in 2019 because sites rejected it ([The Register, 2019](https://www.theregister.com/2019/12/19/vivaldi_user_agent/)) [Single source, older].
2. **Security patching on someone else's clock.** Google fixed eight actively exploited Chrome zero-days in 2025 and 6-7 through early September 2026 ([BleepingComputer, 2026-09-09](https://www.bleepingcomputer.com/news/security/google-patches-seventh-chrome-zero-day-exploited-in-attacks-this-year/)) [Single source; the article says "seventh" but lists six, so treat as 6-7 [Conflict]]. Every Chromium fork inherits these bugs.
3. **Distribution inertia.** Defaults decide most choices. Edge's 13.24% desktop share and Safari's 21.91% mobile share come from bundling ([StatCounter desktop](https://gs.statcounter.com/browser-market-share/desktop/worldwide), [mobile](https://gs.statcounter.com/browser-market-share/mobile/worldwide)).
4. **Google-controlled pieces.** Sync, Safe Browsing (free API is non-commercial only), Widevine DRM (license required, small projects have been refused or kept waiting) and Chrome Web Store access are not yours by right ([Google Widevine overview](https://developers.google.com/widevine/drm/overview); [Metastream report, 2019](https://www.osnews.com/story/129731/i-tried-creating-a-web-browser-and-google-blocked-me/) [Snippet only, anecdotal]).
5. **iPhone rules.** Apple requires WebKit for iOS browsers; EU and Japan exceptions exist but no vendor has shipped a non-WebKit engine ([Apple EU page](https://developer.apple.com/support/alternative-browser-engines/); [MacRumors, 2026-06-17](https://www.macrumors.com/2026/06/17/webkit-rule-costs-ios-users-browser-performance/)).
6. **A way to earn money** that does not depend on tens of millions of users (Part 8).
7. **Trust.** Arc's shutdown and Kagi's platform cuts produced visible user anger; TidBITS called The Browser Company "entirely untrustworthy" ([TidBITS, 2026-10-26](https://tidbits.com/2026/10/26/the-browser-company-kicks-arc-to-the-curb-on-22-december-2026/)) [Single source, opinion].


---

## Part 2. Competitor analysis: most "unique" features are copied within a year, so only a few are real advantages

**Scope and honesty note.** This part covers Chrome, Edge, Firefox, Safari, Brave, Opera, Arc and Dia, Vivaldi, DuckDuckGo and Zen, then other emerging products. Reddit was unreachable for every researcher, so user complaints come mostly from Hacker News, Product Hunt, forums seen through search summaries, and press. Many per-browser dimensions were not verified (Chrome tab groups, Edge sleeping tabs, Safari sync, Opera tab features, Brave vertical tabs). They are marked "not verified in this research" rather than filled in from memory.

### 2.1 Market snapshot (StatCounter, October 2026)

| Browser | All platforms | Desktop | Mobile | Self-reported users (unaudited unless stated) |
|---|---|---|---|---|
| Chrome | 68.79% | 66.98% | 70.37% | 3.8 billion ([TNW, 2026-04-22](https://thenextweb.com/news/google-chrome-enterprise-ai-coworker-agentic-browser)) versus 3.62 billion ([Wikipedia, March 2026](https://en.wikipedia.org/wiki/Google_Chrome)) [Conflict; both are vendor-origin figures] |
| Safari | 16.59% | 7.83% | 21.91% | Not published |
| Edge | 5.36% | 13.24% | n/a | Not published |
| Firefox | 2.57% | 5.72% | 0.61% | About 200M monthly ([Mozilla, 2026-10-12](https://blog.mozilla.org/en/firefox/introducing-firefox-enterprise/)) versus 145M ([Mozilla strategy, June 2025](https://blog.mozilla.org/wp-content/blogs.dir/278/files/2025/11/Mozilla-Summary-Portfolio-Strategy.pdf)) [Conflict, unexplained] |
| Opera | 2.16% | 2.65% | 1.88% | 279M average monthly users across all Opera products in Q3 2026 ([Opera 6-K](https://www.sec.gov/Archives/edgar/data/0001737450/000173745026000025/opra-ex99_1.htm)) [Verified]; desktop 100M in Oct 2026 |
| Brave | not listed | 1.01% | 0.02% | 130.77M monthly in Oct 2026 ([PiunikaWeb, 2026-11-03](https://piunikaweb.com/2026/11/03/brave-130-million-monthly-active-users/)) [Vendor claim] |
| Vivaldi, DuckDuckGo, Zen, Dia | not tracked | | | Vivaldi 4.0M claimed versus about 2.4M in one outlet [Conflict]; Zen about 500K "users" or "weekly downloads" [Conflict]; Dia and the DuckDuckGo browser: none published |

Sources: StatCounter [all platforms](https://gs.statcounter.com/browser-market-share), [desktop](https://gs.statcounter.com/browser-market-share/desktop/worldwide), [mobile](https://gs.statcounter.com/browser-market-share/mobile/worldwide). StatCounter is noisy. Chrome desktop swung between 65% and 78% in two years, and Brave's share fell in Sept-Oct 2026 while Brave reported growth, which looks like a detection change (market notes, based on StatCounter monthly exports). Use shares as a range, never as a one-month trend. Cloudflare's 2025 data shows the same shape: Safari 79% of iOS, Chrome 85% of Android ([Cloudflare Radar 2025](https://blog.cloudflare.com/radar-2025-year-in-review)) [Verified, covers traffic to Cloudflare-served sites only].

### 2.2 Profiles of the ten browsers

Each profile covers audience, value proposition, key features and why they exist, UI and tabs, privacy and security, performance, extensions, AI, customization and sync, strengths and weaknesses, complaints, and pricing. The last row gives my verdict on whether it is a real competitive advantage.

#### Google Chrome

| Dimension | Findings |
|---|---|
| Audience and promise | Mass market and enterprise (Chrome Enterprise Premium $6 per user per month) ([TNW](https://thenextweb.com/news/google-chrome-enterprise-ai-coworker-agentic-browser)). Google now pitches an AI "work" browser: Gemini side panel, an agent that completes tasks, Google-app integration ([Google blog, 2026-01-28](https://blog.google/products-and-platforms/products/chrome/gemini-3-auto-browse/)) [Verified] |
| Key features and why | **Gemini side panel** (help without leaving the tab). **Auto browse** (multi-step chores such as comparing flights or filling forms; pauses for confirmation before purchases; US preview for paying Google AI Pro/Ultra). **Connected apps** (Gmail, Calendar, Maps). **Vertical tabs and reading mode** (announced 2026-04-07; show full tab titles for people with many tabs) ([Google blog](https://blog.google/products-and-platforms/products/chrome/new-chrome-productivity-features/)) [Verified] |
| UI and tabs | The Gemini button shrinks the page area ([The Register, 2026-01-29](https://www.theregister.com/2026/01/29/chrome_gemini_pane/)). AI Mode sits in the address bar with a "+" menu ([9to5Google, 2026-02-21](https://9to5google.com/2026/02/21/chrome-address-bar-ai-mode/)); a Canary-only flag that sends all queries to AI had "no current plans" to ship ([Chrome Unboxed, 2026-06-05](https://chromeunboxed.com/a-new-google-test-is-sending-chrome-users-straight-to-ai-mode-in-search/)). Memory Saver sleeps idle tabs except those with audio, calls, forms or pinned status ([Chrome Help](https://support.google.com/chrome/answer/12929150?hl=en)). Tab groups and other tab features: not verified in this research |
| Privacy and security | Privacy Sandbox ad-tech APIs retired 2025-10-17; third-party cookies stay a user choice ([Privacy Sandbox blog](https://privacysandbox.google.com/blog/update-on-plans-for-privacy-sandbox-technologies)) [Verified]. Agent safety design: a second "critic" model, limits on which sites the agent can read or write, confirmations; Google admits its classifier "cannot flag everything" ([Google Security blog, 2025-12-08](https://blog.google/security/architecting-security-for-agentic/)) [Verified] |
| Performance | Google reports Speedometer 3.1 = 61 and JetStream 3 = 469 on an M5 MacBook Pro, with no rival scores ([MacRumors, 2026-06-05](https://www.macrumors.com/2026/06/05/chrome-browser-speed-record-2026/)) [Vendor claim]. In a vendor memory test Chrome used 8.25 GB for 20 tabs on a Mac ([Sigma, 2026-09-11](https://www.sigmabrowser.com/blog/browser-ram-benchmark-20-tabs)) [Vendor claim] |
| Extensions | Manifest V3 only. Google removed all remaining Manifest V2 extensions from its store on 2026-08-31 ([Chrome timeline](https://developer.chrome.com/docs/extensions/develop/migrate/mv2-deprecation-timeline)) [Verified]. Full uBlock Origin is gone. A peer-reviewed study found "no statistically significant reduction" in blocking for four MV3 blockers ([arXiv 2503.01000](https://arxiv.org/abs/2503.01000)) while users and critics disagree [Conflict] |
| AI | Gemini side panel (US desktop), auto browse (paid), on-device Gemini Nano for scam detection. In May 2026 a researcher alleged Chrome silently saves a roughly 4 GB model file; Engadget reproduced it on one of two Macs; Google says users can switch it off in Settings > System ([Engadget, 2026-05-06](https://www.engadget.com/2166113/chrome-downloads-a-4gb-ai-file-without-user-consent-researcher-alleges/)) [Single source, disputed] |
| Customization and sync | Google-account sync; new-tab layout and address-bar position now sync across mobile devices ([App Store listing](https://apps.apple.com/us/app/google-chrome/id535886823)). A passphrase option stops Google reading synced data ([Chrome Help](https://support.google.com/chrome/answer/165139)) |
| Strengths | Reach (about 69% of views), the Google account graph, the compatibility target for every site, a large security team, free Gemini features |
| Weaknesses and complaints | Layout cost of AI, a possible silent model download, loss of full uBlock Origin. The App Store rating is still 4.7 from 4.1M ratings, so complaints are concentrated among power users and press ([App Store](https://apps.apple.com/us/app/google-chrome/id535886823)) |
| Pricing | Free. Agentic features need a paid Google AI plan; Enterprise Premium $6 per user per month. Chrome is a funnel for search, ads and Gemini |
| **Real advantage?** | **Yes, but not copyable:** distribution and the Google account. Vertical tabs and the AI panel are feature-matching. An independent cannot out-integrate Google, so it must offer what Google's business model cannot: no nags, and neutrality across vendors |

#### Microsoft Edge

| Dimension | Findings |
|---|---|
| Audience and promise | Windows users by default, plus organizations (the 2026 release notes are dominated by Edge for Business) ([Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)). Promise: Copilot, security and productivity in the browser |
| Key features and why | **Multi-tab reasoning** (compare info across tabs). **Journeys** (groups past browsing into topic cards so you can resume; free on desktop in English markets). **Remix** (rewrites the look of pages, Edge 158, 2026-11-19). **Workspaces V2** (switch work contexts in-window, Edge 158). **Split screen**. **Scareware blocker** and SmartScreen ([Edge blog, 2026-05-13](https://blogs.windows.com/msedgedev/2026/05/13/new-updates-to-edge-across-desktop-and-mobile/); release notes) [Verified] |
| UI and tabs | The new tab page merges chat, search and navigation. Vertical tabs and sleeping tabs were not on the pages the researchers read. A trade-press snippet says Edge promoted vertical tabs again in April 2026 [Snippet only]; sources disagree on when Edge first shipped them [Conflict] |
| Privacy and security | Copilot's access to browsing history is opt-in via "Page Context", with visible cues when Copilot is acting ([Edge blog, 2025-10-23](https://blogs.windows.com/msedgedev/2025/10/23/meet-copilot-mode-in-edge-your-ai-browser/)) [Verified]. Enterprise: data-leak controls, Sentinel, Intune |
| Performance | Test-dependent: 1,486 MB for 4 tabs on Windows in 2025, but 1,827 MB for 10 tabs in 2026, heavier than Chrome in the second test ([Notebookcheck](https://www.notebookcheck.net/Checking-how-much-RAM-popular-Web-browsers-use.975889.0.html); [MakeUseOf via Techwalla](https://www.techwalla.com/13780209/brave-vs-chrome-vs-edge-vs-firefox-performance-explained)) |
| Extensions | Chromium-based; imports Chrome and Google-account data. Manifest V2 was disabled in Canary on 2025-03-02 ([Wikipedia: Edge](https://en.wikipedia.org/wiki/Microsoft_Edge)) [Single source]. The Edge Add-ons store: not verified in this research |
| AI | Microsoft "retired" Copilot Mode on 2026-05-13 and folded features into Edge. Agentic "Browse with Copilot" needs Microsoft 365 Premium, US only ([Edge blog](https://blogs.windows.com/msedgedev/2026/05/13/new-updates-to-edge-across-desktop-and-mobile/)) [Verified] |
| Customization and sync | AI theme generator, Remix. Sync details: not verified in this research |
| Strengths and weaknesses | Strength: Windows bundling (13.24% of desktop), enterprise controls, Chromium compatibility. Weakness: a reputation for nudging users |
| Complaints | Mozilla-commissioned research and a post on 2026-10-07 say Windows steers links and defaults to Edge outside the EU ([Mozilla blog](https://blog.mozilla.org/en/mozilla/over-the-edge-2-100-days-later/)) [Vendor claim: Mozilla is a competitor, and Microsoft's reply was not found]. A report funded by the Browser Choice Alliance (members include Google) found 10 dark patterns ([Computer Weekly](https://www.computerweekly.com/news/366645664/Study-reveals-Microsoft-tactics-to-lure-Windows-users)) [Snippet only]. App Store rating 4.7 from 606K |
| Pricing | Free. Agentic features gated by Microsoft 365 Premium. Edge for Business is "inbox on Windows" at no extra cost with Microsoft 365 ([Microsoft](https://explore.microsoft.com/en-us/edge/business/)) |
| **Real advantage?** | **Yes for enterprise and Windows:** bundling plus management tools. Retiring Copilot Mode shows a separate "AI browser" framing was not needed |

#### Mozilla Firefox

| Dimension | Findings |
|---|---|
| Audience and promise | Privacy- and control-minded users. Mozilla's pitch is protection, focus and control ([Firefox features](https://www.firefox.com/en-US/features/)). The new CEO (named 2025-12-16) wants Firefox to become "a modern AI browser" with AI that is easy to turn off ([OMG Ubuntu, 2025-12-18](https://www.omgubuntu.co.uk/2025/12/mozilla-new-ceo-firefox-ai-browser-strategy)) |
| Key features and why | **Total Cookie Protection** (cookies cannot follow you across sites). **Vertical tabs** (Firefox 136, 2025-03-05; full titles). **Tab groups**. **Smart Window** (beta assistant that sees tabs and history; needs a Mozilla account). **Built-in free VPN** (about 1.5M sign-ups and 800K active by mid-June 2026). **AI Controls** (a global kill switch, Firefox 148) ([TNW, 2026-06-12](https://thenextweb.com/news/mozilla-firefox-ai-kill-switch-1-percent-smart-window-vpn); [The Register, 2026-02-03](https://www.theregister.com/2026/02/03/firefox_ai_kill_switch/)) |
| UI and tabs | "Nova" redesign (rounder tabs, a "Window density" setting; the rollout version differs across sources) ([It's FOSS, 2026-09-29](https://itsfoss.com/news/firefox-nova-redesign/)) [Conflict on version]. Mozilla removed vertical tabs' auto-collapse after complaints |
| Privacy and security | Strongest default privacy of the big four. Smart Window "memories" are fed by default from chats and browsing unless turned off ([It's FOSS, 2026-05-27](https://itsfoss.com/firefox-smart-window/)). Tor Browser removed Firefox's AI features |
| Performance | Test-dependent: among the lowest RAM in 2025 Windows and 2026 Mac tests, but highest in a 2026 Windows VM test; Brave's own test used an old Firefox build ([Notebookcheck](https://www.notebookcheck.net/Checking-how-much-RAM-popular-Web-browsers-use.975889.0.html); [Brave blog](https://brave.com/blog/brave-outperforms-other-browsers/)). No independent 2026 benchmark was found |
| Extensions | Keeps full uBlock Origin; Mozilla said on 2026-08-10 its support "isn't going anywhere" ([PC Gamer](https://pcgamer.com/software/browsers/firefox-stunts-on-edge-as-microsoft-gears-up-to-neuter-adblockers-ublock-origin-isnt-going-anywhere)) [Snippet only] |
| AI | Backlash on announcement, then controls. The CEO said about 1% of users turned AI off entirely and about 3% disabled some features, and called AI "largely non-profitable" ([TNW](https://thenextweb.com/news/mozilla-firefox-ai-kill-switch-1-percent-smart-window-vpn)) [Vendor statement] |
| Customization and sync | Firefox Sync with end-to-end encryption in its 2018 design ([Mozilla Hacks](https://hacks.mozilla.org/2018/11/firefox-sync-privacy/)); not re-checked for 2026. Other customization: not verified |
| Strengths and weaknesses | Strength: independent engine, full ad blocking, trust among enthusiasts. Weakness: share keeps falling (2.57%) and **about 86% of revenue comes from one customer** (Mozilla's 2024 audited statements, read by a researcher; table text was scrambled) ([Mozilla financials](https://stateof.mozilla.org/pdf/Mozilla%20Fdn%202024%20-%20AuditedFinancials.pdf)) |
| Complaints | AI direction ("Why not make them disabled by default?"), the February 2025 Terms of Use rewrite, trust ([HN 46316409](https://news.ycombinator.com/item?id=46316409); [TechCrunch, 2025-03-03](https://techcrunch.com/2025/03/03/mozilla-rewrites-firefoxs-terms-of-use-after-user-backlash/)). HN skews technical and hostile to AI |
| Pricing | Free. Royalties $498.2M of $680.4M revenue in 2024. **Its Google search agreement was set to expire on 2026-12-01; no source says whether it was renewed** ([Mehta opinion, finding 100](https://storage.courtlistener.com/recap/gov.uscourts.dcd.223205/gov.uscourts.dcd.223205.1436.0.pdf)) |
| **Real advantage?** | **Partly:** engine independence and a credible "you control AI" stance. But it is funding-fragile |

#### Apple Safari

| Dimension | Findings |
|---|---|
| Audience and promise | Apple device owners. Promise: integrated and private. Apple says Safari's intelligence works "without exposing personal browsing data to anyone, including Apple" ([Apple newsroom, 2026-09-14](https://www.apple.com/ie/newsroom/2026/09/next-generation-of-apple-intelligence-available-today/)) [Vendor claim] |
| Key features and why | iOS 26: **Compact, Top or Bottom** tab bar layouts, tab groups and profiles, **advanced fingerprinting protection on by default**, Digital Credentials in Wallet ([MacRumors guide, 2025-06-27](https://www.macrumors.com/guide/ios-26-safari-features/)). iOS 27 (shipped 2026-09-14): **AI tab auto-grouping**, **Notify Me** (watch a page for a restock or price drop), **Describe an Extension** |
| UI and tabs | Apple silently removed the Compact layout on Mac and iPad in version 26.0 and restored it as an option in 26.4 (2026-03-26) ([SlashGear, 2025-10-01](https://www.slashgear.com/1981527/safari-best-feature-removed-in-macos-tahoe-ipados-26); [9to5Mac, 2026-03-26](https://9to5mac.com/2026/03/26/macos-tahoe-26-4-and-ipados-26-4-add-compact-tab-bar-in-safari/)) [Verified] |
| Privacy and security | Anti-tracking is a default, not a setting. Apple Intelligence uses on-device models and Private Cloud Compute |
| Performance | No independent 2026 benchmark found. One vendor test put Safari highest on RAM of six browsers (8.30 GB, 20 tabs) ([Sigma](https://www.sigmabrowser.com/blog/browser-ram-benchmark-20-tabs)) [Vendor claim] |
| Extensions | Safari web extensions; a new API lets third-party WebKit browsers host them ([WebKit blog](https://webkit.org/blog/16574/webkit-features-in-safari-18-4/)) [Verified] |
| AI | Apple's models were built "in collaboration with Google's Gemini models"; agentic scope is narrow (password upgrades) |
| Customization and sync | Three tab layouts. Sync: not verified in this research |
| Strengths and weaknesses | Strength: default on Apple devices, OS integration. Weakness: iOS 26 redesign bugs and extra taps ([PhoneArena](https://www.phonearena.com/news/Safari-on-iOS-26-is-a-mess-but-you-can-fix-some-of-it_id175463)) [Snippet only]; weak outside Apple hardware |
| Pricing | Free and bundled. Google reportedly paid Apple about **$20 billion** in 2022 for default placement ([Mehta opinion](https://storage.courtlistener.com/recap/gov.uscourts.dcd.223205/gov.uscourts.dcd.223205.1436.0.pdf)) [Verified] |
| **Real advantage?** | **Yes:** default placement and OS integration. Not available to an outsider |

#### Brave

| Dimension | Findings |
|---|---|
| Audience and promise | Privacy-minded mainstream users who want Chromium without Google. Privacy Guides recommends it for easy default privacy ([Privacy Guides, 2026-04-21](https://www.privacyguides.org/news/2026/04/21/brave-launches-paid-bloat-free-brave-origin/)) |
| Key features and why | **Shields** (blocks trackers, cross-site cookies and fingerprinting by default, inside the browser rather than as an add-on). Brave Search, **Leo** AI, VPN, Talk, Wallet, News. **Brave Origin** ($59.99 one-time, launched 2026-04-21) removes the extras ([Brave privacy features](https://brave.com/privacy-features/)) |
| UI and tabs | A fresh 2026 install shows sponsored wallpapers and shortcuts for VPN, Talk and crypto unless turned off ([PiunikaWeb, 2026-05-29](https://piunikaweb.com/2026/05/29/brave-deletes-tweet-mocking-firefox-ads/)) [Snippet only]. Vertical tabs: not verified. Leo can chat with open tabs |
| Privacy and security | Client-side encrypted Sync with an open-source server; on desktop, Safe Browsing requests go through Brave's proxy so Google does not see the IP ([Brave Sync v2 wiki](https://github.com/brave/brave-browser/wiki/Brave-Sync-v2); [Brave privacy policy](https://brave.com/privacy/browser/)) [Verified]. In 2020 it auto-added referral codes to crypto links, then reversed ([Wikipedia: Brave](https://en.wikipedia.org/wiki/Brave_(web_browser))) |
| Performance | **Lowest memory in all four tests** found (two independent, two vendor): 860 MB versus Chrome 1,516 MB for 4 tabs on Windows; 738.8 MB versus 1,460.7 MB for 10 tabs. Brave's own test shows page-load time matching Chrome, so the gain looks like ad blocking, not a faster engine ([Notebookcheck](https://www.notebookcheck.net/Checking-how-much-RAM-popular-Web-browsers-use.975889.0.html); [Brave blog](https://brave.com/blog/brave-outperforms-other-browsers/)) [Verified numbers; the reading is my inference] |
| Extensions | Hosts four Manifest V2 extensions on its own servers (uBlock Origin, uMatrix, NoScript, AdGuard) "for as long as we're able" ([Brave blog](https://brave.com/blog/brave-shields-manifest-v3/)). A June 2026 Beta build reportedly lost them; Stable status is unresolved ([PiunikaWeb, 2026-06-26](https://piunikaweb.com/2026/06/26/latest-brave-beta-drops-support-for-manifest-v2-extensions-but-nightly-remains-unaffected/)) |
| AI | Leo (free and premium; "doesn't retain or share chats"). Agentic "AI browsing" runs in a separate profile with a second checking model, off by default; Brave says guardrails are "not proof of safety" ([Brave Leo](https://brave.com/leo/); [Brave blog](https://brave.com/blog/ai-browsing/)) [Vendor claim] |
| Customization and sync | Shields controls, per-feature disabling in Origin; Sync on Brave's own servers |
| Strengths and weaknesses | Strength: fastest-growing (about +29% in 13 months, company data); built-in blocking survives Manifest V3. Weakness: monetization everywhere creates "bloat" |
| Complaints | "Feature creep"; Leo cannot be removed from the Android address bar ([TechSpot forum digest](https://www.techspot.com/community/topics/brave-is-charging-60-for-a-version-of-its-browser-that-removes-the-features-you-probably-never-wanted.297720/)) [Snippet only]. App Store 4.8 from 683K ratings, the highest of the major browsers |
| Pricing | Free. Ads (users get 70%), search partnerships, VPN and Talk ($59-$199 a year), Origin, Search API ($5 per 1,000 requests). Revenue of about **$100M annualized (March 2025)** is a third-party estimate ([Sacra](https://sacra.com/c/brave/)); a Similarweb estimate of $15-25M was seen only in a search summary [Conflict, Snippet only; no audited figure] |
| **Real advantage?** | **Yes:** native blocking plus its own search and ads stack. It took about ten years, and its monetization costs it trust with some users |

#### Opera (One, GX, Air, Neon)

| Dimension | Findings |
|---|---|
| Audience and promise | A family of products: mainstream (One), gamers (GX, 37M monthly users), wellness (Air), AI power users (Neon), low-end phones (Mini). Promise: monetized distribution plus differentiated variants |
| Key features and why | **GX Control** (caps RAM and CPU so games run), Twitch and Discord sidebars, free ad blocker. **Air** (break reminders). **Neon** (agents for research, browsing and making things; $19.90 a month). **Browser Connector** (links Claude, ChatGPT and other agents to Opera at no token cost to Opera) ([Opera GX](https://www.opera.com/gx); [operaneon.com](https://www.operaneon.com/); [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/opera-ltd-opra-q2-2026-190219834.html)) |
| UI, tabs, customization | Not verified in this research (Tab Islands, Workspaces and Aria were not confirmed). GX themes and sidebars are described |
| Privacy and security | Opera patched a Neon prompt-injection flaw reported by Brave ([Gizmodo, 2025-12-11](https://www.gizmodo.com/opera-wants-20-a-month-for-its-new-ai-browser-you-probably-shouldnt-pay-it-2000698561)); "Paste Protect" against clipboard attacks (2026-07-02, per Wikipedia) |
| Performance | Opera used 1,908 MB for 10 tabs in the MakeUseOf test, second-heaviest of five |
| Extensions | Chromium-based. Says its Manifest V2 position is "unchanged" for now; its store will become MV3-only eventually ([PiunikaWeb, 2026-06-12](https://piunikaweb.com/2026/06/12/chrome-ublock-origin-mv2-brave-firefox-ad-blocker-alternatives/)) |
| AI | Opera's own AI chat is free; Neon agents are paid. Opera says most users engage with AI monthly [Vendor claim] |
| Strengths and weaknesses | Strength: profitable and diversified. Weakness: Google supplies "a substantial portion" of its search revenue; total monthly users fell about 1.8% in a year while revenue per user rose 22% ([Opera 20-F](https://www.sec.gov/Archives/edgar/data/1737450/000173745026000005/opra-20251231.htm); [PPC Land, 2026-11-17](https://ppc.land/opera-loses-5-million-users-but-earns-22-more-from-each-one/)) |
| Complaints | Neon's price versus free AI in Chrome and Edge. Broader complaints were not retrieved |
| Pricing | **Q3 2026 revenue $182.8M (+20%), net income $27.6M, 64% advertising and 36% search**; revenue per user about $2.60 a year; Q4 guidance $198-205M ([Opera Q3 release](https://www.sec.gov/Archives/edgar/data/0001737450/000173745026000025/opra-ex99_1.htm)) [Verified] |
| **Real advantage?** | **Yes for GX's resource limiter and for distribution deals.** Air and Neon look more fashionable; Opera does not report their revenue |

#### Arc and Dia (The Browser Company, owned by Atlassian)

| Dimension | Findings |
|---|---|
| Audience and promise | Arc: design-loving power users. Dia: now "the knowledge worker's browser" with Slack, Google Workspace and Atlassian links; Windows setup asks for a work email ([Atlassian](https://www.atlassian.com/blog/announcements/atlassian-acquires-the-browser-company); [PiunikaWeb, 2026-10-07](https://piunikaweb.com/2026/10/07/dia-browser-windows-launch/)) |
| Key features and why | Arc: Spaces, Boosts, command bar, rules-based tab routing. Dia: chat with tabs from the address bar, **Skills** (saved prompts), opt-in history (up to 7 days), connectors (Slack, Notion, Google Calendar, Gmail), profiles, tab groups, Morning Brief ([Dia changelog](https://www.diabrowser.com/changelog)) |
| UI, tabs, customization | Dia launched with a conventional tab bar ("Arc reinvented core mechanics ... Dia uses conventional versions") and later added optional vertical tabs, nested groups and Focus Mode ([Dia design post, 2025-06-17](https://browsercompany.substack.com/p/the-strategy-behind-dias-design); changelog). Arc Spaces become Dia Profiles |
| Privacy and security | Security team grew from one to five engineers. The Windows build is labelled "early, untested" and "not yet security-tested" ([PiunikaWeb](https://piunikaweb.com/2026/10/07/dia-browser-windows-launch/)) [Single source] |
| Performance, extensions | No data. Chromium-based; imports extensions |
| AI | The agentic experience is **not shipped** as of Oct 2026. Dia phased out its Memory feature and deleted the data on 2026-09-24 ([Dia changelog](https://www.diabrowser.com/changelog)) |
| Sync | Cross-device sync arrived in spring 2026 according to a rival's tracker ([SupaSidebar](https://supasidebar.com/blog/dia-browser-status-tracker)) [Vendor claim: competitor] |
| Strengths and weaknesses | Strength: a parent with 300,000+ business customers ([TechCrunch, 2025-09-04](https://techcrunch.com/2025/09/04/atlassian-to-buy-arc-developer-the-browser-company-for-610m)). Weakness: **trust**. TidBITS called the company "entirely untrustworthy"; HN threads doubt it ([HN 45126358](https://news.ycombinator.com/item?id=45126358)) |
| Complaints | AI paywalled while Chrome and Edge give similar help free. Product Hunt users praise design and tab management but "won't pay" $20 ([PiunikaWeb, 2026-08-18](https://piunikaweb.com/2026/08/18/dia-announces-expensive-monthly-ai-plans/); [Product Hunt](https://www.producthunt.com/p/dia-browser/dia-announcing-new-pricing-plans)) [Small samples] |
| Pricing | Since 2026-08-17, for new Mac users: Free (no AI), **$20 a month** (connectors, tab context), **$100 a month** (reports, Morning Brief, more usage). One summary said $10 for the middle tier; two sources say $20 [Conflict; $20 is better supported]. Atlassian paid **$610M cash** (announced 2025-09-04) for a company that had raised $50M at $550M ([TechCrunch](https://techcrunch.com/2025/09/04/atlassian-to-buy-arc-developer-the-browser-company-for-610m)), and expects no material financial effect until at least 2028 ([The Register](https://www.theregister.com/2025/09/04/atlassian_browser_company/)) |
| **Why Arc stalled** | The company's own letter of 2025-05-26 names a "novelty tax". Only **5.52%** of daily users used more than one Space, 4.17% used Live Folders, and retained users were "fanatics" ([Letter to Arc Members](https://browsercompany.substack.com/p/letter-to-arc-members-2025)) [Verified, company statement]. Arc stops working on **2026-12-22**. One research note found the date uncorroborated, but TechCrunch, TidBITS and Wikipedia agree, so it is [Verified] |
| **Real advantage?** | **Unproven.** Work-app connectors may be sticky if they beat Edge and Chrome AI; novelty tabs were not |

#### Vivaldi

| Dimension | Findings |
|---|---|
| Audience and promise | Power users and anti-AI, pro-privacy users. Self-funded and employee-owned, about 60 staff (April 2025), no outside investors ([Wikipedia: Vivaldi Technologies](https://en.wikipedia.org/wiki/Vivaldi_Technologies)) [Single source] |
| Key features and why | Vertical tabs, tab stacks, **tab tiling** (7.8, 2026-01-29), six layout presets and a "Unified" design (8.0, 2026-05-21), 7,000+ themes, built-in mail, calendar and feed reader, built-in Proton VPN, a rebuilt ad and tracker blocker (8.3, 2026-11-05) ([Gagadget](https://gagadget.com/en/711561-vivaldi-80-overhauls-its-interface-while-every-other-browser-chases-ai/); [Vivaldi blog](https://vivaldi.com/blog/)) |
| Privacy, AI | "Keep browsing human" pledge (2025-08-28): no chatbot, summarizer or form-filler "until more rigorous methods exist". It claims about 95% of users reject AI, with no method given [Vendor claim] |
| Extensions and sync | Chrome extensions work natively; full extensions on Android since 8.2. Sync uses its own servers in Iceland with mandatory encryption ([Vivaldi sync privacy](https://vivaldi.com/privacy/sync)) [Snippet only] |
| Strengths and weaknesses | Strength: a decade of customization depth, low cost. Weakness: **4M users claimed after 11 years**. The founder said 3-5M are needed to break even and lent the company about NOK 350M (attributed, secondary) ([OtonTechnology](https://otontechnology.com/vivaldi-anti-ai-browser-4-million-users/)) [Single source; user count conflicts with about 2.4M] |
| Pricing | Free. Revenue: search partners (Google is not one), bookmark partners, Proton VPN affiliate, donations ([Vivaldi business model](https://vivaldi.com/blog/vivaldi-business-model/)) |
| **Real advantage?** | **Yes for a niche:** deep customization. The "no AI" stance is a wedge that may weaken if AI becomes a baseline expectation |

#### DuckDuckGo browser

| Dimension | Findings |
|---|---|
| Audience and promise | Privacy-minded mainstream users who want simplicity. The company has about 335 staff and 3 billion searches a month ([DuckDuckGo About](https://duckduckgo.com/about)) [Vendor claim] |
| Key features and why | Tracker blocking, HTTPS upgrade, Duck Player, automatic cookie-pop-up handling, YouTube ad blocking on by default on Mac and Windows (Q3 2026), and a one-click **"Use DuckDuckGo Without AI"** mode. Duck.ai chat is optional ([DuckDuckGo updates](https://duckduckgo.com/updates)) |
| Tabs and extensions | No extension support; uses each operating system's web view rather than a bundled engine ([Wikipedia: DuckDuckGo](https://en.wikipedia.org/wiki/DuckDuckGo_Private_Browser)) [Single source]. Tab features: not verified |
| AI sentiment | A January 2026 poll of its own audience: 90% voted "No AI" (self-selected) |
| Pricing | Mostly private search ads (via Microsoft's network) plus a subscription (VPN, data removal, advanced Duck.ai models) since April 2024 ([DuckDuckGo help](https://duckduckgo.com/duckduckgo-help-pages/company/how-duckduckgo-makes-money/)) [Verified] |
| **Real advantage?** | **Yes, a small one:** "AI optional" and simplicity. The browser is mostly a funnel for search and the subscription; browser-specific user numbers are not published |

#### Zen

| Dimension | Findings |
|---|---|
| Audience and promise | Arc refugees and tinkerers. A free, open-source Firefox fork released 2024-07-11 ([Wikipedia: Zen](https://en.wikipedia.org/wiki/Zen_Browser)) |
| Key features and why | Vertical tabs, workspaces, **Split View**, **Glance** (link preview), compact mode, **Space Routing** (rules that send sites to workspaces), Live Folders, mods |
| Traction | About 500K users estimated by the team in June 2026 (no telemetry); a July post says 500K *weekly downloads* [Conflict]; 43,000+ GitHub stars ([PiunikaWeb, 2026-06-11](https://piunikaweb.com/2026/06/11/zen-indie-browser-500000-users/); [2026-07-13](https://piunikaweb.com/2026/07/13/zen-browser-massive-change-two-year-anniversary/)). HN launch thread: 828 points ([HN 41303974](https://news.ycombinator.com/item?id=41303974)) |
| Weaknesses and complaints | Its own sync was unfinished in a Nov 2025 GitHub discussion, while Wikipedia says Mozilla-account sync works [Conflict]; no DRM streaming yet; slow pace and "bus factor" worries ([GitHub discussion 11476](https://github.com/zen-browser/desktop/discussions/11476)); high memory use per HN |
| Pricing | Donations; no totals disclosed |
| **Real advantage?** | **Trust, not features:** open source is the guarantee against an Arc-style shutdown. Whether it stays maintained is the risk |

### 2.3 Comparison matrix

"n/v" means not verified in this research. "Yes" means the notes show it shipped.

| Browser | Engine | Native vertical tabs | Workspaces or profiles | Built-in tracker/ad blocking | Full uBlock Origin (MV2) | Built-in AI chat | Agentic AI | Own E2EE sync | Business model |
|---|---|---|---|---|---|---|---|---|---|
| Chrome | Blink | Yes (Apr 2026) | n/v | No (cookie choice is the user's) | No (removed 2026-08-31) | Yes (Gemini, US) | Paid preview (US) | Google account | Free; Google funnel; Enterprise $6 |
| Edge | Blink | Yes [Snippet only] | Yes (V2) | n/v | No (Canary disabled 2025) | Yes (Copilot) | M365 Premium, US | n/v | Free; Windows and M365 bundle |
| Firefox | Gecko | Yes (Mar 2025) | n/v | Yes (TCP, ETP) | Yes | Opt-in (Smart Window) | No | Yes (2018 design) | Search royalties; VPN |
| Safari | WebKit | No (layout choices) | Yes (tab groups, profiles) | Yes (fingerprint protection default) | n/a | AI tab features (iOS 27) | Narrow | n/v | Bundled; Google pays Apple |
| Brave | Blink | n/v | n/v | **Yes (Shields)** | 4 hosted, "as long as we're able" | Yes (Leo) | Flagged, isolated profile | Yes | Ads, search, VPN, Origin |
| Opera | Blink | n/v | n/v | Yes (GX, Neon) | "Unchanged" for now | Yes | Neon ($19.90) | n/v | Ads 64%, search 36% |
| Arc / Dia | Chromium | Optional | Yes | Yes (free Dia) | n/v | Yes (paid tiers) | Not shipped | Yes (rival's tracker) | $0 / $20 / $100 |
| Vivaldi | Blink | Yes | Yes (stacks, tiling) | Yes (rebuilt) | n/v | No, by pledge | No | Yes (Iceland) | Search partners; donations |
| DuckDuckGo | OS web views | n/v | n/v | Yes | No extensions | Optional (Duck.ai) | No | n/v | Ads plus subscription |
| Zen | Gecko | Yes | Yes | Via Firefox | Yes (Firefox add-ons) | n/v | No | Incomplete | Donations |

### 2.4 Which features are real advantages and which are fashion

Each row says why the feature exists, the user problem it solves, and my verdict from the evidence.

| Feature | Why it exists and what problem it solves | Verdict and evidence |
|---|---|---|
| Vertical tabs | Titles are unreadable in a crowded top strip; NN/g found people "page park" with many tabs as external memory ([NN/g, 2015](https://www.nngroup.com/articles/multi-tab-page-parking/)) | **Table stakes.** Now in Chrome, Edge, Firefox, Vivaldi, Zen, Dia |
| Workspaces, Spaces, profiles | Stop work, personal and client contexts mixing | **Durable but niche.** Arc: 5.52% multi-Space use. Dia users called missing separate logins "a deal breaker" ([Dia post comments](https://browsercompany.substack.com/p/the-strategy-behind-dias-design)) |
| Rules that route links to the right workspace (Arc, Zen, Dia) | Links open in the wrong context | **Durable, advanced users only** |
| Native ad and tracker blocking | Survives Manifest V3; speed and privacy | **Durable.** Brave's memory lead; Vivaldi rebuilt its blocker |
| Resource limiter (Opera GX) | Games and the browser fight for RAM | **Durable for a loyal segment** (37M monthly users) |
| AI chat with page and tabs | Get help without switching tabs | **Commoditized.** Free in Chrome and Edge; Atlas gone; Dia's paid tier drew pushback. In Dia's own beta, 40% of daily users used chat with tabs ([Arc letter](https://browsercompany.substack.com/p/letter-to-arc-members-2025)) [Vendor, beta] |
| Agentic AI that acts for you | Repetitive web chores | **Unproven.** Chrome says the agent can "misread instructions, click wrong buttons, buy things without permission" ([Chrome Help](https://support.google.com/chrome/answer/16821166?hl=en)); Atlas shut |
| "No AI" stance | AI fatigue, trust | **Durable while fatigue lasts; weak evidence.** In one vendor survey 13% would consider switching for fewer AI features and 11% for more ([PPC Land on the Opera survey](https://ppc.land/for-1-in-6-chrome-edge-and-safari-users-the-browser-was-never-a-choice/)) |
| Multi-account sign-in (Wavebox) | Agencies and assistants use many logins to one service | **Durable niche with paying users** (120,000+ professionals claimed [Vendor claim]) |
| Secure enterprise browser with agent controls (Island, Prisma) | Data loss, shadow AI | **Durable, biggest money, crowded.** Gartner: about 10% of organizations today, 25% by 2028 ([Palo Alto page quoting Gartner](https://www.paloaltonetworks.com/sase/gartner-market-guide-secure-enterprise-browsers)) [Vendor-relayed] |
| Compact or unified UI, presets | Calm, more room | **Durable preference, cheap to copy** |
| Independent engine (Ladybird) | Escape the Chromium duopoly | **Strategic, no user value yet** |

### 2.5 Other emerging products

| Product | What it is | Status as of 2026-11-29 | Lesson |
|---|---|---|---|
| **ChatGPT Atlas** (OpenAI) | AI browser, macOS only | Launched 2025-10-21; **shut 2026-08-09**; features moved to a desktop app, a cloud browser and, per one outlet, a Chrome extension [Conflict: TechCrunch says extension, TNW does not] ([TechCrunch](https://techcrunch.com/2026/07/09/openai-is-shutting-down-atlas-but-its-ai-browser-ambitions-are-still-growing/); [TNW](https://thenextweb.com/news/openai-chatgpt-atlas-browser-shutdown-superapp)) | The strongest consumer AI brand could not hold a browser for 10 months; "feature, not destination" is TechCrunch's reading. A May 2026 page that still called Atlas live is stale |
| **Perplexity Comet** | AI browser on Chromium | $200 a month only (2025-07-09), **free from 2025-10-02**; iOS 2026-03-18. The largest source of browser-agent traffic on HUMAN's customer sites Apr-Aug 2026 (a share of agent requests, not users) ([TechCrunch](https://techcrunch.com/2025/10/02/perplexitys-comet-ai-browser-now-free-max-users-get-new-background-assistant/); [HUMAN](https://humansecurity.com/learn/blog/state-of-agentic-traffic-april-26)) [Snippet only for HUMAN] | Weak paid pull; no verified user count. Researchers broke it repeatedly (Part 3) |
| **Opera Neon** | Paid agentic browser | $19.90 a month; public since 2025-12-11 | No usage figures; Gizmodo advised waiting |
| **Claude in Chrome** (Anthropic) | Extension, not a browser | Generally available; about 20-22% of HUMAN-observed agent traffic in June and August [Snippet only] | Labs chose the extension route |
| **Orion** (Kagi) | WebKit browser with extension support | Dropped Windows and Linux on 2026-10-02; 1M+ downloads and 2,480 paid supporters at 1.0 (Nov 2025) ([Kagi blog](https://blog.kagi.com/orion)) | About 0.25% paid conversion [Estimate]; even a funded sponsor prunes platforms |
| **Ladybird** | New engine and browser | Alpha 2026-11-23 (macOS, Linux); HN post 2,474 points; users report bot-detection blocks and passkey failures ([HN 50614249](https://news.ycombinator.com/item?id=50614249)) | Developer mindshare, not a 2027 competitor |
| **Wavebox** | Chromium browser for multi-account SaaS | Still shipping; claims 120,000+ professionals; pitches former Sidekick users ([wavebox.io](https://wavebox.io/)) [Vendor claim] | Closest to the recommended direction |
| **SigmaOS** | Mac WebKit workspace browser | Status unresolved: one site lists it discontinued, another current | Small and unclear |
| **Sidekick** | Workspace browser | Reported to have said it would stop at the end of 2024 [Snippet only] | Another workspace browser that did not last |
| **Island, Prisma Browser** | Enterprise secure browsers | Island: $400M at $6.4B (2026-09-24); Prisma pitched for agentic AI (2026-03-23) ([SiliconANGLE](https://siliconangle.com/2026/09/24/enterprise-browser-developer-island-raises-400m-at-6-4b-valuation/)) | The money is in enterprise, against free or cheap bundles |
| **Samsung Internet** | Mobile default; Windows stable 2026-03-26 | Mobile share 3.16% | Preinstallation is the moat |
| Fellou, Genspark | "Agentic browsers" | No pricing, user numbers or launch dates found | Not assessable |

### 2.6 What the competitors teach

The survivors share one of four things: **monetized distribution** (Opera, Safari, Edge), a **committed owner and community** (Vivaldi), **open-source trust** (Zen, Firefox), or a **buyer with a business reason** (Atlassian paid $610M; Island and Palo Alto sell to security teams). None survived on "a nicer interface" alone. Flock and Rockmelt (2005-2013) and Arc (2022-2026) all ended in shutdown or a team sale ([Computerworld on Rockmelt](https://www.computerworld.com/article/1513391/yahoo-buys-failed-browser-maker-rockmelt.html)). Trust is a competitive variable too. Users reacted angrily when Arc was sunset and when Orion's Windows and Linux ports were cancelled, and open-sourcing the code is how Kagi is trying to blunt that.

---

## Part 3. Market opportunity report: the best-evidenced gaps are trust, re-finding and multi-account work, not speed or "AI"

### 3.1 How big is the money, and who gets it?

No browser market-size report could be retrieved. The one researcher who tried found a placeholder page and a 404 ([Grand View Research](https://www.grandviewresearch.com/industry-analysis/web-browser-market-report)), so **no TAM number is quoted here**. The hard anchors are payments and company revenues. Google spent over **$26 billion** on default placements in 2021, about $18 billion of it to Apple ([TechCrunch, 2025-09-02](https://techcrunch.com/2025/09/02/google-avoids-breakup-but-has-to-give-up-exclusive-search-deals-in-antitrust-trial)), and the court cited about **$20 billion** to Apple in 2022 ([Mehta opinion](https://storage.courtlistener.com/recap/gov.uscourts.dcd.223205/gov.uscourts.dcd.223205.1436.0.pdf)) [Verified]. Mozilla earned $680.4M in 2024 and Opera $614.8M in 2025, and Brave is estimated at about $100M annualized [Third-party estimate]. Adding the disclosed independents gives roughly **$1.4B a year**, a small fraction of the default-search pool [Estimate, my arithmetic from the figures in Part 2 and Part 8]. The big money is held by the companies that own the default. A newcomer cannot reach it. The realistic prize is a smaller one: direct payment from a specific kind of user.

### 3.2 Pain points: what is real, widespread and unsolved

The researchers rated each pain point on severity, breadth, existing solutions and whether it is genuinely open. Their scorecard is reproduced here with extra evidence. Reddit was blocked, so Hacker News (a technical crowd) supplies user voices; do not read it as the mass market.

| Pain point | Evidence (dated) | Existing solutions | Genuinely open? |
|---|---|---|---|
| **Defaults, trust, nags, forced AI** (strongest evidence) | Mozilla-commissioned "Over the Edge 2.0" says Windows still makes it hard to default to or keep other browsers ([Mozilla, 2026-07-14](https://blog.mozilla.org/en/?p=86378)) [Vendor claim]. Firefox's February 2025 Terms of Use rewrite drew backlash ([TechCrunch, 2025-03-03](https://techcrunch.com/2025/03/03/mozilla-rewrites-firefoxs-terms-of-use-after-user-backlash/)). Chrome's alleged silent 4 GB AI file (May 2026). "Just the Browser" strips AI, sponsored content, shopping and telemetry from four big browsers using policy files ([justthebrowser.com](https://justthebrowser.com/); [HN, 2026-01-16](https://news.ycombinator.com/item?id=46645615)) | Forks, policy files, Firefox kill switch | **Yes.** The gap is a mainstream-friendly browser whose default is "no nags, no sponsored content, AI strictly opt-in". Mass-market sentiment is unmeasured |
| **Re-finding what you saw** (bookmarks, history, sessions) | Older research: 50-80% of web visits are revisits and about 40% of queries in one log study were re-finding ([Microsoft Research](https://www.microsoft.com/en-us/research/?p=161796)) [Snippet only, old]. HN 2026-07: users keep a "tab cemetery" because "bookmarks and history don't work for them" ([HN 48934898](https://news.ycombinator.com/item?id=48934898)) | Clippers (Raindrop, Notion), OneTab, notes apps; Chrome Gemini history search; Dia 7-day history; Edge Journeys | **Yes**, but incumbents are entering and history is sensitive data |
| **Tab and information overload** | CMU (CHI 2021, 103 participants): more than half felt they could not close any tabs, 30% said they hoard tabs, 28% struggled to find tabs, and only 19% blamed laziness ([ScienceAlert](https://www.sciencealert.com/tab-overload-is-a-common-problem-for-people-browsing-the-internet-survey-finds)). Aalto (CHI 2023, 400-person survey): over half called browsing clutter a serious problem ([EurekAlert](https://www.eurekalert.org/news-releases/522203)) [Snippet only]. Many HN replies are "you close them" | Tab groups, vertical tabs (Chrome shipped April 2026), extensions | **Partly.** Vertical tabs are now commodity. The open core is the fear that closed things are gone, plus task-level organization for non-experts. Evidence is 2019-2023 and small-sample |
| **Productivity and workflow** (work and personal mixing, many SaaS accounts) | Only product-level evidence: Arc Spaces became Dia Profiles; Dia users called missing separate logins "a deal breaker" ([Dia post comments](https://browsercompany.substack.com/p/the-strategy-behind-dias-design)); Wavebox claims 120,000+ professionals [Vendor claim]. No survey on profile use and no SaaS-sprawl research was retrieved | Profiles, Wavebox, Edge Workspaces, Dia Profiles | **Probably yes, thinly evidenced** |
| **AI in the browser** | Mixed. A vendor survey of 1,005 US adults: 68% used an AI tool instead of search in six months, 64% prefer more browser control, 42% worry about AI taking unintended actions, 32% want to be asked before AI turns on ([PPC Land on the Shift survey](https://ppc.land/smarter-not-in-charge-shift-survey-finds-64-want-a-browser-they-steer/)) [Vendor claim; no margin of error]. Another vendor survey: 13% would switch for fewer AI features, 11% for more ([PPC Land on the Opera survey](https://ppc.land/for-1-in-6-chrome-edge-and-safari-users-the-browser-was-never-a-choice/)). 37.1% of screen-reader users use AI to summarize pages ([WebAIM #11](https://webaim.org/projects/screenreadersurvey11/)). 84% of developers use or plan to use AI but 46% distrust its accuracy ([Stack Overflow](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/)) [Snippet only] | Free AI panels in Chrome and Edge; extensions from Anthropic and OpenAI | **Demand is for narrow, optional, controllable help.** Autopilot has no demand evidence and unsolved security (Section 3.3) |
| **Privacy and tracking** | Pew (US, May 2023): 56% always or often click "agree" without reading; 61% are skeptical anything they do will matter ([Pew](https://www.pewresearch.org/short-reads/2023/10/18/key-findings-about-americans-and-data-privacy/)). Chrome kept third-party cookies as a user choice and retired Privacy Sandbox on 2025-10-17 ([Google](https://privacysandbox.google.com/blog/update-on-plans-for-privacy-sandbox-technologies)). "Better privacy" is the top switch reason at 27% (vendor survey) | Safari, Firefox, Brave, DuckDuckGo, Mullvad, extensions | **Technology solved. The default for mainstream users is not, and it is hard to charge for.** Willingness-to-pay figures in the notes are from old or snippet sources |
| **Performance, memory, battery** | Google claims Memory Saver "uses up to 40% and 10GB less memory" (2022, best case) ([Google](https://blog.google/products/chrome/new-chrome-features-to-save-battery-and-make-browsing-smoother/)); a Polish test found a smaller effect ([Benchmark.pl](https://www.benchmark.pl/google-chrome-memory-saver-sprawdzam-jak-dziala-7268406578017345a)) [Snippet only]. Brave used least memory in all four tests, probably from ad blocking. Chromium browsers are statistically tied on speed ([Brave blog](https://brave.com/blog/brave-outperforms-other-browsers/)) [Vendor claim] | Memory Saver, Sleeping Tabs, Efficiency modes | **Mostly commodity.** Residual: tabs that sleep without losing state. Heavy web apps are outside the browser's control |
| **Search and discovery** | Pew (March 2025 data): people clicked a result in 8% of visits with an AI summary versus 15% without ([Pew, 2025-07-22](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/)). A 2024 study found affiliate-driven review spam in search results ([404 Media](https://www.404media.co/google-search-really-has-gotten-worse-researchers-find/)). Counter-view in HN: "GOOG +65% YTD. Opposite of dead." ([HN 46425198](https://news.ycombinator.com/item?id=46425198)) | Alternative engines, chatbots, query tricks | **Mostly upstream of the browser.** Behavior shows fewer clicks, not abandonment |
| **Cross-device experience** | Thin and old: support threads about tabs not syncing, many from 2014-2019. Arc Search loses sign-in and tab sync on 2026-11-23, and Orion left Windows and Linux, stranding users | Chrome, Firefox, iCloud | **Probably, for cross-ecosystem users** (iPhone plus Windows). Low confidence. Sync that fails breaks trust |
| **Personalization** | Intense in a minority (Vivaldi 4M claimed, Zen about 500K, "Just the Browser"). Arc's own admission of a "novelty tax" | Extensions, forks | **Niche.** The opportunity is configurable simplicity, not a new paradigm |
| **Accessibility** | 95.9% of top home pages have detectable WCAG failures ([WebAIM Million 2026](https://webaim.org/projects/million/)); 83.9% of screen-reader users say better websites would help more than better assistive tech ([WebAIM #11](https://webaim.org/projects/screenreadersurvey11/)) | Assistive technology | **Mostly a website problem.** For a browser it is a trust and procurement requirement, not a differentiator |
| **Switching barriers** | Vendor survey (925 US adults, Oct 2026): 16% of mainstream users did not know they could change browsers; 62% had heard of no browser beyond Chrome, Edge, Safari and Firefox; 64% have switched at least once ([PPC Land](https://ppc.land/for-1-in-6-chrome-edge-and-safari-users-the-browser-was-never-a-choice/)) [Vendor claim, stated intent]. Mozilla says DMA choice screens produce Firefox selections "every 10 seconds" with five times higher retention ([Mozilla, 2026-05-11](https://blog.mozilla.org/netpolicy/2026/05/11/six-million-selections-later-how-the-dma-is-giving-people-browser-choice/)) [Vendor claim] | Import tools, choice screens | **Awareness and defaults matter more than features.** A new browser must be "much better, not merely different" [inference] |

### 3.3 Which "AI browser" claims are real? A quick test

The strongest hard evidence comes from failures and security research. Brave found that hidden text on a web page could hijack Comet's assistant ([Brave, 2025-08-20](https://brave.com/blog/comet-prompt-injection/)), and later that near-invisible text in screenshots did the same ([Brave, 2025-10-21](https://brave.com/blog/unseeable-prompt-injections/)). LayerX reported that a booby-trapped page got six agents (Atlas, Comet, Claude's Chrome extension, Fellou, Genspark, Sigma) to hand over a victim's SSH details, with vendor responses disputed ([TNW, 2026-07](https://thenextweb.com/news/bioshocking-ai-browser-credential-leak-layerx)) [Researcher claim]. OpenAI said prompt injection "is unlikely to ever be fully solved" ([TechCrunch, 2025-12-22](https://techcrunch.com/2025/12/22/openai-says-ai-browsers-may-always-be-vulnerable-to-prompt-injection-attacks/)), and the UK's NCSC said it "may never be totally mitigated" ([NCSC, 2025-12-08](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection)) [Verified]. Gartner advised blocking AI browsers for now ([The Register, 2025-12-08](https://www.theregister.com/2025/12/08/gartner_recommends_ai_browser_ban)) [Single source; the report is paywalled]. Real agent traffic skews to research and product search, not high-stakes tasks ([HUMAN, Aug 2026](https://www.humansecurity.com/learn/blog/state-of-agentic-traffic-august-2026-agentic-traffic-grows-27-reaches-new-high-as-codex-debuts-strongly/)) [Snippet only]. **Conclusion:** low-risk, user-started features (ask about this page, tab grouping, watch a page for changes, resume past work) have real demand signals. Autonomous agents do not yet.

### 3.4 Underserved segments

| Segment | Evidence of unmet need | Evidence of paying | Size evidence | Verdict |
|---|---|---|---|---|
| **Enterprise and security-conscious firms** | Gartner: 10% of organizations use secure enterprise browsers today, 25% forecast by 2028 ([Palo Alto page quoting Gartner](https://www.paloaltonetworks.com/sase/gartner-market-guide-secure-enterprise-browsers)) [Vendor-relayed] | **Strongest.** Island: $400M at $6.4B (2026-09-24); Talon bought for a reported $625M | Island about 1,000 staff; ARR about $200M is an unconfirmed estimate | Real, but sales-led, capital-heavy and facing $0-$6 bundles |
| **Multi-account professionals** (agencies, assistants, consultants) | Wavebox, Dia Profiles, "deal breaker" comment | Wavebox exists and ships; anti-detect tools cite $5-24 entry tiers (affiliate-blog numbers; some uses break platform rules) | Wavebox 120,000+ claimed [Vendor claim] | **Best fit for a small team.** Evidence thin |
| **Researchers and knowledge workers** | Need to "capture, organize, retrieve"; served by Zotero, Readwise, Obsidian Clipper, Workona | Readwise $9.99 a month; Zotero grant and donation funded | No size data | Real, served by extensions; test there first |
| **Developers** | Multi-viewport testing, accessibility checks | Polypane from EUR 9 a month, bootstrapped since 2019; HN commenters dislike subscriptions ([HN archive](https://brianlovin.com/hn/29340080)) | Responsively 25.6K GitHub stars | Durable indie niche, not venture scale. Chrome DevTools now has Gemini help |
| **Privacy-conscious users** | Brave 130M, DuckDuckGo, Mullvad, LibreWolf | Weak: about 100,000 Brave VPN subscribers; Orion about 0.25% paid conversion [Estimate] | Large but saturated | Crowded; hard to charge |
| **Gamers** | Opera GX's 37M | Monetized via ads and search, not direct | Real | Opera owns it |
| **Power users and customizers** | Vivaldi, Zen, Floorp | Low (donations, founder loans) | Vivaldi 4M after 11 years | Influence channel, not a business |
| **Students** | No browser-shaped gap found; Chromebooks dominated US schools (2018 data) | Low (Readwise gives 50% student discount) | No 2025-26 data | Skip |
| **Older adults** | 89% of US adults 65+ use the internet ([Pew](https://www.pewresearch.org/internet/fact-sheet/internet-broadband/)) | No evidence | Large | Unproven; skip |
| **Accessibility needs** | See above | Procurement-driven | Minority | A requirement, not a segment |
| **Regional** | Local portals win (Yandex 27.66% in Russia, Whale 8.34% in Korea) | n/a | India Chrome 89.55% | No underserved region found |

### 3.5 Genuine gaps versus fashionable features

| Verdict | Items |
|---|---|
| **Genuine** (documented, repeated, not fixed) | Trust and defaults (no nags, no sponsored content, AI opt-in). Re-finding and organizing what you have seen. Account and context separation for professionals. Governance of people and AI agents in the browser (enterprise) |
| **Partly genuine** | Task-level tab organization for non-experts. Cross-ecosystem sync. Agent-safe browsing (an unsolved security problem is also an opening) |
| **Fashionable or commoditized** | Vertical tabs, split view, AI sidebars, "browser memory", autonomous shopping agents, novel tab paradigms, AI-generated apps in the browser, "Google is dead" |
| **Largely solved** | Tracker-blocking technology, basic tab discarding, import of bookmarks and passwords |

### 3.6 Conflicts to keep in mind

Chrome's loss of full uBlock Origin looks bad to enthusiasts, but a peer-reviewed study found no significant loss of blocking effectiveness for four MV3 blockers ([arXiv 2503.01000](https://arxiv.org/abs/2503.01000)). Perception, not measurement, drives trust. Hacker News is hostile to AI, yet one survey shows near parity (13% versus 11%). Vendor numbers for Memory Saver conflict with an independent test. Several surveys here are commissioned by browser sellers (Opera, Shift) and measure stated intent, not behavior. **The notes contain no retention or conversion data from any browser.** That is the biggest evidence hole, and Part 12 lists how to close it.

---

## Part 4. Product strategy: seven directions, one recommendation, and a hard look at weak ideas

### 4.1 First, challenge the premise: do you need to build a browser?

A **general consumer browser** is a bad bet. Reasons, each from the notes:

1. **Inertia.** Chrome 68.79%, Safari 16.59%; 54% of US adults have not seriously considered switching (vendor survey).
2. **Bundling decides.** Edge's desktop share comes from Windows; Safari's from iPhone; Samsung Internet's from Galaxy phones.
3. **The track record is poor.** Flock and Rockmelt closed. Arc ends 2026-12-22. Atlas closed after 9.6 months [Estimate: 2025-10-21 to 2026-08-09]. Comet moved from $200 a month to free in under three months. Sidekick reportedly stopped. SigmaOS is unclear.
4. **The money per user is small.** Scaled browsers earn about $1-3.5 per active user per year (Opera about $2.60, Mozilla about $2.5-3.4, Brave about $1 [Estimate; low confidence]). At about $2.5 per user a year, a $4M annual budget needs about 1.6 million active users [Estimate from the research notes' own illustration].
5. **Security cost keeps rising.** Arc's own stated reason for closing was that "keeping a browser secure takes constant, dedicated work" ([TechCrunch, 2026-10-22](https://techcrunch.com/2026/10/22/arc-browser-sunsets-december-22-as-the-browser-company-doubles-down-on-dia/)).

**Cheaper ways to test the idea first.** The notes list four lower-risk routes. (1) **Extension-first**: Honey, Zotero's Connector, Obsidian Web Clipper and Workona all started inside other browsers, and OpenAI and Anthropic chose extensions after Atlas. Risks: store-policy changes and Manifest V3 limits. (2) **Chromium wrappers for one job**: Polypane (bootstrapped since 2019), Wavebox, Opera GX. (3) **Enterprise browser** (Island, Prisma). (4) **Infrastructure for AI agents** (Browserbase, Browser Use; self-reported numbers). Whether account separation can be built well as an extension was not tested in this research; engineers must check [Assumption].

### 4.2 The seven directions, evaluated

| Direction | Audience and main problem | Core features | Possible competitive advantage | Market demand evidence | Challenges | Monetization |
|---|---|---|---|---|---|---|
| **Productivity-focused** | Knowledge workers with many tabs and accounts. Problem: context mixing and losing things | Account-separated workspaces, session memory, search over everything seen, tab organization | Calm, no-nag, vendor-neutral. Incumbents cannot easily remove their own nags | Tab-overload studies; re-finding research; Dia and Edge moving here; Wavebox; Dia Profiles complaint | Edge, Chrome and Dia are adding workspaces and AI history; Arc's low multi-Space use (5.52%) | Subscription per seat; team tier later |
| **AI-first** | Early adopters who want an assistant or agent. Problem: web chores | Chat with tabs, agents, memory | None durable: Chrome and Edge give it free | Dia chat use 40% of beta daily users [Vendor, beta]; Atlas shut; Comet free; Dia pushback | Prompt injection unsolved; per-user inference cost; reliability | Subscription $19.90-$100, or bundle |
| **Privacy-first** | Privacy-aware people. Problem: tracking, data use | Native blocking, fingerprint protection, E2EE sync | Trust, if consistent | 27% name privacy as a switch reason (vendor survey); Brave 130M MAU | Saturated (Brave, DuckDuckGo, Firefox, Mullvad, LibreWolf); low willingness to pay | Ads or search (conflicts with positioning); small subscriptions |
| **Research-focused** | Academics, analysts, consultants. Problem: capture, organize, retrieve | Highlights, clipping, citations, search over reading | Integration with Zotero-type tools | Readwise $9.99 a month; Zotero; Obsidian Clipper | Extensions already serve it; incumbents add AI history; small market | Subscription about $8-10 a month; discounts |
| **Developer-focused** | Web developers and testers. Problem: multi-viewport, accessibility, sessions | Side-by-side devices, audits, agent hooks | Deep tooling | Polypane 110th release; Responsively 25.6K stars | Chrome DevTools adds Gemini; subscription pushback; small, price-sensitive | About EUR 9 a month; open core or sponsors |
| **Minimalist** | People tired of clutter and nags. Problem: noise | Few features, no sponsored content, no AI by default | Credible subtraction | "Just the Browser"; DuckDuckGo's "without AI"; Min | Not a business model by itself; easy to copy | None obvious; paired with another model |
| **All-in-one workspace** | Everyone who works online. Problem: app switching | Browser plus notes, chat, mail, calendar, tasks | Single place | Opera's sidebars, Arc, Dia connectors | "Bloat" is a documented complaint (Brave); Arc's novelty tax; huge scope | Subscription or bundle |

### 4.3 Scoring the directions

Ratings are my judgment from the evidence above [Assumption]. "Copy risk" means how easily Chrome, Edge or Dia can match it.

| Direction | Evidence of need | Evidence of paying | Copy risk by incumbents | Fit for a small team | Overall |
|---|---|---|---|---|---|
| Productivity (narrowed) | Medium | Medium | Medium-high | Medium | **Best of the seven, with caveats** |
| AI-first | Low-medium | Low (so far) | **Very high** | Low (security, cost) | Weak as a primary direction |
| Privacy-first | Medium | Low | Medium | Medium | A rule set, not a business |
| Research-focused | Medium | Medium | Medium | Medium | Fold into productivity as the "memory" feature |
| Developer-focused | Medium | Medium-low | Medium | High | Good side channel, small ceiling |
| Minimalist | Medium | Low | High | High | A design principle |
| All-in-one workspace | Low | Low | High | Very low | Avoid |

### 4.4 Recommendation: a productivity-focused "calm work browser" for multi-account professionals

**The product in one sentence.** A Chromium-based desktop browser for people who work across many client or work accounts and dozens of tabs. It separates each context completely, lets them find anything they have seen, blocks trackers by default, shows no sponsored content, and keeps AI off until asked.

**Why this one (reasoning, not assumption).**

1. **It targets the best-evidenced pain.** Trust/defaults and re-finding scored highest in the pain-point review, and tab overload is documented.
2. **Competitors are moving to the same place, which validates demand but also warns of copying.** Atlassian bought The Browser Company to build "the knowledge worker's browser", Edge shipped in-window workspace switching on 2026-11-19, and Chrome shipped vertical tabs on 2026-04-07.
3. **The one unmet item has structural support.** Incumbents earn money from search, ads, bundling and AI funnels, so they cannot easily promise "no nags and no sponsored content". A small paid product can.
4. **Revenue can come from the user.** The price anchors for this segment cluster at about $5-$20 a month (Polypane from EUR 9, Readwise $9.99, Orion+ $5, SigmaOS $10-$30, Dia $20), so a subscription is credible without ads or search deals.
5. **It avoids the most expensive dependencies.** A work browser does not need Widevine video DRM at launch, does not need iOS, and does not need an autonomous agent.
6. **It borrows from survivors.** Wavebox (multi-account), Opera GX (a limiter for a specific need) and Vivaldi (low-cost, loyal niche) all won by serving one job.

**What we deliberately do not combine.** No autonomous agents, no built-in VPN, crypto, news feed, games or messaging, no own engine, no ad network. Privacy and minimalism are *rules* the product follows, not product directions it pursues. Research and developer features come later, as add-ons to the same workspace model.

**Where this recommendation is weakest.** (a) The demand evidence is thin: no retention data, and Wavebox's 120,000 users is a vendor claim. (b) Edge, Chrome and Dia can copy workspaces; Arc's own data showed only 5.52% used multiple Spaces. (c) Several competitors in this exact space (Sidekick, SigmaOS, Arc) did not last. (d) A cleaner trust story is only valuable if users notice it. These are the reasons for the stage gate below.

**Stage gate (go and no-go criteria).** Before hiring a browser-engineering team, run about three months of testing [Estimate]: interview and observe 30-50 people in the target group, run a clickable prototype or an extension, and test price points. **Proceed** only if, for example, a clear majority of the target group name multi-account separation or lost-tab anxiety as a weekly problem, enough say they would pay at least $8-$10 a month, and at least some pay in a pre-order or paid pilot [Assumption: thresholds to be set by the founder]. **Stop or pivot** if people say the problem is already solved by Chrome profiles or Edge Workspaces, or if no one pays.

### 4.5 Weak ideas, and why we reject them

| Idea | Why it is weak, with evidence |
|---|---|
| "A general browser for everyone" | Inertia, bundling and 54% not considering a switch; revenue per user too small |
| "A faster browser" | Chromium browsers are statistically tied on speed; Brave's lead is ad blocking; memory tools are in every major browser |
| "An AI browser that does things for you" | Atlas shut; security unsolved; OpenAI and Google say injection may never be solved; per-user cost can exceed the price |
| "A privacy browser" as the whole pitch | Saturated; low willingness to pay |
| "A new tab paradigm" (Arc 2.0) | Arc's own "novelty tax" and 5.52% usage |
| "Our own engine" | Ladybird: about seven years to a no-security-promise alpha with donor funding |
| "Free and ad-funded" | Needs millions of users; one-year search deals; trust costs (Brave 2020, Honey) |
| "iPhone first" | WebKit only; no non-WebKit engine shipped in the EU after two-plus years |
| "Free AI for all" | At the notes' illustration, a mid-tier model for 50 calls a day costs about $16 per user per month [Estimate], more than a $10 plan earns |

---

## Part 5. Feature prioritization: most MVP features come free with Chromium, so spend effort on the one differentiator

**How to read the tables.** "Essential" means users will leave or the product is unsafe without it. "Optional" means useful but not required. Priority and MVP ratings are my judgment [Assumption]. A key point for a non-technical founder: if you build on Chromium, many Tier 1 items (address bar, tabs, bookmarks, history, downloads, private mode, settings, password storage, the extension system) already exist in the engine package. Your work is to configure them well, add the missing services (sync, updates, safe-browsing), and build the differentiator. Whether each specific item ships in open-source Chromium (as opposed to Google's Chrome) was not verified line by line in this research. Engineers must confirm.

### 5.1 Tier 1: Essential, MVP

| Feature | What it does | Why it matters and the problem solved | Essential or optional | Priority | MVP |
|---|---|---|---|---|---|
| Address bar / omnibox | One box for web addresses and search. Shows the real domain | Most-used way to navigate (Mozilla's 2011 data, old). Spoofing risk. Rule: show which mode (address, search, AI) before the user commits and never silently send normal queries to AI; Google's own test of that was called "jarring" ([Chrome Unboxed, 2026-06-05](https://chromeunboxed.com/a-new-google-test-is-sending-chrome-users-straight-to-ai-mode-in-search/)) | Essential | High | Y |
| Search integration | Default search engine, suggestions, a neutral first-run choice | Every browser needs it. Choice screens moved Firefox adoption (vendor data). Chromium defaults to Google's suggestion service; using another provider is a business decision with no cost data in the notes | Essential | High | Y |
| Tab management (core) | Open, close, pin, reorder, search tabs; sleeping tabs with exclusions (audio, forms, calls); horizontal layout default | Tabs are the product for heavy users. Chrome's Memory Saver excludes tabs with audio, calls, partly filled forms and pinned tabs, and shows a visible ring icon ([Chrome Help](https://support.google.com/chrome/answer/12929150?hl=en)) | Essential | High | Y |
| **Workspaces with account separation** (our differentiator) | Each workspace keeps its own logins, cookies and extensions; switch in-window | Lets one person be signed in to Client A's and Client B's accounts of the same service without logging out. Dia users called the lack of separate login spaces "a deal breaker" | Essential for this direction | High | Y |
| History plus "find anything I saw" | History with local full-text search over titles, addresses and page text | Re-finding is documented as unsolved; Min already stores full-text search locally ([minbrowser.org](https://minbrowser.org/)). Keep data local, with an off switch and an expiry option, because history is sensitive and Edge's Journeys data deletes after 14 days ([Microsoft support](https://support.microsoft.com/en-US/Microsoft-Copilot/copilot-journeys)) [Snippet only] | Essential for this direction | High | Y (basic) |
| Bookmarks | Save pages, folders, import | Used less than expected (research shows bookmarks are under-used) but expected by every switcher | Essential | Medium | Y |
| Downloads | Manager with progress, safe-file warnings | Basic safety and trust | Essential | Medium | Y |
| Private browsing | Window that leaves no local history; no AI or agent features inside it | Chrome's auto browse and Atlas avoid incognito; clear mental model | Essential | Medium-High | Y |
| Basic privacy controls | Tracker and third-party-cookie blocking on by default, clear-data tool, and a **Global Privacy Control signal** | California's AB 566 requires every browser to include an opt-out preference signal by **2027-01-01** ([CPPA](https://cppa.ca.gov/announcements/2025/20251008_2.html)). This is a legal deadline for any browser shipping to Californians in 2027 | Essential | High | Y |
| Password management and autofill | Save and fill passwords, store encrypted with the operating system keystore, support passkeys and third-party managers; **do not build your own vault** | A vault makes you a custodian of the most sensitive data. Infostealer malware bypassed Chrome's 2024 App-Bound Encryption within weeks ([Elastic, 2024-10-28](https://www.elastic.co/security-labs/katz-and-mouse-game)) [Verified, older]. Partnering is lower risk [judgment] | Essential | High | Y |
| Extensions strategy | Chrome Web Store-compatible (Manifest V3) extensions, plus your own native blocker | Extensions keep password tools, SaaS helpers and ad blockers working. Google's store access for forks is practice, not a guaranteed right; plan a fallback | Essential | High | Y |
| Settings | Searchable, plain-language, with an **AI master switch** and 3 layout presets | Firefox's backlash shows "optional" must be findable and global. Sponsored-content toggles buried in Settings eroded trust ([OMG Ubuntu](https://www.omgubuntu.co.uk/2025/05/mozilla-kills-pocket-so-it-can-focus-on-firefox/amp)) | Essential | High | Y |
| Basic security protections | Sandbox and site isolation (inherited), bad-site warnings, download warnings, certificate checks | Non-negotiable. Safe Browsing's free API is for non-commercial use only, so a commercial product needs Google's Web Risk, a proxy design, or another feed ([Google](https://developers.google.com/safe-browsing/)) | Essential | High | Y |
| Website compatibility | Chrome-compatible user-agent, test suite of top sites, Google Workspace, Microsoft 365, banking; a remote per-site fix list | Sites gate on browser version. Vivaldi had to send a Chrome user-agent in 2019 | Essential | High | Y |
| Auto-updates | Silent, signed updates; ship Chromium security fixes within about 1-3 days | Brave ships within about 24 hours; Chrome now releases every two weeks ([Brave schedule](https://github.com/brave/brave-browser/wiki/Brave-Release-Schedule)). This is a permanent obligation | Essential | High | Y |
| Import from Chrome, Edge, Firefox, Safari | Bring passwords, bookmarks, history, open tabs, extensions | Switching is blocked by migration friction. Dia added unpinned tabs to Arc import in Nov 2026 because users judge completeness at tab level | Essential | High | Y |
| Session restore | Reopen exactly where you left off, after quit or crash | Fear of losing tabs drives tab hoarding | Essential | High | Y |
| Accessibility basics | Full keyboard use, screen-reader labels, zoom, high contrast, reduced motion | Screen-reader users: 52.3% Chrome, 23.6% Edge, 15.9% Firefox ([WebAIM #11](https://webaim.org/projects/screenreadersurvey11/)). Custom-drawn UI (sidebar, command bar) is the usual failure point [judgment] | Essential | High | Y |
| Crash reports and opt-in usage data | Find bugs without spying | Telemetry defaults are the main privacy-law exposure (Part 10). Prefer opt-in | Essential | Medium | Y |

### 5.2 Tier 2: Advanced (Version 2 and later)

| Feature | What it does | Why it matters and the problem solved | Essential or optional | Priority | MVP |
|---|---|---|---|---|---|
| **End-to-end encrypted sync** | Bookmarks, workspace definitions, open tabs and settings across devices; user-held key | Professionals use two or more machines. Without sync, users churn. Google blocks Chrome Sync for forks, so you run servers. First item after the private beta | Essential for v1.0 | High | N |
| AI assistant (optional) | Ask about this page or selected tabs; summaries; **off by default**, user-started, in a docked side panel that is closed unless opened | Real usage signals for narrow help. Use a small model by default; a mid-tier model can cost about $16 a user a month at 50 calls a day [Estimate] | Optional | Medium | N |
| Smart tab organization | Group and name tabs by task, with rules first and AI second | Safari (iOS 27) and Dia ship AI grouping. Rules ("links from this app go to this workspace") are cheaper and predictable | Optional | Medium | N |
| Link-routing rules | Send links from chosen apps or sites to a chosen workspace | Arc's routing and Zen's Space Routing; Dia added routing in Nov 2026. Advanced-user feature | Optional | Medium | N |
| Session management | Named sessions, snapshots, auto-archive of idle tabs with adjustable thresholds | Dia made archive thresholds adjustable in Nov 2026, suggesting fixed thresholds annoyed users [inference] | Optional | Medium | N (basic restore is in MVP) |
| Advanced ad and tracker blocking | Filter lists, per-site control, element hiding | Native blocking survives Manifest V3. Brave's memory lead comes from it | Optional | Medium | N (basic is in MVP) |
| Advanced privacy | Fingerprint protection, partitioned storage, privacy-safe proxying | Safari turned fingerprinting protection on by default in iOS 26 | Optional | Medium | N |
| Vertical tabs | Tabs in a left column with full titles | Table stakes now. If the upstream Chromium code already has it (not verified), the cost is low; otherwise Version 2 | Optional but expected | Medium | Y if inherited, else N |
| Split screen | Two pages side by side | Edge, Arc, Zen, Vivaldi tiling. Useful for compare-and-copy | Optional | Low-Medium | N |
| Reading mode | Clean text view | Chrome shipped one in April 2026. Accessibility value | Optional | Low | N |
| Productivity integrations | Connect Slack, Google Workspace, Notion, Atlassian; show context in the browser | Dia's direction. Only worthwhile if it beats free Edge and Chrome AI | Optional | Medium | N |
| Intelligent search | Ask questions across your history and saved pages | Chrome and Dia already do history search. Privacy cost is high | Optional | Medium | N |
| Team features | Shared workspace templates, policies, SSO, admin console | Path from individual to team revenue (Dia for Work). Competes with Chrome Enterprise Premium ($6) and free Edge for Business | Optional | Medium | N |
| Android app | Mobile companion with sync | Android is the cheapest mobile platform for Chromium. Extension support is the differentiator because Chrome for Android lacks it ([Android Central, 2025-04-03](https://www.androidcentral.com/apps-software/chrome-for-android-is-getting-extensions-but-not-like-youd-expect)) [Verified, older] | Optional | Medium | N |
| Watch a page for changes | Alert when a price or status changes | Safari's "Notify Me" (iOS 27) | Optional | Low | N |

### 5.3 Tier 3: Future (only after evidence)

| Feature | Why wait | Priority | MVP |
|---|---|---|---|
| **Guarded agentic AI** | Unsolved prompt injection, unreliable, legally unsettled (Amazon v. Perplexity). If ever built, follow the emerging "agent contract": user starts it, plan shown first, visible "acting" state, one-click pause and stop, confirmation for money and messages, separate or logged-out context, an action log. These patterns come from Chrome, Brave and Atlas | Low now | N |
| iOS app | Must use WebKit; extensions limited; EU and Japan engine routes need separate apps and strict conditions | Low | N |
| Linux build | Small share; Orion dropped it; extra packaging and QA | Low | N |
| Enterprise console, data-loss rules, audit logs | Sales-led; only after paying teams exist | Medium | N |
| Own extension store or curated catalog | Insurance against Web Store access risk | Low-Medium | N |
| Video DRM (Widevine) | Needs Google's license; unlikely to be refused for a work product but small teams have waited or been refused; not needed to launch a work browser | Low (apply early) | N |
| Built-in VPN via partner | Firefox, Opera, Vivaldi do it; Brave's 2022 VPN bundling backlash is a warning | Low | N |
| Auto-fixing inaccessible sites | Screen-reader users prefer fixes at the source ([WebAIM #11](https://webaim.org/projects/screenreadersurvey11/)); do not assume demand | Low | N |
| Own engine | See Part 1 | Do not pursue | N |

### 5.4 Non-feature requirements

| Requirement | What it means for this product | Suggested target [Assumption] | Why |
|---|---|---|---|
| Speed | Match Chrome on common sites and startup; no extra work on page load | No measurable regression versus Chrome on Speedometer-type tests | Chromium browsers are statistically tied; users will not pay for "fast" |
| Reliability and stability | Sessions survive crashes; updates never lose tabs | A crash-free-sessions goal set before beta | Fear of losing tabs is the core pain |
| Compatibility | Top sites plus Google Workspace, Microsoft 365, banking, video meetings work | A pass list reviewed every release | Sites can show "obsolete browser" notices if you lag |
| Accessibility | Every custom surface (sidebar, command bar, AI panel, agent confirmations) is keyboard and screen-reader operable. Offer solid, high-contrast and reduced-motion options | WCAG 2.2 AA-equivalent for the browser UI | W3C's browser guidelines (UAAG 2.0) are a Note, never adopted as a standard ([W3C](https://www.w3.org/TR/UAAG20/)); no 2025-26 audit of browser interfaces was found |
| Security | Patch within days; sandbox intact; signed updates; a disclosure policy | 1-3 days from Chrome release to your release; third-party penetration test before beta | EU Cyber Resilience Act reporting is already in force (Part 10) |
| Privacy | Least data collected; no sponsored content; encrypted sync | Opt-in telemetry where law requires or in doubt | Firefox's wording backlash; noyb complaints |

### 5.5 Roadmap view: MVP, Version 2, Future

| Stage | Timing [Estimate] | Contents | Exit test |
|---|---|---|---|
| **Phase 0: validate** | Months 0-3 | Interviews, clickable prototype or extension, price tests, legal and security scoping, decisions in Part 7 | Stage-gate in Section 4.4 passes |
| **MVP (private paid beta)** | About months 3-12; a first public Chromium-based beta in 9-15 months is plausible for a small team [Estimate, not sourced] | All Tier 1 items; Windows and macOS only; single-device; GPC; import; tracker blocking | Weekly active use and retention targets in Part 10; no unpatched critical bug beyond SLA |
| **Version 2 (public v1.0)** | About months 12-24 | Encrypted sync, link-routing rules, vertical tabs if not inherited, optional AI assistant (off by default), advanced blocking, Android companion | Paying users and retention hold; sync trust incidents zero |
| **Version 3 and future** | 24 months and later | Team and admin tier, integrations, guarded agent features, other platforms | Team revenue exists; evidence on agent safety |

---

## Part 6. UX/UI blueprint: familiar first, one clear novelty, and no removal of options without notice

**Evidence quality.** Rigorous browser-interface research is sparse and old (a Nielsen Norman Group study from 2015, Mozilla telemetry from 2011, Mozilla onboarding notes from about 2016-17). The 2025-26 evidence is press coverage, vendor posts and forum reactions. The blueprint below is therefore a set of hypotheses built from repeated reaction patterns. It must be tested with users before it is trusted [Assumption]. Notes did not cover downloads UI, bookmark manager redesigns, password-manager UI or private-window design in depth, so those rows are my design judgment.

### 6.1 Six design rules drawn from what went wrong elsewhere

1. **Spend a "novelty budget" of one or two ideas.** Dia reset to conventional tabs after Arc's "novelty tax" ([Dia design post, 2025-06-17](https://browsercompany.substack.com/p/the-strategy-behind-dias-design)).
2. **Never remove a layout silently.** Apple removed Safari's Compact tab layout on Mac and iPad in 26.0 and restored it in 26.4 ([9to5Mac, 2026-03-26](https://9to5mac.com/2026/03/26/macos-tahoe-26-4-and-ipados-26-4-add-compact-tab-bar-in-safari/)). Apple had also learned this on iOS 15 ([MacRumors, 2025-06-10](https://www.macrumors.com/2025/06/10/apple-ios-26-safari-design/)).
3. **Ship presets, not one forced model.** Vivaldi 8 offers six layouts ([Gagadget](https://gagadget.com/en/711561-vivaldi-80-overhauls-its-interface-while-every-other-browser-chases-ai/)); Safari offers three.
4. **AI must be optional and findable-off.** Firefox's backlash led to a global kill switch ([The Register, 2026-02-03](https://www.theregister.com/2026/02/03/firefox_ai_kill_switch/)).
5. **No sponsored content by default.** Firefox's sponsored tiles drew a reaction ("It didn't go over well") and their off toggles ended up "buried in Settings" ([OMG Ubuntu](https://www.omgubuntu.co.uk/2025/05/mozilla-kills-pocket-so-it-can-focus-on-firefox/amp)).
6. **Migration completeness decides switching.** Dia's team says users may "abandon a browser immediately if passwords or bookmarks are missing" ([Dia design post](https://browsercompany.substack.com/p/the-strategy-behind-dias-design)) [Team statement, no data].

### 6.2 Good and bad decisions in existing browsers

| Decision | Browser | Verdict | What to take from it |
|---|---|---|---|
| Journeys is opt-in with permission; old Journeys data deletes after 14 days | Edge | Good | History used as AI context should be opt-in, scoped and expiring |
| URL bar shows the page title but keeps the domain visible, full address on hover | Dia | Good compromise | A router must stay security-aware |
| Memory Saver skips tabs with audio, calls, forms; shows a ring icon | Chrome | Good | Sleep rules need exclusions and a visible state |
| Agent can be paused, taken over, stopped; confirmation before purchases and sign-ins | Chrome auto browse | Good | Use this agent pattern if agents ever ship |
| Agent runs in a separate profile with its own cookies; Brave avoids per-site prompts to "avoid training users to ignore warnings" | Brave | Good | Treat a workspace as a capability boundary |
| Compact tab layout removed silently, restored later | Safari | Bad | Do not remove options |
| Gemini button shrinks the page | Chrome | Bad | AI panels must not take width unasked |
| Auto-collapsing vertical tabs "proved cumbersome" and was removed | Firefox | Bad | Test hover and collapse behavior early |
| Sponsored wallpapers and shortcuts for VPN, crypto, Talk on a fresh install | Brave | Bad for trust | Origin ($59.99) is an admission |
| Windows pop-ups and defaults steering to Edge outside the EU | Edge | Bad (per competitors' research) | Never nag; ask once |
| Wording of Terms of Use ("nonexclusive, royalty-free, worldwide license") | Firefox | Bad | Plain, narrow legal text |
| Possible silent 4 GB model download | Chrome | Bad (disputed) | Disclose and ask before large downloads |
| Radical sidebar and Spaces | Arc | Loved by few, adopted by few | Keep the idea (separation), drop the novelty |

### 6.3 Surface-by-surface blueprint

| Surface | Recommended design | Evidence and reasoning |
|---|---|---|
| **Homepage / new tab** | One input box. Below it: workspace shortcuts and an optional "pick up where you left off" row. **No news feed, no sponsored tiles.** If AI is on, a prompt line appears in the same box | Mozilla's 2011 study (256,282 submissions, old and opt-in): users opened about 11 blank tabs a day, visited about 2 unique domains, and about 17% of domains made 80% of page loads, so shortcuts beat feeds. Edge and Dia are turning the new tab into an "intent box". Decide explicitly whether it is a launchpad or an intent surface; we choose launchpad plus resume |
| **Address and search bar** | One box for address, search and commands, with a visible mode badge (address, search, ask). Press Ctrl/Cmd+K for **Find Everything** across tabs, workspaces, history, bookmarks and page text. Never auto-send ordinary searches to AI | Chrome's test that redirected all queries to AI mode had "no current plans" to ship. Reviews disagree on whether Dia kept a command palette |
| **Tab layout** | Horizontal by default (familiar), one-click switch to a collapsible vertical list. Sleeping tabs show a ring. Workspace colour on the active tab | Vertical tabs help people who "page park" many tabs and need readable titles ([NN/g, 2015](https://www.nngroup.com/articles/multi-tab-page-parking/)); they cost page width on small screens. Offer both as presets |
| **Sidebar** | Closed by default. Holds Find, Bookmarks, History, Downloads, and the optional AI panel. **Docked, never a floating window.** Decoupled from the tab strip | A persistent AI panel keeps context across tabs but permanently takes width. PCMag (via a secondary source) found docked panels more cohesive than pop-out assistants. Firefox's tabs move with the sidebar to the right, a coupling to avoid |
| **Bookmarks** | Simple star-to-save into the current workspace, folders, optional bar, full import | Research shows bookmark organization fails, and re-finding mostly happens by search, so lean on search over filing [inference] |
| **History** | Time-grouped, searchable by page text, per-workspace filter, "forget the last hour", local only | History is sensitive. Because history can feed AI features, scope and expiry must be visible |
| **Downloads** | Toolbar panel with progress and safe-file warnings; open in folder; per-workspace location optional | Basic trust feature; no sourced research [Assumption] |
| **Settings** | One searchable page, plain language, with sections for Workspaces, Privacy, **AI (master switch and per-feature)**, Sync, Appearance (3 presets, density), Accessibility | Firefox Nova's calmer settings, "Window density" and global AI controls are the reference ([It's FOSS, 2026-09-29](https://itsfoss.com/news/firefox-nova-redesign/)) |
| **Profiles / workspaces** | Promote workspaces to power users (this is our product); hide the selector until a second one exists for casual users | Dia says "Most people don't use profiles" (unsourced) while Arc users called their absence a deal breaker, so segment the display. Name to be tested: "Workspace" or "Profile" (Dia renamed Spaces to Profiles to simplify) |
| **Private browsing** | A visually distinct window; clear label; no AI, no agent, no workspace memory | Chrome auto browse is unavailable in Incognito; Atlas logs you out in private windows |
| **AI assistant interface** | Docked panel, closed by default, user-started. A "what it can see" line (this page, selected tabs, nothing). Sources shown. Per-feature switches and a master off. Visible activity state with a non-visual equivalent. **No autonomous actions in v1** | Edge's opt-in "Page Context" and visible cues; Brave's isolation and "not proof of safety"; Chrome's "You remain responsible for Gemini's actions" shifts liability to users. Brave and Simon Willison argue confirmation prompts are weak protection ([Willison, 2025-08-25](https://simonwillison.net/2025/Aug/25/agentic-browser-security/)) |

### 6.4 Information architecture and navigation

**Main window**

```
+----------------------------------------------------------------------+
| [Client A v]  <  >  R   [ address / search / ask  (mode badge) ] [Find] [Panel] |
+---------------+------------------------------------------------------+
| TABS          |                                                      |
| (horizontal   |                                                      |
|  default;     |                  Web page                            |
|  vertical     |                                                      |
|  preset)      |                                                      |
| Pinned        |                                                      |
| Today         |                                                      |
| Sleeping *    |                                                      |
| Archive       |        [Side panel: closed by default]               |
+---------------+------------------------------------------------------+
 * ring icon = tab is asleep and will reload when opened
```

**Navigation structure**

```
Browser
|-- Workspace switcher  (Client A | Client B | Personal | + New)
|     |-- each workspace: own logins, cookies, extensions, tabs, history filter
|     `-- rules (later): "links from Slack open in Client A"
|-- Address / search / ask box
|-- Find Everything (Ctrl/Cmd+K): tabs, workspaces, history, bookmarks, page text
|-- Side panel (closed): Bookmarks | History | Downloads | Ask (only if AI is on)
|-- Private window (separate, no AI, no memory)
`-- Settings
      |-- General: default browser, startup, import, language
      |-- Workspaces: create, colour, separation rules
      |-- Privacy and security: blocking, GPC signal, data, usage reports (opt-in)
      |-- AI: master switch, per-feature switches, what is shared
      |-- Sync and account: devices, encryption key, recovery
      |-- Extensions
      |-- Appearance: 3 layout presets, density, themes
      |-- Accessibility
      `-- About and updates
```

**Workspace model** (the one new idea users must learn)

```
You
 |-- Workspace "Client A"  -->  logins A, tabs A, pinned A
 |-- Workspace "Client B"  -->  logins B, tabs B, pinned B
 `-- Workspace "Personal"  -->  personal logins, tabs
Nothing leaks between workspaces unless you move it on purpose.
```

### 6.5 First-time experience: from install to the first browsing session

```
[1] Install and open
      |
[2] "Bring your stuff"  - import passwords, bookmarks, history, open tabs, extensions
      |   (show what was found; one click; progress; skip allowed)
[3] Pick a layout preset (3 choices, preview, changeable later)
      |
[4] Create workspaces  - "Work", "Personal", optional client names (skip allowed)
      |
[5] Search engine choice (neutral list, no pre-selected sponsor)
      |
[6] Default browser?  - one explicit, skippable ask with a reason; shown once
      |
[7] AI card: "AI is off. Turn on later in Settings > AI."   (no sign-in required)
      |
[8] First browsing session. Sign-in for sync is offered later, when it is needed
```

Reasoning: Mozilla's first-run research (about 2016-17, undated wiki) found only 8-9% signed up for an account on the first-run page, about half thought an account was required, and an opt-out default-browser checkbox was effective but seen as "sneaky" ([Mozilla wiki](https://wiki.mozilla.org/Firefox/Onboarding)) [Old, internal]. Atlas and Firefox put import first. The EU choice-screen evidence suggests a neutral search or browser choice step gets adoption from people who would never change a default manually, though the strong numbers come from Mozilla and DuckDuckGo ([Mozilla, 2026-05-11](https://blog.mozilla.org/netpolicy/2026/05/11/six-million-selections-later-how-the-dma-is-giving-people-browser-choice/)) [Vendor claim]. No published 2024-26 funnel benchmark for install-to-import-to-default exists in the notes, so set your own and measure.

### 6.6 Key user journeys

| Journey | Steps | Success signal | Main risk |
|---|---|---|---|
| **Switch from Chrome and keep everything** | Install, import, check tabs and passwords, sign in to a few sites | All open tabs and logins present within minutes | Missing tabs or passwords means instant abandonment |
| **Add a client** | Create workspace, name it, sign in to the same web app with the client's account | Two accounts of the same service open side by side with no log-out | Sign-in blocked by a site or by Google rules for embedded or unknown browsers |
| **Find that thing I saw** | Press Ctrl/Cmd+K, type words from the page, open result | Found in under 10 seconds [Assumption] | Local index misses content; privacy worries |
| **End the day, resume tomorrow** | Quit; reopen; workspaces and tabs return; sleeping tabs reload | Nothing lost | A crash or an update drops tabs |
| **Use AI once, then turn it off** | Turn on in settings, ask about a page, see what was shared, turn off | User feels in control | Hidden data sharing; trust loss |
| **Lose a laptop** | Sign in on a new device with the recovery key | Data restored | If the encryption key is lost, data is lost. Disclose this clearly |
| **Team admin (later)** | Create shared workspace template, invite five people | Members see the setup | Competes with free Edge for Business |

### 6.7 Tests to run before building

Moderated tests recommended by the research gap: (1) the new-tab design (launchpad versus intent box), (2) vertical versus horizontal default, (3) whether people understand what a workspace separates, (4) import success and abandonment, (5) whether people read an agent confirmation at all (no data exists on prompt fatigue beyond Brave's argument). Accessibility testing with screen-reader users is a launch requirement, not an extra.

---

## Part 7. Technical decision brief: five founder decisions shape cost and risk; the rest can wait for engineers

**Reading guide.** For each decision this part gives product implications, advantages, disadvantages, cost (only where the notes have public anchors), and dependencies. Cost figures are scarce: **no source quantified the total cost of building or maintaining a browser**, only team sizes, list prices and the researcher's labeled estimates.

### 7.1 Who decides what

| **Founders must decide** (they change the business, brand or risk) | **Engineers decide later** (once the founder choices are fixed) |
|---|---|
| 1. Which engine to depend on (Google, Mozilla or Apple) | How to structure the patch layer so each Chromium upgrade stays cheap |
| 2. Which platforms, in which order, and the iPhone stance | Automation for upgrades, build and release (official builds take hours) |
| 3. The ad-blocking and extension promise | How to host or reimplement extension support; MV2 handling if any |
| 4. The trust model: what is encrypted, what the company can read, account rules, recovery policy, whether AI sees browsing data | Sync protocol, server stack, key handling, storage encryption details |
| 5. The security budget and who is on call, including legal reporting duties | Sandbox hardening, patch pipeline, crash-reporting stack |
| 6. Whether to start talks with Google on Safe Browsing/Web Risk, Widevine and Web Store access | Update server design, delta updates, code signing |
| 7. AI cost model and pricing limits | Which model vendor and caching approach; user-agent and per-site fix policy |
| 8. Build in-house or buy parts; open-source stance | Test automation, observability |

### 7.2 Decision 1: the engine (Chromium, Gecko, WebKit or your own)

**What "building on an existing engine" means.** You rent the kitchen and keep ordering supplies. You get a working, secure rendering engine on day one. You then add your own front of house and re-apply it on every Chromium release, now every two weeks. You can change colours and add rooms, but you cannot decide how the kitchen works. If your changes touch Chromium's core code, each upgrade costs more.

| Criterion | Chromium (Blink) | Gecko (Firefox) | WebKit | From scratch (Ladybird) |
|---|---|---|---|---|
| Web compatibility | Highest | Good; occasional gaps | Good on Apple; porting elsewhere is costly | Alpha; "stable" planned 2028 [Single source] |
| License | BSD-3-Clause (permissive); cannot use Google's name to endorse your product ([Chromium LICENSE](https://chromium.googlesource.com/chromium/src/+/main/LICENSE)) | Mozilla's code license, but its **trademark policy forbids using Firefox branding in a fork** ([Mozilla policy](https://www.mozilla.org/en-US/foundation/trademarks/policy/)); the code license text was not re-checked | LGPL and BSD mix: modified library files must be offered under LGPL ([WebKit licensing](https://webkit.org/licensing-webkit/)) | Open source; license not checked |
| Extensions | Chrome Web Store, Manifest V3 | Firefox add-ons, V2 and V3 | Safari extensions, partial coverage elsewhere | None |
| Mobile | Android yes; iOS no | Android yes; iOS no | iOS yes | Not a focus |
| Maintenance | Two-week rebase treadmill | Follow Mozilla's cadence | Apple's cadence; porting burden | Everything is yours |
| Key risk | Google leverage: API keys, Safe Browsing, Widevine, Web Store | Mozilla's funding is tied to Google | Platform lock to Apple | Time and money |
| Who is doing it | Brave, Vivaldi, Edge, Opera, Dia, Island, Prisma | Zen, Floorp, LibreWolf, Mullvad | Orion (Apple platforms only after Oct 2026) | Ladybird (donations) |

Sources: cadence from the [Chrome blog](https://developer.chrome.com/blog/chrome-two-week-release); license links above; [Orion/Digital Trends](https://digitaltrends.com/computing/kagi-is-pulling-orion-from-windows-and-linux-leaving-its-cross-browser-extension-dream-behind/); [Ladybird](https://ladybird.org/). Google's own support tiers matter for a work browser: Workspace lists Chrome as "fully supported", with Firefox, Safari and Edge "work well" but lacking offline Gmail and Docs on Firefox and Safari ([Google Workspace](https://knowledge.workspace.google.com/admin/support/troubleshooting/supported-browsers-for-google-workspace)) [Verified].

**Founder decision and recommendation.** Choose **Chromium with a deliberately thin patch layer**. Reasons: the target users live in Google Workspace and Microsoft 365, Chromium gives day-one compatibility, and the notes judge it the lowest-risk base for a commercial product. A Gecko base is credible for a small privacy brand (Zen proves it) but weakens Workspace parity and extension reach. WebKit is realistic only on Apple platforms. Your own engine is a donation-funded multi-year mission, not a product plan. **Cost anchors:** Vivaldi about 60 staff, Brave an estimated 340-357 (third-party, not company-confirmed), Orion six developers, Ladybird 4-8 full-time engineers; a small team can plausibly maintain a thin shell on one or two desktop platforms plus a sync and AI layer, but not a deep fork with its own UI everywhere (the researcher's estimate [Estimate]). **Dependencies:** Google's keys, Safe Browsing, DRM and Web Store. *License summaries here come from the research notes and are not legal advice; counsel should review them (Part 10).*

### 7.3 Decision 2: platforms (Windows, macOS, Linux, Android, iOS)

| Platform | Product implication | Advantages | Disadvantages | Recommendation |
|---|---|---|---|---|
| **Windows** | Largest desktop base for work; Edge is the incumbent (13.24% of desktop) | Chromium is mature there; Dia's Windows build is only "early" | Edge bundling and nudges; code-signing and store rules (costs not researched) | **First** |
| **macOS** | Strong for creative and knowledge workers [General knowledge, not verified in this research] | Dia, Orion, SigmaOS target it | Apple notarization (not researched) | **First** |
| **Linux** | Small share; extra QA and packaging | Chromium's updater supports it | Kagi stopped Orion for Linux (updates ended 2026-10-02) because the team was "far too few to cover three versions" ([Digital Trends](https://digitaltrends.com/computing/kagi-is-pulling-orion-from-windows-and-linux-leaving-its-cross-browser-extension-dream-behind/)) | Not initially |
| **Android** | Cheapest mobile platform for Chromium; Chrome for Android has no real extension support, so extensions are a differentiator | Vivaldi and Helium ship desktop extensions on Android | Firefox for Android supports only a subset of extension APIs ([Extension Workshop](https://extensionworkshop.com/documentation/develop/differences-between-desktop-and-android-extensions/)) | After v1.0 |
| **iOS** | Every iPhone browser is WebKit-based in practice. Rules: App Review guideline 2.5.6 requires WebKit; EU and Japan allow alternative engines under tough conditions (90% of Web Platform Tests, 80% of Test262, memory-safe code, 15-30 day patch deadlines, EU-only separate app) ([Apple](https://developer.apple.com/support/alternative-browser-engines/)) | A WebKit shell can still carry your sync, workspaces and blocking, with Safari-style extensions only | No Chrome engine behaviour, no desktop-class ad blocking, limited extension parity; no vendor has shipped a non-WebKit engine in the EU after more than two years ([MacRumors, 2026-06-17](https://www.macrumors.com/2026/06/17/webkit-rule-costs-ios-users-browser-performance/)); the UK regulator says it expects to progress work on removing the WebKit restriction but has published no requirement ([CMA, updated 2026-10-20](https://www.gov.uk/guidance/the-cmas-programme-of-work-across-mobile-platforms)) | **Assume WebKit through 2027**; decide later if a companion app is worth it |

**Desktop versus mobile.** For a work browser, desktop is where tabs, accounts and logins pile up, so start there. Mobile is a sync companion, not the first product.

### 7.4 Decision 3: extensions

| Option | What it means | Advantages | Disadvantages | Cost and dependency |
|---|---|---|---|---|
| A. Chromium with Chrome Web Store compatibility, MV3 only, plus your own native blocker | Accept loss of full uBlock Origin | Cheapest; native blocking cannot be killed by MV3 (Brave and Vivaldi do this) | "uBlock Origin works" is not a promise you can make | Needs Web Store access (observed practice, no guarantee found) |
| B. A, plus hosting a few MV2 extensions yourself (the Brave model) | Allowlist like Brave's four | Strong for ad-blocker fans | Extra work on every rebase because Chromium deletes MV2 code; Brave says only "as long as we're able" ([Brave blog](https://brave.com/blog/brave-shields-manifest-v3/)) | Ongoing engineering |
| C. Gecko base | Full MV2 and V3, Firefox catalog | Mozilla says it has no plans to drop V2 | Smaller catalog; weaker Chrome parity | Mozilla dependence |
| D. WebKit base (Orion model) | Safari extensions plus a ported API | Light on small teams | Partial API coverage (Orion claims about 70%) [Snippet only] | Apple platforms only |

Key facts: Google removed the last Manifest V2 extensions from its store on **2026-08-31** ([Chrome timeline](https://developer.chrome.com/docs/extensions/develop/migrate/mv2-deprecation-timeline)) [Verified]. Press says Chrome 150 and 151 closed the remaining workarounds, which is more detailed than Google's own page and not fully reconcilable with it ([PiunikaWeb, 2026-06-12](https://piunikaweb.com/2026/06/12/chrome-ublock-origin-mv2-brave-firefox-ad-blocker-alternatives/)) [Conflict, minor]. No term was found that bars forks from the Chrome Web Store, but nothing guarantees access, so **plan a fallback and ask counsel to read the store terms**. **Founder decision:** is "works with your Chrome extensions" a headline promise, and is "blocks ads" a built-in feature? Recommended: yes to the first, native blocking for the second, no MV2 promise.

### 7.5 Decision 4: sync infrastructure and the trust model

Google's Chromium documentation says many Google APIs "are specific to Google and not intended for use in derived products", and since **2021-03-15** third-party Chromium builds lost Chrome Sync ([Chromium API keys](https://www.chromium.org/developers/how-tos/api-keys/); [OMG! Ubuntu](https://www.omgubuntu.co.uk/2021/01/chromium-sync-google-api-removed)) [Verified]. So **every serious fork runs its own sync**.

| Option | What it means | Advantages | Disadvantages |
|---|---|---|---|
| 1. Reuse Chromium's sync client plus a Brave-style open-source server | Brave's Go server (MPL-2.0) speaks Chromium's sync protocol, uses DynamoDB, encrypts client-side with a key from a recovery phrase ([Brave Sync v2 wiki](https://github.com/brave/brave-browser/wiki/Brave-Sync-v2); [go-sync](https://github.com/brave/go-sync)) | Lowest effort; server sees only metadata | Tied to an older Chromium protocol (pinned to Chromium 116); license terms need counsel; iOS support partial |
| 2. Build your own protocol and service | Full control | Works on any engine | Highest cost |
| 3. Launch without sync (Zen's path) | Skip it | Cheapest | Users with several devices churn |

**Trust-model choices only founders can make:** is encryption mandatory (Vivaldi) or optional (Chrome's passphrase)? Is there an account (email) or an anonymous recovery phrase (Brave)? What happens if a user loses their key? With client-side encryption the company **cannot** reset it, which is a support and trust trade-off. No published sync running costs exist from Brave, Vivaldi or Mozilla, and no independent audit of Brave's or Vivaldi's sync was found. For a recommended path: encrypted sync, recovery phrase, no email required, minimal server metadata [recommendation].

### 7.6 Decision 5: security, sandboxing, updates and maintenance

**What you inherit.** Chromium's sandbox and Site Isolation come with the engine ([Chromium sandbox design](https://chromium.googlesource.com/chromium/src/+/main/docs/design/sandbox.md)). **What you inherit with it is an obligation.** Zero-days hit components inside Chromium (V8, Skia, Dawn), so every fork is exposed; BleepingComputer counts 6-7 exploited Chrome zero-days through early September 2026 and eight in 2025 ([BleepingComputer, 2026-09-09](https://www.bleepingcomputer.com/news/security/google-patches-seventh-chrome-zero-day-exploited-in-attacks-this-year/)) [Single source, internal inconsistency]. Brave's published pace is the working standard: ship within about 24 hours of Chromium, with minor security releases about weekly ([Brave release schedule](https://github.com/brave/brave-browser/wiki/Brave-Release-Schedule)).

| Item | Detail | Founder implication |
|---|---|---|
| Patch pipeline | About 26 major rebases and about 52 security windows a year [Estimate]. Vivaldi: a rebase takes several workdays plus build fixes plus weeks of testing, and it uses the 8-week Extended Stable to cope ([Vivaldi](https://vivaldi.com/?p=441493)) | A permanent on-call function, not a project. Extended Stable (kept at eight weeks "for enterprise administrators and Chromium embedders") may ease it, and Google says it is "adapting these channels" ([Chrome blog](https://developer.chrome.com/blog/chrome-two-week-release)) |
| Auto-update | Open-source Chromium Updater (a replacement for Google's Omaha) for Windows, macOS, Linux, customizable by third parties; Brave also used Sparkle on macOS (older wiki, possibly outdated) ([updater design](https://chromium.googlesource.com/chromium/src.git/+/HEAD/docs/updater/design_doc.md)) | You run the update server; it doubles as a usage counter |
| Safe Browsing | The free API is "for non-commercial use only"; commercial use needs Google's paid Web Risk (price not retrieved). Brave proxies requests so Google never sees the IP ([Safe Browsing terms](https://developers.google.com/safe-browsing/terms)) | Ask Google early; do not assume the free tier is allowed |
| Widevine DRM | A license is required, there is no fee, but approval is discretionary. A solo developer waited four months and was refused (2019); Zen says it is waiting for approval (July 2026) ([Google](https://developers.google.com/widevine/drm/overview); [Zen discussion](https://github.com/zen-browser/desktop/discussions/14536)) | Not needed for a work browser at launch; apply anyway |
| Code signing, notarization, store fees | Not researched | Budget unknown |

### 7.7 Data storage and privacy implications

By default Chromium stores profile data locally and protects secrets with operating-system keys. That stops casual file theft but not malware running as the user. Chrome's App-Bound Encryption (July 2024) was bypassed within weeks by several infostealers ([Elastic, 2024-10-28](https://www.elastic.co/security-labs/katz-and-mouse-game)), and a newer one (VoidStealer, Dec 2025) reaches the key without special privileges ([Kaspersky](https://www.kaspersky.com/blog/chrome-application-bound-encryption-bypass-voidstealer/55735/)) [Snippet only]. Three options: (1) local-first with optional E2EE sync (Brave, Vivaldi style); (2) cloud account with server-held keys, easier recovery and richer cross-device AI, but you hold readable data; (3) a hybrid. **AI that reads page text or history conflicts with E2EE unless inference runs on the device or the user opts in.** Holding any user data on servers brings GDPR and CCPA duties, breach reporting and subpoena exposure; E2EE with minimal metadata shrinks all of them (see Part 10). Recommended: **local-first, E2EE sync, minimal server metadata, no server-side plaintext, no built-in vault of your own.**

### 7.8 Infrastructure and operating costs

| Item | Public anchor | My estimate [Estimate unless noted] |
|---|---|---|
| Update and installer hosting | Cloudflare R2: $0.015 per GB-month storage, egress free ([Cloudflare](https://developers.cloudflare.com/r2/pricing/)). CloudFront flat plans: Pro $15 a month (50 TB), Business $200 (50 TB, 125M requests) ([AWS](https://aws.amazon.com/cloudfront/pricing/)) | Assume a 100 MB update and two updates a month: 100,000 users is about 20 TB a month, 1 million about 200 TB. Differential updates cut this a lot. Hosting is small next to engineering |
| Sync servers | None published | Under 100,000 users, a small database and a few servers; cost is mostly engineering and monitoring |
| Crash reporting, telemetry | Not priced in the notes | Use open source or a service; the privacy policy matters more than the bill |
| Search suggestions | Chromium defaults to Google's; alternatives are a business choice | No cost data |
| **AI inference** | Vendor list prices (Anthropic, Nov 2026): small model $0.10 per million input tokens and $0.50 output; mid-tier $2 and $10; a "browser-use" toolset adds about 6,600 input tokens per request plus screenshots ([Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing)) [Verified for this vendor; others differ] | At 50 assistant calls a day with 3,000 input and 500 output tokens: **about $0.80 per user per month on the small model, about $16 on the mid-tier model**. Agent calls with screenshots cost multiples. A free tier on a mid-tier model can cost more than a $10-20 plan earns |

### 7.9 Recommended technical path (to confirm with engineers)

Chromium with a thin patch layer; Windows and macOS first; MV3 extensions plus a native blocker; E2EE sync on a Brave-style server (license reviewed); a patch SLA of 1-3 days; a Web Risk contract or a proxy design for bad-site warnings; no own password vault; local-first data; AI optional with a small default model and metered premium. **Early technical tests:** (1) does Google sign-in work normally in your build, (2) can you build and ship an update end to end, (3) does Chrome Web Store installation work, (4) can per-workspace account separation be built cleanly.

---

## Part 8. Business model analysis: the money in browsers flows to whoever owns the default, so a newcomer should charge the user

### 8.1 What the evidence says about each model

| Model | How it works | Advantages | Disadvantages and risks | Trust effect | Fit for this product |
|---|---|---|---|---|---|
| **Default search deals** | A search company pays the browser for default placement or a share of search ad revenue | Biggest revenue per user at scale; free to users. Mozilla earned **$498.2M of $680.4M** in 2024 from royalties, about 86% from one customer ([Mozilla financials](https://stateof.mozilla.org/pdf/Mozilla%20Fdn%202024%20-%20AuditedFinancials.pdf)) | Judge Mehta's order (2025-09-02, final judgment 2025-12-05) **bans exclusivity and any revenue share tied to keeping a default beyond one year, but does not ban payments**; the DOJ and states are cross-appealing to get a payment ban, and no appeal decision existed by 2026-10-21 ([Mehta opinion](https://storage.courtlistener.com/recap/gov.uscourts.dcd.223205/gov.uscourts.dcd.223205.1436.0.pdf); [DOJ brief](https://www.justice.gov/atr/media/1454586/dl)). The court expects rivals to pay less than Google. No public rate card exists for Bing, Yahoo, DuckDuckGo, Brave, Ecosia or Kagi. Mozilla's Google agreement was due to expire 2026-12-01, Opera's on 2026-12-31 outside the US and 2027-01-31 in the US ([Opera 20-F](https://www.sec.gov/Archives/edgar/data/1737450/000173745026000005/opra-20251231.htm)), and no renewal terms were found | Neutral to negative: users cannot see it | **Do not rely on it.** Legal and available, but a newcomer has no leverage. Terms are one year |
| **Subscriptions (the browser or its extras)** | Users pay monthly or annually | Best trust fit. Kagi $5 / $10 / $25 a month; Orion+ $5 a month, $50 a year, $150 lifetime; Polypane from EUR 9 a month; Brave Origin $59.99 one-time | Conversion is small: Orion had 2,480 paid supporters among 1M+ downloads (about 0.25% [Estimate]); Kagi has about 76,000 members; Mozilla's subscription line was $66.4M versus $498M royalties | Highest | **Primary model** |
| **Premium features (freemium)** | Free core browser; paid workspaces, sync, team tools | Free tier drives trust and spread; paid tier funds the work. Dia keeps its browser free with no AI and charges for AI | You must keep the free tier good enough to spread without giving away the reason to pay | High | **Yes**, with the free tier staying fully usable |
| **AI subscriptions** | Paid assistant or agent | Neon $19.90 a month; Dia $20 and $100; Comet moved from $200 to free; Atlas free with paid agent, then closed | Real marginal cost per user, and rivals bundle similar help free. Product Hunt users say "Chrome plus a frontier-model subscription costs about the same". Perplexity reportedly dropped AI-integrated ads for subscriptions citing trust (single source) | Medium | **Metered add-on only**, not the foundation |
| **Enterprise and team seats** | Per-seat fees for admin, security, policy | Only category with rising valuations (Island $6.4B; Talon $625M; Gartner forecast 10% to 25% adoption by 2028). Direct per-seat revenue | Incumbents bundle at **$0 (Edge for Business with Microsoft 365) to $6 per user per month (Chrome Enterprise Premium)**; long sales cycles; security audits; Gartner told firms to block AI browsers | Clean | **Later phase**, as a team tier |
| **Advertising** | Show ads on the new tab or in search | Opera: $116.8M of $182.8M in Q3 2026 (64%); Brave Ads gives users 70% | Needs millions of users; Opera's cost of inventory sold rose 45% to $70.3M ([PPC Land](https://ppc.land/opera-loses-5-million-users-but-earns-22-more-from-each-one/)); sponsored content hurts trust | Negative to mixed (DuckDuckGo's contextual model is the better-regarded version) | **Avoid** |
| **Affiliate links, sponsored tiles** | Earn when users click or buy | Easy to add | Brave's 2020 auto-added referral codes were reversed after backlash; Honey reportedly lost about 3M of 20M users in two weeks after a December 2024 exposé ([Wikipedia: Honey](https://en.wikipedia.org/wiki/Honey_(browser_extension))) [Single source] | Strongly negative when hidden | **Avoid** (at most disclosed and opt-in) |
| Crypto and fintech | Wallets, tokens, payments | Opera's OPay stake is carried at about $295-301M but cash contribution is unproven | Documented trust and regulatory damage | Negative | Avoid |
| Selling or licensing user data | Data to brokers or AI firms | Avast's browser extensions led to a $16.5M FTC fine (Feb 2024) | Legal and reputational ruin | Severe | Never |
| Donations or grants | Sponsors fund the work | Ladybird: sponsor tiers $1,000-$100,000 a year, 18 months of runway as policy; Zen: donations | Funds only a very small team, not a growth push | High | Only for a research side project |
| OS or hardware bundling | Preinstalled on devices | Edge on Windows, Samsung Internet on Galaxy | Not available to a newcomer; the only evidenced route is regulatory choice screens | n/a | Not available |

### 8.2 The unit-economics reality check

**Revenue per user from free browsers is small.** Opera earns about **$2.60 per monthly user a year** across 279M users; Mozilla's royalties work out to roughly $2.5-$3.4 per user; Brave is about $1 on mismatched dates and a third-party revenue estimate [Estimate, low confidence]. Kagi's paying members generate roughly $54-$300 a year each, but only about 76,000 exist ([Kagi stats](https://kagi.com/stats)). So subscription revenue per paying user is 20-100 times higher than ad or search revenue per user, but it comes from a small share of users [Estimate].

**How many payers does a small team need?** The notes' own illustration assumes about $200,000 a year per fully loaded engineer, so 10 people cost about $2M a year [Assumption]. Annual cost divided by annual price gives the number of payers.

| Yearly spend | Price $8 a month | $10 a month | $20 a month |
|---|---|---|---|
| $2M (about 10 people) | about 20,800 payers | about 16,700 | about 8,300 |
| $4M (about 20 people) | about 41,700 | about 33,300 | about 16,700 |

**How many total users that implies depends on free-to-paid conversion**, which no source measured for any browser. Orion's figure (about 0.25% of downloads) and SigmaOS's claim of more than 30% paying among "many thousands" of early users (a 2022 company claim, invite-only) bracket the range ([TechCrunch, 2022-11-16](https://techcrunch.com/2022/11/16/sigmaos-raises-4-million-to-build-a-browser-for-productivity-nerds/)). For 16,700 payers at $10 a month: at 0.25% conversion you need about **6.7 million** downloads, at 2% about **835,000**, at 10% about **167,000** [Assumption: rates are illustrations, not forecasts]. This is why a narrow audience with a high reason to pay matters more than raw reach. **No source quantified customer-acquisition cost.** Add it before trusting any model.

**AI can erase the margin.** At the notes' illustration of 50 assistant calls a day, a mid-tier model costs about $16 per user per month, more than a $10 plan earns. Use a small model by default, meter heavy use, or let users connect their own agent (Opera's Browser Connector adds no token cost to Opera) ([Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/opera-ltd-opra-q2-2026-190219834.html)).

**Team plans have a price ceiling.** With Edge for Business free inside Microsoft 365 and Chrome Enterprise Premium at $6 a seat, a team tier has to sell a workflow, not security basics.

### 8.3 Recommended model (and what we do not assume)

You do not have to assume ads or subscriptions are the only options, but the evidence leaves few alternatives for a small independent. Recommended order:

1. **Free browser core plus a paid individual plan** (workspaces beyond a limit, encrypted sync, history search depth, premium support). Test **$8-$12 a month** and an annual price, anchored on Polypane (EUR 9), Readwise ($9.99), Orion+ ($5 and $150 lifetime) and Dia's $20 for AI [Assumption].
2. **A lifetime or one-time option** for trust-sensitive buyers (Orion+ $150, Brave Origin $59.99).
3. **A team tier later** priced against the $0-$6 bundles, selling shared workspaces and onboarding.
4. **Metered or bring-your-own AI**, never bundled into a base price that cannot carry it.
5. **A non-exclusive search deal only if offered**, as a small supplement. Never plan around it.

**What not to do:** ads, sponsored tiles, affiliate injection, data licensing, crypto. Each has a documented trust or legal incident. Whether "free forever with no revenue" is viable depends on funding, not the market; Ladybird shows it works only for a very small, donor-funded team.

---

## Part 9. Risk assessment: the largest risks are demand, copying by incumbents, and a permanent security bill

Likelihood and impact (High, Medium, Low) are my judgments from the notes [Assumption]. The legal rows are research context, not legal advice.

| # | Category | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|---|
| P1 | Product | Demand is weaker than assumed (no retention or willingness-to-pay data in the research) | Medium | High | Stage gate with interviews, prototype and a paid pilot before engineering |
| P2 | Product | Incumbents copy the idea (Edge Workspaces V2, Chrome vertical tabs, Dia Profiles) | High | High | Narrow segment; compete on trust and depth of account separation; ship faster in that niche |
| P3 | Product | Too much novelty, as with Arc (5.52% multi-Space use) | Medium | High | Familiar defaults, presets, one novelty at a time, user tests |
| P4 | Product | Import incomplete, users abandon on day one | Medium | High | Import first, test tab-level completeness |
| P5 | Product | Trust shock (data incident, sunset, pricing reversal; Arc and Orion show the anger) | Medium | High | Public data-export and "if we ever close" commitments; plain legal text |
| T1 | Technical | An exploited Chromium bug stays unpatched in our build | Medium | High | 1-3 day patch SLA, automation, on-call, external penetration test before beta |
| T2 | Technical | Upgrade cost balloons because the patch layer is thick | High | Medium-High | Keep patches small; separate layer; track patch size as a metric |
| T3 | Technical | Google-controlled dependencies fail: Web Store access, Safe Browsing license, Widevine, API keys, Google sign-in | Medium | High | Early tests and talks; fallback plans; legal read of terms |
| T4 | Technical | Sync loses or exposes data; key loss locks users out | Medium | High | Client-side encryption, clear recovery messaging, staged rollout |
| T5 | Technical | Sites block or degrade unfamiliar browsers (Ladybird users report bot-detection blocks) | Medium | Medium-High | Chrome-compatible user-agent, test suite of top sites, per-site fix list |
| T6 | Technical | Malware steals saved passwords and cookies | Medium | High | OS keystore, no own vault, passkey and manager integration, user education |
| T7 | Technical | Per-workspace account separation is harder or buggier than expected (core feature) | Medium | High | Two-week technical spike in Phase 0 |
| C1 | Commercial | Conversion too low or acquisition too costly | High | High | Price tests, paid pilots, community and partner channels |
| C2 | Commercial | AI inference cost exceeds revenue | Medium | Medium | Small default model, metering, bring-your-own AI |
| C3 | Commercial | Runway too short for a permanent security and rebase team | Medium-High | High | Staged hiring; keep 18 months of runway as policy (Ladybird's rule) |
| C4 | Commercial | Distribution blocked by OS defaults and nudges (Edge on Windows) | High | Medium | Direct channels, partners, EU choice screens, referral loops |
| C5 | Commercial | Search deal revenue disappears if a payment ban is won on appeal | Low (we do not depend on it) | Low | Do not plan around it |
| C6 | Commercial | Lack of in-house browser expertise | Medium | High | Hire a senior Chromium engineer early; limit scope |
| L1 | Legal | Telemetry or consent design breaches EU/UK privacy rules (noyb filed against Mozilla over an on-by-default feature) | Medium | High | Privacy counsel before design; opt-in defaults; minimal data |
| L2 | Legal | EU Cyber Resilience Act reporting missed (in force since 2026-09-11; fines up to EUR 15M or 2.5% of turnover) | Medium | High | Incident owner, 24-hour triage, ENISA account, counsel |
| L3 | Legal | Missing California opt-out signal by 2027-01-01 | Medium | Medium | Build it into the MVP |
| L4 | Legal | Licensing or trademark breach (Chromium notices, codecs, Widevine terms, Mozilla marks) | Low-Medium | Medium-High | IP counsel; own brand; clearance search |
| L5 | Legal | AI or agent liability (Amazon v. Perplexity continues; AI Act transparency in force) | Low now | Medium | No agents at first; counsel before AI features |
| L6 | Legal | Children's data (COPPA) | Low | Medium | Design as not child-directed; counsel |
| O1 | Operational | Key-person risk in a tiny team (Zen's "bus factor") | Medium | High | Two people per critical area; documentation |
| O2 | Operational | No 24/7 incident response | Medium | High | On-call rota or contracted service |
| O3 | Operational | Support load from sync and lost-key cases | Medium | Medium | Self-serve guides; clear warnings |
| O4 | Operational | Signing, notarization and store rules slow releases (not researched) | Medium | Medium | Dry run in Phase 0 |
| O5 | Operational | AI model vendor changes price or terms | Medium | Medium | Keep the model layer swappable |

---

## Part 10. Initial product requirements document (PRD): a working draft that a stage gate can still kill

**Status.** Preliminary, version 0.1, dated 2026-11-29, for the recommended direction (a calm work browser for multi-account professionals). Everything marked [Assumption] is a hypothesis to test in Phase 0. The product name is not chosen; "the product" is used below.

### 10.1 Problem

People who work across many client or work accounts and dozens of tabs lose time and make mistakes. They sign in and out of the same web apps, use clumsy profile switching, lose pages they read, and are nagged by sponsored content and AI features they did not ask for. Chrome, Edge and Safari are bundled and optimized for their owners' businesses, and the trust gap is documented (Part 3). Browsing context should be separate by client, everything seen should be findable, and the browser should stay quiet.

### 10.2 Target users and personas

These are working hypotheses, not research findings [Assumption].

| Persona | Description | Main jobs | Main frustrations |
|---|---|---|---|
| **Agency operator** | Manages 5-20 small-business clients or brands; shares a few tools across all of them | Switch client contexts quickly; avoid posting from the wrong account | Logging out and in; mistakes between accounts; profile clutter |
| **Research-heavy professional** | Consultant, analyst or academic with 30-100 open tabs | Collect sources, return to them later, compare | Fear of losing tabs; bookmarks not working; finding "that article" |
| **Small-team lead** (Version 2) | Leads 5-30 people | Give the team the same setup; keep costs low | Free Edge for Business already exists; wants simple sharing, not heavy security tooling |

Not our users at first: general consumers, gamers, students, older adults, developers, regulated enterprises.

### 10.3 Goals and non-goals

| Goals | Non-goals |
|---|---|
| G1. Learn whether target users will pay (Phase 0 stage gate) | A general consumer browser or a Chrome replacement for everyone |
| G2. Ship a browser safe and stable enough for daily work | Autonomous AI agents; AI-first positioning |
| G3. Make "separate, remember, stay calm" visibly better than Chrome profiles and Edge Workspaces for this group | Own browser engine; iOS; Linux |
| G4. Keep patching within days, permanently | Ads, sponsored tiles, affiliate links, data licensing, crypto |
| G5. Earn trust: no nags, no hidden data use, plain legal text | Building our own password vault, VPN, news feed, or messaging |
| G6. Reach revenue from users, not ad or search deals | Enterprise security console at MVP |

### 10.4 Positioning and value proposition

**Positioning statement.** For professionals who work across many client or work accounts and dozens of tabs, the product is the work browser that keeps every context separate and every page findable. Unlike Chrome and Edge, it has no sponsored content, nags or forced AI. Unlike Dia and Opera Neon, AI is optional and priced separately from the browser.

**Three promises.** **Separate** (workspaces with their own logins). **Remember** (find anything you have seen). **Calm** (blocking on, nags off, AI only when asked).

**Why it is credible, and what we still must prove.** Competitors' product moves and complaints back the need (Part 2 and Part 3). The proof points we must earn: that account separation works on the sites our users use, that search over history is fast and private, and that the "calm" promise holds under pricing pressure.

### 10.5 MVP scope

**In:** Windows and macOS; Chromium-based; import; workspaces with account separation; tab management with sleeping tabs; Find Everything (local); session restore; native tracker and ad blocking; Global Privacy Control signal; local password storage using the operating system; Web Store-compatible extensions; commercially licensed bad-site warnings; auto-update with a patch pipeline; settings with presets; accessibility basics; opt-in crash reports; paid-plan sign-up.

**Out (deliberately):** agents; the AI panel (arrives in Version 2); sync (first Version 2 item); Android; iOS; Linux; team admin; integrations; Widevine; VPN; split screen; reading mode.

### 10.6 Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-1 | **Import** passwords, bookmarks, history, open tabs and extensions from Chrome, Edge, Firefox and Safari, with a visible results summary | Must |
| FR-2 | **Workspaces**: create, name, colour; each has isolated logins, cookies and site storage; switch in-window and by shortcut | Must |
| FR-3 | **Tabs**: pin, group, search; sleeping tabs with exclusions and a visible state; horizontal default and a vertical preset if available | Must |
| FR-4 | **Find Everything** (Ctrl/Cmd+K): search tabs, workspaces, history, bookmarks and page text, stored locally, with an off switch and expiry option | Must |
| FR-5 | **Session restore** after quit, update or crash | Must |
| FR-6 | **Address and search bar** with a mode badge; neutral search-engine choice at first run | Must |
| FR-7 | Bookmarks, history, downloads with safe-file warnings | Must |
| FR-8 | **Private window**: no history, no AI, no workspace memory | Must |
| FR-9 | **Blocking** of trackers and ads on by default; per-site switch; third-party cookie control; **Global Privacy Control signal** | Must |
| FR-10 | **Passwords**: save and fill with operating-system encryption; passkey support via the OS; third-party managers work | Must |
| FR-11 | **Extensions** compatible with the Chrome Web Store (Manifest V3) | Must |
| FR-12 | **Bad-site and malware warnings** through a licensed or proxied service, with wording the license requires | Must |
| FR-13 | **Updates**: automatic, signed, staged; Chromium security releases shipped within 1-3 days | Must |
| FR-14 | **Settings**: searchable; clear sections; AI section present as a placeholder if AI is not shipped | Must |
| FR-15 | **Accessibility**: full keyboard use, screen-reader labels, zoom, contrast and reduced-motion options | Must |
| FR-16 | **Crash reports** and basic usage counts, opt-in | Must |
| FR-17 | **Accounts and billing** for the paid plan; core browsing works without an account | Must for the paid pilot |
| FR-18 | **Data export and delete** (bookmarks, history, passwords in standard formats; account deletion) | Should (before public beta) |
| FR-19 | **Encrypted sync** with a user-held key and recovery phrase | Should (Version 2, first) |
| FR-20 | **Optional AI panel**, off by default, with scope line, sources, per-feature switches | Could (Version 2) |
| FR-21 | **Link-routing rules** to workspaces | Could (Version 2) |

### 10.7 Non-functional requirements

| Area | Requirement [Assumption] |
|---|---|
| Performance | No measurable slowdown versus Chrome on common sites and startup |
| Reliability | A crash-free-session target set before beta; zero tab loss on update |
| Compatibility | Top sites, Google Workspace, Microsoft 365, banking and video meetings pass a recurring test list |
| Security | 1-3 day patch SLA; signed updates; third-party penetration test before beta; coordinated vulnerability disclosure policy; a 24-hour incident runbook |
| Privacy | Local-first; no sponsored content; opt-in telemetry; client-side encrypted sync; no data sale |
| Accessibility | WCAG 2.2 AA-equivalent for the browser UI; keyboard and screen-reader testing at every release |
| Maintainability | Keep the patch layer small; track patch size and upgrade time per release |
| Supportability | Plain recovery guidance for key loss; status page |

### 10.8 Success metrics

No benchmark for browser retention or paid conversion exists in the research, so every target is a starting hypothesis [Assumption] to be reset after the first pilot data.

| Metric | Definition | Starting target |
|---|---|---|
| Activation | Share of installs that finish import and create 2+ workspaces within 7 days | 40% |
| Core engagement (north-star) | Users with 2+ active workspaces on 4+ days a week (Arc used "five days a week") | Track from day one |
| Retention | Users still active at day 30 | Set after pilot |
| Paid conversion | Share of active beta users paying | 2%; Orion's roughly 0.25% of downloads is a floor reference |
| Import quality | Share of tabs and passwords imported correctly | 95%+ |
| Stability | Crash-free sessions | 99.5%+ |
| Patch latency | Time from Chrome stable to our release | Median 2 days, never more than 3 [Estimate based on Brave's practice] |
| AI cost control (Version 2) | AI cost as a share of revenue per paying user | 20% or less |
| Trust | Privacy complaints and incidents | Zero unconsented data collection |

### 10.9 Assumptions to test

1. Enough multi-account professionals exist and will pay $8-$12 a month. 2. Account separation can be built cleanly on Chromium. 3. The Chrome Web Store stays accessible to a Chromium browser. 4. Google sign-in works normally in our build. 5. A licensed bad-site service is available at a workable price. 6. A team of 5-15 can maintain a thin Chromium shell on two desktop platforms. 7. "No nags" is enough of a reason to try and pay. 8. Incumbents will not remove the separation pain soon. 9. Legal and security reviews find no blocker (for example in sync-server licensing). 10. Word of mouth, communities and partners can acquire users at low cost (16% of surveyed switchers cite friends and family as a reason; vendor survey).

### 10.10 Open questions

Product name and trademark clearance. Launch countries and whether the EU is included at first. Free-tier limits (number of workspaces, history depth). Whether a team tier belongs in the first paid pilot. Which bad-site service, which hosting provider and which payment processor (not researched). Source-available or closed code (a source-available stance blunts the "sunset" fear, as Kagi and Zen show). Who is the named security owner. What runway is committed (Ladybird's rule is 18 months). Which AI vendor and whether to support bring-your-own agents. Whether Google sign-in and Web Store installs work in practice.

### 10.11 Dependencies

Chromium upstream and Google's release rhythm; Google (Web Store access, Safe Browsing or Web Risk, optional Widevine, API-key rules); operating-system code-signing and store rules (not researched); hosting and CDN; payment processor (not researched); AI model vendor (Version 2); outside counsel; a security assessor.

### 10.12 Milestones (all timing [Estimate])

| Milestone | When | Done when |
|---|---|---|
| M0: Validate and de-risk | Months 0-3 | 30-50 interviews; prototype tested; price tested; technical spikes on Google sign-in, Web Store install, account separation and update pipeline pass; privacy and IP counsel engaged; go/no-go |
| M1: Internal alpha | About month 6 | Chromium build with workspaces; end-to-end update; rehearsed security-patch release |
| M2: Private paid beta | About months 9-12 | All Must items; penetration test passed; privacy documents and incident runbook live; California opt-out signal in |
| M3: Public beta | About months 12-15 | Encrypted sync; data export and delete; retention and conversion data reviewed |
| M4: v1.0 | About months 18-24 | Optional AI panel; link routing; team features if demand exists; Android companion considered |

### 10.13 Legal, privacy and compliance considerations

**Not legal advice.** The table summarizes what the research notes verified, what it implies for this product, and where a qualified lawyer or security professional is needed. The research hit a search limit on many legal topics; those are listed as "not verified in this research".

| Topic | What the research verified (with dates) | What it means here | Professional review? |
|---|---|---|---|
| **EU privacy (GDPR and ePrivacy)** | The EDPB's guidelines on ePrivacy Article 5(3) (public consultation Nov 2023 to Jan 2024; content not read). noyb filed against Mozilla on 2024-09-25 over a feature enabled by default after an update; no outcome found ([TechCrunch](https://techcrunch.com/2024/09/25/mozilla-hit-with-privacy-complaint-in-eu-over-firefox-tracking-tech)). Firefox rewrote its Terms of Use on 2025-03-03 after backlash. GDPR articles on lawful basis, DPIAs, representatives, DPOs and transfers: not verified | Treat telemetry, experiments and anything that reads or writes on the device beyond what is strictly needed as consent-risk. Opt-in is the safe default | **Yes, before telemetry and sync design** |
| **UK** | ICO storage-and-access guidance finalized 2026-04-29; includes a section on whether browser settings can count as consent (answer not read) ([ICO](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-the-use-of-storage-and-access-technologies/)) | Same approach | Yes |
| **Cookie signals** | EU Digital Omnibus (proposal 2025-11-19) would move cookie consent into GDPR; the Council's text of 2026-06-18 **dropped the browser-signal article (88b)**; Parliament's position pending ([PPC Land](https://ppc.land/eu-council-drops-cookie-signal-after-google-lobbying-eur-40-50-bn-at-stake/)). Do Not Track: not verified | Build a Global Privacy Control signal now and keep a slot for a future consent signal | Yes (law unsettled) |
| **California** | **AB 566 (signed 2025-10-08): every browser must include an opt-out preference signal setting by 2027-01-01** ([CPPA](https://cppa.ca.gov/announcements/2025/20251008_2.html)). Hunton reports a liability safe harbor for browser makers; the CPPA page does not mention it [Conflict]. Other US state laws: not verified | A launch requirement for anyone serving Californians in 2027 | Yes |
| **Children** | The amended US COPPA Rule (announced 2025-01-16) limits retention and sharing of children's data; exact effective dates not stated on the page read ([FTC](https://www.ftc.gov/news-events/news/press-releases/2025/01/ftc-finalizes-changes-childrens-privacy-rule-limiting-companies-ability-monetize-kids-data)). UK Children's Code, state age laws: not verified | Design as not directed to children and get an opinion | Yes |
| **India and Brazil** | India's DPDP Rules were notified 2025-11-14. Baker Botts says notice, security, breach, children and retention rules start 18 months later (about mid-May 2027); Legal500 says some start immediately [Conflict]. Brazil's LGPD: not verified | Counsel must confirm the dates against the government notification | Yes |
| **Passwords and credentials** | Chrome hardened cookie storage in 2024; infostealers bypassed it. Apple's EU engine rules require memory-safe code and process separation. GDPR security duties, US breach laws, FTC practice and passkey rules: not verified | Do not build a vault; use the OS keystore; breach scope shrinks with client-side encryption | Yes (security) |
| **Retention, deletion, portability** | COPPA bars indefinite retention; DPDP has retention rules; GDPR articles 15-20 and CCPA timelines: not verified | Ship export and delete; E2EE reduces what can be compelled or breached | Yes |
| **Security disclosure and incidents (EU Cyber Resilience Act)** | **Since 2026-09-11** manufacturers must report actively exploited vulnerabilities and severe incidents: early warning in 24 hours, notification in 72 hours, final report within 14 days of a fix (vulnerabilities) or one month (incidents). Main duties apply from **2027-12-11**. Browsers are listed as **Important Class I** products. Penalties up to EUR 15M or 2.5% of worldwide turnover. Support period at least five years. Third-party component bugs must be passed to the maintainer ([European Commission, 2026-09-11](https://commission.europa.eu/news-and-media/news/safer-and-more-secure-digital-products-2026-09-11_en); [Matheson](https://www.matheson.com/insights/the-eu-cyber-resilience-act-recap-reporting-obligations/); [Skadden](https://www.skadden.com/insights/publications/2026/09/get-ready-reporting-faqs-and-checklist)) | A named incident owner, a 24-hour triage path, an ENISA/CSIRT account and a parts list (SBOM) before the first release. The conformity route for Class I was not retrieved. NIS2: not researched | **Yes, security and CRA specialist** |
| **Vulnerability disclosure norms** | Mozilla's bounty offers legal safe harbor to good-faith researchers and says compliant research is "authorized" under US computer-crime law ([Mozilla](https://www.mozilla.org/en-US/security/bug-bounty/)). Chrome and Brave program rules, CVE process: not verified | Publish a disclosure policy and safe-harbor text | Yes |
| **Third-party integrations** | Chromium API keys are for the legal entity that accepted the terms and "are not for distribution". The free Safe Browsing API is non-commercial only and requires the wording "Advisory provided by Google" and qualified language such as "suspected" ([Chromium docs](https://chromium.googlesource.com/chromium/src/+/main/docs/api_keys.md); [Google](https://developers.google.com/safe-browsing/v4/usage-limits)). Widevine needs a separate Google license; Chrome Web Store terms for other browsers: not read | Each is a negotiation or a build. Plan them before launch | **Yes (IP and commercial counsel)** |
| **IP and engine licensing** | Chromium is BSD-3-Clause. WebKit is LGPL and BSD with obligations to share modified library files. Gecko's MPL terms: not re-verified. Mozilla's trademark policy forbids Mozilla names in forks. Bundled third-party notices, FFmpeg and codec patents (H.264, AAC, HEVC, AV1): not verified | Choose a distinct brand; run trademark clearance; review the sync-server license (MPL-2.0 for Brave's) | **Yes** |
| **Platform and competition law** | EU DMA choice screens (Commission closed the Apple user-choice case 2025-04-23); Japan's MSCA in force 2025-12-17/18; UK CMA has designated Apple and Google for mobile and says it expects to progress WebKit-restriction work (updated 2026-10-20). Eligibility criteria for choice screens: not researched | These help a new browser; check eligibility | Yes |
| **Accessibility law** | The European Accessibility Act's covered list does not name browsers (page read); ADA, Section 508 and EN 301 549: not researched | Treat accessibility as a requirement and procurement need; get an audit and a VPAT-style report | Yes (consultant) |
| **AI law and agent liability** | The EU AI Act's transparency duties (Article 50) apply from 2026-08-02; the AI Omnibus (adopted 2026-07-08) delays high-risk duties to 2027-12-02 and 2028-08-02. In Amazon v. Perplexity a federal judge granted an injunction on 2026-03-09 against an agent shopping on Amazon, and the Ninth Circuit vacated it on 2026-08-04 on the reasoning that the user, not the browser vendor, accesses the site; the case continues. CyberScoop and Engadget differ on how the appeal was described [Conflict] | No agents at first. Before any AI feature: contracts with the model vendor, data transfers, honest agent identification | **Yes, before AI ships** |
| **Export controls, content duties, government requests** | Not verified in this research (US encryption rules, DSA or UK Online Safety Act applicability, lawful-intercept and transparency-report norms). App-store age-rating questions were due by 2026-01-31 for Apple | Standard checklist items for counsel | Yes |

**Suggested order of professional help (my sequence [Assumption]).** (1) Privacy counsel, before telemetry and sync decisions: lawful bases, consent design, jurisdictions, representative and data-protection-officer questions. (2) IP and open-source counsel in parallel: licenses, brand, Google-dependency plan, codecs. (3) A product-security lead plus an external security assessor before beta; a CRA-specialist adviser for the 2027 conformity route. (4) US privacy review for the California signal and children before beta. (5) AI and technology counsel before any AI feature. (6) Distribution advice on platform rules and encryption export classification. (7) An accessibility audit. (8) A broker for cyber and errors-and-omissions insurance (inference; no source).

---

## Part 11. Strategic recommendations: ten direct answers (as of 2026-11-29)

### 1. Is there still a meaningful opportunity to launch a new browser in 2026?

**Not for a general browser. Yes, conditionally, for a narrow paid one.** Against a general browser: Chrome 68.79% and Safari 16.59% of page views ([StatCounter](https://gs.statcounter.com/browser-market-share)); 54% of US adults have not seriously considered switching (vendor survey); revenue per free-browser user is only about $1-3.5 a year [Estimate]; and in 2026 alone Atlas closed, Arc got a shutdown date, Comet went free, and Kagi cut two platforms. For a narrow product: the pain points around trust, re-finding and multi-account work are documented, Atlassian and Microsoft are moving toward work-focused browsing, and subscriptions in this space have price anchors of about $5-$20 a month. **What would change this answer:** if Phase 0 finds that Chrome profiles or Edge Workspaces already satisfy the target users, or that nobody pays, stop. If Chrome or Edge ship real per-client account separation, the gap closes. If Google's Web Store or sign-in rules block a Chromium fork, the plan changes.

### 2. Which user segment first?

**Multi-account professionals** (agencies, virtual assistants, consultants) **and research-heavy professionals** (analysts, academics with 30-100 tabs). They feel the pain weekly, they can expense $8-$12 a month, and they influence each other. Avoid marketing to "anti-detect" multi-account buyers, whose use cases partly depend on evading platform rules ([AFFMaven, vendor-claim blog](https://affmaven.com/antidetect-browser-market-report/)). Developers are a later add-on channel (Polypane shows a durable but small niche); students, older adults and gamers are not first.

### 3. What should the primary value proposition be?

**"Separate, remember, calm."** Every client or project gets its own logins. Everything you have seen is findable. No nags, no sponsored content, AI only when you ask. This is a promise incumbents cannot easily make because their business models run on search, ads, bundling and AI funnels.

### 4. The ten most important features to consider

| Rank | Feature | Why |
|---|---|---|
| 1 | **Workspaces with true account separation** | The differentiator; documented demand signal ("deal breaker") |
| 2 | **Complete import** (tabs, passwords, bookmarks, history, extensions) | Migration friction is the main switching barrier |
| 3 | **Find Everything**, local search over what you have seen | Re-finding is documented and unsolved |
| 4 | **Session restore and sleeping tabs with exclusions** | Fear of losing tabs drives overload |
| 5 | **Native tracker and ad blocking, plus the Global Privacy Control signal** | Survives Manifest V3; a legal requirement in California from 2027-01-01 |
| 6 | **Chrome extension compatibility (Manifest V3)** | Keeps password tools and work add-ons working |
| 7 | **Fast, signed auto-updates with a 1-3 day patch SLA** | Security and compatibility depend on it |
| 8 | **Encrypted sync with a user-held key** | Multi-device professionals need it; no Chrome Sync for forks |
| 9 | **Settings with an AI master switch and layout presets** | Makes "calm" and "AI optional" visible and checkable |
| 10 | **Website compatibility and accessibility** | Google Workspace and Microsoft 365 must work; keyboard and screen-reader use are launch requirements |

An optional, off-by-default AI panel is the next candidate after these ten.

### 5. What should the first version contain?

The MVP in Part 10: Windows and macOS, Chromium-based, items 1-7, 9 and 10 above, local-only (sync follows), a paid plan, and a free core. Sync comes first in Version 2. Most "browser basics" (address bar, tabs, history, downloads, private mode, settings) arrive with Chromium; the work is configuring them, adding services Google withholds, and building the differentiator.

### 6. What should we deliberately avoid building initially?

Autonomous AI agents (unsolved prompt injection; Atlas shut; per-user cost). Our own engine (Ladybird needed about seven years to a no-security-promises alpha). iOS and Linux. Ads, sponsored tiles, affiliate links, crypto, data licensing (each has a documented trust or legal incident). A built-in password vault, VPN, news feed or messaging. A new tab paradigm (Arc's "novelty tax"). Enterprise security tooling (crowded, sales-led). Free AI for everyone (a mid-tier model can cost about $16 a user a month [Estimate]). Anything built only because a competitor has it.

### 7. Biggest technical and business challenges

**Technical.** (1) The patch treadmill: Chrome releases every two weeks and weekly security updates, so about 26 rebases and 52 security windows a year [Estimate]. (2) Google-controlled dependencies: Web Store access, Safe Browsing's non-commercial license, Widevine, API keys, Google sign-in. (3) Building account separation cleanly. (4) Sync that never loses data. (5) Web compatibility and bot detection that treats unknown browsers as suspicious (Ladybird users report this). **Business.** (1) Getting people to switch when 54% are not considering it. (2) Conversion and acquisition cost, which no source measured. (3) Edge, Chrome and Dia copying the idea. (4) Keeping AI costs below revenue. (5) A runway long enough for a permanent security bill.

### 8. Decisions needed before hiring developers

| Decision | Recommendation | How to confirm |
|---|---|---|
| Engine | Chromium, thin patch layer | Spike on patch size and upgrade time |
| Platforms | Windows and macOS first | Target-user device survey |
| iOS stance | Assume WebKit through 2027; no engine route | Revisit after the UK regulator and EU enforcement news |
| Extension promise | Web Store-compatible MV3 plus native blocking; no uBlock Origin promise | Install test; counsel reads store terms |
| Trust model | Local-first; client-side encrypted sync; no server-readable data; recovery phrase; no email required | Counsel and security review |
| Security budget and owner | A named product-security lead; on-call; 1-3 day SLA; CRA incident owner | Budget the permanent cost |
| Google talks | Start Safe Browsing or Web Risk, Web Store and sign-in checks now; apply for Widevine only if needed | Written answers |
| Business model | Free core, paid individual plan, later team tier, no ads | Phase 0 price tests |
| AI stance | Off by default; none in MVP | Revisit after Phase 0 |
| Open-source stance | Decide; a source-available or sunset-release promise blunts the Arc and Orion trust problem | Counsel on licenses |
| Legal counsel | Privacy and IP counsel engaged; security assessor identified | Scoping calls |
| Stage gate | Written go and no-go criteria (Section 4.4) | Founder sign-off |

### 9. A realistic phased roadmap

| Phase | Timing [Estimate] | Goal | Key outputs | Stop or continue |
|---|---|---|---|---|
| **0. Validate** | Months 0-3 | Prove demand and de-risk | 30-50 interviews; prototype; price tests; four technical spikes; counsel engaged | Continue only if target users pay and spikes pass |
| **1. Build the MVP** | Months 3-12 | Private paid beta on Windows and macOS | Tier 1 features; penetration test; privacy documents; GPC signal | Continue if retention and conversion meet thresholds |
| **2. Public beta** | Months 12-18 | Prove it is safe and sticky | Encrypted sync; export and delete; patch SLA proven over a year | Continue if paying users grow |
| **3. Version 1.0 and team tier** | Months 18-30 | Revenue growth | Optional AI panel; link routing; team features; Android companion | Evaluate enterprise and agent features only with evidence |
| **4. Options** | After month 30 | Expand carefully | Guarded agents, other platforms, integrations | Only with proven demand and a safety case |

### 10. Immediate next steps

1. **Decide the stage-gate criteria in writing** (what counts as "enough demand" and "enough willingness to pay").
2. **Recruit 30-50 target users** and interview them about their last week of tabs, accounts and lost pages. Give them a prototype or watch them use Wavebox, Dia, Edge Workspaces and Chrome profiles.
3. **Hire a senior Chromium engineer on a short contract** to run four spikes: Google sign-in in a fork, Web Store installation, per-workspace account separation, and an end-to-end update with a practice security patch.
4. **Engage privacy and IP counsel** for scoping calls (telemetry, consent, the Google dependencies, licensing and brand clearance).
5. **Ask Google in writing** about commercial use of bad-site warnings (Web Risk) and Web Store access for a non-Chrome Chromium browser.
6. **Close the research gaps that matter most** (Part 12): hands-on competitor testing, user voices from Reddit and app stores, the Google renewal news for Mozilla and Opera, and the full text of the antitrust final judgment.
7. **Build a simple model** of runway, team size and the payer table in Part 8, then fix a go or no-go date.
8. **Write the trust promises** (no sponsored content, AI off by default, data export, what happens if the company closes).

**Bottom line.** The research changed the question. It is no longer "what features should a new browser have?" but "which one job can we do better than free defaults, and which outside dependencies (Google, Apple, search deals, AI vendors) can we afford to rely on?" The answer the evidence supports is a small, trustworthy work tool on a borrowed engine, funded by the people who use it. Every part of that answer is cheap to test before it is expensive to build.

---

## Part 12. Research limitations and open questions

**Method limits shared by all researchers.** Reddit was unreachable, so there are no Reddit quotes. User voice comes mostly from Hacker News (a technical, AI-skeptical crowd), Product Hunt, forums seen through search summaries, and press. Every researcher exhausted their search budget, so many claims are marked search-snippet only. Several surveys come from browser sellers (Opera, Shift) and measure stated intent, not behavior. StatCounter is noisy. User counts are company claims. Most performance numbers are vendor tests. **There is no retention, conversion or customer-acquisition data for any browser, no market-size report, and no total cost-to-build figure.** Nothing in this report was verified by the report writer against live sources; it relies on the notes.

### 12.1 What was not verified, and what to check next

| Area | Not verified | Next step |
|---|---|---|
| User voice | Reddit, Trustpilot, app-store review text, systematic Product Hunt and Hacker News coverage | Collect and code 200+ reviews and threads for the target segment |
| Competitor features | Chrome tab groups and security features; Edge vertical tabs, sleeping tabs, sync, Add-ons store; Safari sync and extension market; Opera tab features and complaints; Brave vertical tabs, Leo price; Firefox Sync and customization; Dia and Comet usage | Hands-on testing in a fixed checklist |
| Performance | Independent 2026 speed and battery tests across browsers | Run your own tests on target hardware |
| Market size | Any TAM; segment sizes for developers, researchers, students, older adults | Bottom-up estimate from interviews and Wavebox- or Polypane-type benchmarks |
| Money and cost | Total build and run cost; Web Risk pricing; sync hosting; code signing and store fees; legal and audit costs; customer acquisition cost; free-to-paid conversion | Obtain quotes; run pilots |
| Google deals | Whether Mozilla's (due 2026-12-01) and Opera's agreements were renewed and on what terms; the final-judgment text itself (only the opinion and the DOJ's summary were read); the appeal outcome | Read the judgment; watch Mozilla and Opera filings |
| Law | GDPR articles and enforcement; UK DMCC; Brazil LGPD; other US state laws; COPPA dates; DPDP phasing; AB 566 safe harbor; CRA Class I conformity route; NIS2; EAA scope, ADA, Section 508; export controls; codec and license details; passkey obligations; Chrome Web Store, Widevine and Safe Browsing commercial terms | Privacy, IP and security counsel (Part 10) |
| AI | Gartner's report (paywalled); real-world attack rates; Firefox AI Window and iOS 27 Safari availability; Fellou and Genspark | Follow-up research |
| Technical | HTTP/3 data; WKWebView; Gecko and WebKit embedding options; Servo's exact version; real Chromium-fork cost | Engineering spikes |

### 12.2 Conflicts found, and which version is better supported

| Conflict | Better-supported version and why |
|---|---|
| **Can Google still pay for default search placement after the remedies?** PPC Land says Google "cannot pay" browsers to set Google as default; the California Lawyers Association, Techdirt and a Reason summary say payments remain | **Payments remain allowed; exclusivity and revenue-share conditions longer than one year are banned.** The notes quote the opinion itself ("Google will not be barred from making payments") and the DOJ's cross-appeal exists precisely to win a payment ban, which only makes sense if payments are allowed. The final-judgment text was not read, so verify |
| **Arc end date.** One note found 2026-12-22 uncorroborated | **2026-12-22**: TechCrunch (2026-10-22), TidBITS (2026-10-26), 9to5Mac and Wikipedia agree |
| **OpenAI Atlas status.** A May 2026 page called it live | **Shut 2026-08-09**: TechCrunch, MacRumors and OpenAI's own help page. The May page is stale |
| **User counts.** Chrome 3.8B versus 3.62B; Firefox 200M versus 145M; Vivaldi 4M versus 2.4M; Zen "users" versus "weekly downloads"; Brave 130.77M versus 128.3M boilerplate | All are unaudited company or vendor figures. Treat as ranges: Chrome 3.6-3.8B; Firefox about 145-200M (different dates and possibly definitions); Vivaldi claimed 2.4-4M; Zen about 500K; Brave about 128-131M. Opera's 279M comes from an SEC filing and is the firmest |
| **Mozilla's dependence on Google.** Wikipedia: $585M of $680M; audited statements: $498.2M royalties | Use the audited **$498.2M royalties** and "about 86% from one customer"; the $585M likely includes other Google-linked lines |
| **Dia mid-tier price**: $10 versus $20 | **$20**; two sources, one primary-adjacent |
| **Manifest V2 end of life.** Google's page versus press describing Chrome 150-151 steps | Use Google's timeline (store removal 2026-08-31); press adds detail that cannot be fully reconciled |
| **Chrome zero-day counts.** "Seventh" but six listed | 6-7 through 2026-09-09; eight in 2025 |
| **Ladybird alpha.** Search summaries said not shipped | **Shipped 2026-11-23** per the site fetched directly |
| **Chromium release cadence.** Wikipedia says six to seven weeks | Chrome's own blog: two weeks since Chrome 153 (2026-09-08) |
| **Edge and Firefox vertical tabs first shipped.** Sources differ | Firefox 136 (2025-03-05) is documented by two outlets; Edge's date is unresolved |
| **India DPDP phasing; AB 566 safe harbor; Amazon v. Perplexity appeal description** | Unresolved; counsel must check primary texts |

**Open questions that decide the plan.** Will target users pay? Does Google sign-in work in a Chromium fork? Will Web Store access hold? Can account separation be built cleanly? Will incumbents close the gap first? These are the Phase 0 questions.

---

## Part 13. Glossary

*Definitions are plain-English teaching aids, not claims from the research.*

| Term | Plain meaning |
|---|---|
| **Address bar / omnibox** | The box at the top for web addresses and searches |
| **Agentic AI** | AI that clicks and types on websites for you |
| **API key** | A password-like code that lets software use a company's service |
| **Blink** | Google's rendering engine, used in Chromium |
| **Browser engine** | The part that turns page code into what you see |
| **CDN** | A network of servers that delivers files quickly, such as browser updates |
| **Chromium** | The open-source project behind Chrome, Edge, Brave and others |
| **Chrome Web Store** | Google's store for browser add-ons |
| **Composite / paint / layout** | The last steps of drawing a page: place boxes, draw them, combine layers on the graphics chip |
| **Cookie (third-party)** | A small file a site saves in your browser; third-party ones come from other sites and can track you |
| **CRA** | The EU Cyber Resilience Act, which sets security and reporting duties for digital products |
| **DMA** | The EU Digital Markets Act, which limits large "gatekeeper" companies |
| **DNS** | The internet's phone book that turns names into numeric addresses |
| **DOM** | A tree of the parts of a web page that code can change |
| **DRM / Widevine** | Copy protection for paid video; Widevine is Google's, and needs a license |
| **E2EE** | End-to-end encryption: only your devices hold the key |
| **Electron / CEF** | Kits for building apps that contain Chromium |
| **Extension** | An add-on that changes what a browser does |
| **Extended Stable** | A slower Chrome release track, every eight weeks |
| **Fingerprinting** | Identifying you from your device's details without cookies |
| **Fork** | A copy of open-source code that you then change on your own |
| **Gecko** | Mozilla's engine, used in Firefox |
| **GPC (Global Privacy Control)** | A browser signal telling sites you opt out of data sale or sharing |
| **GDPR / ePrivacy** | EU rules on personal data and on reading or writing data on your device |
| **JavaScript engine** | The part that runs a page's programs (V8, SpiderMonkey, JavaScriptCore) |
| **Jank** | Visible stutter when a page cannot draw smoothly |
| **Manifest V2 / V3** | Two rule sets for browser extensions; V3 limits some ad-blocker methods |
| **MAU / DAU** | Monthly or daily active users |
| **Memory Saver / sleeping tabs** | Features that pause idle tabs to free memory |
| **Novelty tax** | The Browser Company's term for the learning effort a new interface demands |
| **OOPS** | An opt-out preference signal; California's AB 566 requires browsers to offer one |
| **Patch / rebase** | A security or feature fix; re-applying your changes on top of a new Chromium version |
| **Prompt injection** | Hidden text on a page that tricks an AI assistant into following the attacker's instructions |
| **Renderer** | A sandboxed process that draws a site's pages |
| **Round trip** | A message to a server and the reply |
| **Safe Browsing / Web Risk** | Google's lists of dangerous sites; Web Risk is the commercial version |
| **Sandbox** | A locked area where risky code runs with few permissions |
| **Site Isolation** | Giving each site its own sandboxed process |
| **Speedometer / JetStream** | Standard speed tests for browsers |
| **Sync** | Keeping bookmarks, tabs and passwords the same on all your devices |
| **TLS** | The secret code that makes a connection private (the lock icon) |
| **User agent** | The label a browser sends to sites to say what it is |
| **Vertical tabs** | Tabs listed down the side instead of across the top |
| **WebKit** | Apple's engine, used in Safari and all iPhone browsers |
| **WPT / Test262** | Public test suites that measure how well an engine follows web standards |
| **Workspace / profile** | A separate set of logins, tabs and settings |
| **Zero-day** | A security hole attackers use before a fix exists |
