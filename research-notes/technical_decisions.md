# Technical decisions that shape a new browser's product, cost and feasibility (for non-engineer founders)

*Research date: 2026-11-29. Source-confidence tags: **[P]** = primary/official page fetched and read; **[S]** = secondary or news page fetched and read; **[Snip]** = seen only in a web-search result summary, page not fetched (treat as lower confidence, verify before relying). "Inferences" sections are my reasoning or estimates and are labeled as such. Web-search budget ran out before every gap could be closed; gaps are listed per section.*

---

## 1. Platforms: Windows, macOS, Linux, Android, iOS (including iOS engine rules in late 2026)

### Takeaway
iOS is the hardest platform: as of late Nov 2026 every iPhone browser (Chrome, Firefox, Brave, Arc/Dia-style) is still a WebKit shell in practice, because the EU and Japan "alternative engine" exceptions exist but have cost-heavy conditions and no vendor has shipped a non-WebKit engine. Desktop and Android are far easier on Chromium; small teams are already retreating from multi-OS scope (Kagi dropped Orion for Windows/Linux in Oct 2026).

### Cited Findings

**iOS: the baseline rule**
- Apple App Review Guideline 2.5.6: "Apps that browse the web must use the appropriate WebKit framework and WebKit JavaScript. You may apply for an entitlement to use an alternative web browser engine in your app," with pointers to EU and Japan entitlement pages. [P] [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Practical meaning: "Apple requires all browsers on iOS to use WebKit," so Chrome and Firefox on iPhone are "effectively reskinned Safari" (MacRumors' wording, 17 Jun 2026). [S] [MacRumors](https://macrumors.com/2026/06/17/webkit-rule-costs-ios-users-browser-performance)

**iOS: EU (Digital Markets Act) entitlement**
- Two entitlements: Web Browser Engine Entitlement (dedicated browser; must hold the default-browser entitlement) and Embedded Browser Engine Entitlement (in-app browsing; must NOT hold default-browser entitlement). Available to EU users on iOS 17.4 / iPadOS 18 minimum. [P] [Apple EU page](https://developer.apple.com/support/alternative-browser-engines/)
- Conditions: app "distributed solely on iOS and/or iPadOS in the European Union"; at least 90% of Web Platform Tests (relative to the best browser on wpt.fyi) and 80% of Test262, including with JIT unavailable (e.g., Lockdown Mode); memory-safe languages (or memory-safety features) for all code that processes web content; process separation and validated IPC; published vulnerability-disclosure policy and a public fixed-vulnerability list; CA/Browser Forum participation if the engine uses its own root store; block third-party cookies by default; partition storage per top-level site; Web entitlement may not sync state (even cookies) with any other app without explicit permission. [P] [Apple EU page](https://developer.apple.com/support/alternative-browser-engines/)
- Vulnerability SLAs: actively exploited bugs mitigated "in a timely manner (e.g., 30 days for the simplest classes)"; most reported bugs "should be resolved in 30 days"; embedded-engine updates must ship in an app update within 15 calendar days of the engine release. Security fixes must be prioritised "over new feature development." [P] [Apple EU page](https://developer.apple.com/support/alternative-browser-engines/)
- Status Nov 2026: Open Web Advocacy (OWA), 23 Nov 2026: "not a single browser vendor has been able to upgrade its existing EU users from Apple's WebKit engine to its own," blaming "Apple's technical and legal barriers"; a coalition (Mozilla, Vivaldi, Shopify, Y Combinator, EDRi and others, claimed to represent 45,000-55,000 EU businesses) asked the Commission to "immediately launch formal enforcement proceedings against Apple." Signature collection closes 3 Dec 2026. [S, advocacy group, not neutral] [OWA letter post](https://open-web-advocacy.org/blog/europe-rallies-for-a-free-and-competitive-web-on-ios/)
- OWA's blog index lists a 27 Nov 2026 post saying the European Commission acknowledged OWA's letter, called browsers "effectively the entry point to the web," and declared browser competition a DMA priority (post page itself not fetched; summary from index). [S/Snip] [OWA blog index](https://open-web-advocacy.org/blog/)
- Microsoft Edge team's Blink-on-iOS research prototype (built with Apple's BrowserEngineKit; published 15 Jun 2026 by Kyle Pflug) scored 49.27 vs Safari 38.3 on Speedometer 3.1 (about 28.6% higher), JetStream 3 +13.1%, MotionMark +2.1% on iOS 26.5.1; described as preliminary, not a product. MacRumors: more than two years after DMA, no browser maker has shipped an alternative engine on iOS; reasons cited are technical barriers and a requirement to publish such a browser as a separate app. [S] [MacRumors](https://macrumors.com/2026/06/17/webkit-rule-costs-ios-users-browser-performance)
- Ladybird passed 90% of WPT on 5 Oct 2025 (Andreas Kling on X); Kling said 90% is Apple's arbitrary threshold, other requirements apply, and speculated recognition might apply only to EU-only app variants. [S] [Gigazine, 7 Oct 2025](https://gigazine.net/gsc_news/en/20251007-ladybird-apple-alternative-browser-engines)
- Brave reported EU daily iOS installs rose 50% after the iOS 17.4 browser choice screen. [P] [Brave blog, 1 Oct 2025](https://brave.com/blog/100m-mau/)

**iOS: Japan (Mobile Software Competition Act)**
- Apple's Japan page: from iOS 26.2, non-WebKit engines allowed in two app types for users in Japan: dedicated browser apps (need default-browser entitlement) and apps from a "browser engine steward" providing in-app browsing. A steward has "primary responsibility" for a distinct engine, with operational control of vulnerability response, and an engine maintained by a different entity than any other engine with materially distinct architecture. Distribution must be "iOS only, in Japan." Same 90% WPT / 80% Test262 thresholds; adds Pointer Authentication Codes and Memory Integrity Enforcement (MIE) mitigation requirements. [P] [Apple Japan page](https://developer.apple.com/support/alternative-browser-engines-jp)
- MJT blog confirms Apple's announcement date context (6 Jan 2026 post on iOS 26.2); a commenter said they had "yet to see any alternative browser engines" in practice. The page does not state the MSCA enforcement date. [S] [mjtsai.com](https://mjtsai.com/blog/2026/01/06/ios-26-2-alternative-browser-engines-in-japan/)
- OWA (6 Jan 2026 headline): Apple may require vendors to build a new browser and lose all existing Japanese users, as in the EU (post not fetched; headline from index). [Snip] [OWA blog index](https://open-web-advocacy.org/blog/)
- OWA's "2025 in review" headline claims Apple is "barred from blocking third-party browser engines in 28 countries" (EU member states counted individually is my guess; not verified). [Snip] [OWA blog index](https://open-web-advocacy.org/blog/)

**iOS: UK**
- The UK CMA designated Apple and Google with Strategic Market Status in mobile platforms (22 Oct 2025, 5 years); the designation covers mobile browsers and browser engines. As of the page's 20 Oct 2026 update the CMA says it expects to progress work on Apple browsers, specifically "removal of the WebKit restriction," with no browser consultation, call for evidence or conduct requirement published. Apple/Google commitments (app review, ranking, data use, interoperability) were published 1 Apr 2026; steering and NFC consultations ran Jun-Oct 2026. [P] [CMA mobile programme page](https://www.gov.uk/guidance/the-cmas-programme-of-work-across-mobile-platforms)
- OWA and 17 other organisations (including Mozilla and Vivaldi) sent an open letter on 27 May 2026 urging effective DMCCA enforcement; OWA called Apple's UK commitments too weak (Feb and Mar 2026). [Snip] [OWA blog index](https://open-web-advocacy.org/blog/)

**iOS: what a third-party browser really is today**
- Same WebKit engine as Safari, wrapped with the app's own UI, sync, ad/tracker blocking and features. Safari-style extensions: WebKit 18.4 (iOS/iPadOS 18.4, macOS 15.4) added `WKWebExtension`, `WKWebExtensionContext`, `WKWebExtensionController` so WebKit-based browsers can integrate web extensions. [P] [WebKit blog, Safari 18.4](https://webkit.org/blog/16574/webkit-features-in-safari-18-4/)
- Orion (Kagi) says it ported the WebExtensions API to WebKit and runs Chrome and Firefox extensions, "about 70%" of WebExtensions APIs on macOS; iOS support is for selected extensions. [Snip] [Orion macOS extensions help](https://help.kagi.com/orion/browser-extensions/macos-extensions.html), [Orion site](https://kagi.com/orion/)
- Brave on iOS: Sync v2 supports most data types (bookmarks, history, passwords, open tabs); Safe Browsing requests on iOS are proxied by Apple so Apple, Google or Tencent may see IP addresses. [P] [Brave Sync v2 wiki](https://github.com/brave/brave-browser/wiki/Brave-Sync-v2); [Snip] [Brave support: Safe Browsing](https://support.brave.app/hc/articles/15222663599629-Safe-Browsing-in-Brave)

**Android**
- Chrome for Android (phones) has no extension support as of mid-2026 per one guide; Google's experimental "desktop Android" build installs extensions but is rudimentary. Android Authority/Android Central (3 Apr 2025): extensions work via dragging .crx files, no settings page, no toolbar button, no Android Web Store; likely aimed at Chromebook/large-screen devices, "probably won't" reach regular phones; Google has "deliberately avoided" extensions on Android unlike Firefox and Edge. [S] [Android Central, 3 Apr 2025](https://www.androidcentral.com/apps-software/chrome-for-android-is-getting-extensions-but-not-like-youd-expect); [Snip] [Extension Booster guide, mid-2026](https://extensionbooster.net/blog/chrome-extensions-android-2026-what-works-guide/)
- Firefox for Android supports "a subset of the WebExtensions APIs available to the desktop version." Unsupported: bookmarks, history, sessions, windows, omnibox, commands, sidebar, devtools panels, native messaging, managed storage; sync storage does not sync to a Mozilla account on Android; Android can kill extension processes. (Page last updated 17 Jan 2024.) [P] [MDN/Extension Workshop](https://extensionworkshop.com/documentation/develop/differences-between-desktop-and-android-extensions/)
- Chromium forks with Android extensions: Vivaldi (installs desktop Chrome Web Store extensions on Android; AdGuard blog), Quetta, Helium (shipped MV2 extension support on Android, reported 1 Jun 2026); Kiwi Browser shut down in 2025. [Snip] [AdGuard on Vivaldi Android](https://adguard.com/en/blog/vivaldi-adguard-extension-android.html); [S] [PiunikaWeb, 12 Jun 2026](https://piunikaweb.com/2026/06/12/chrome-ublock-origin-mv2-brave-firefox-ad-blocker-alternatives/)
- Brave on Android uses the OS-provided Safe Browsing (requests go direct, not through Brave's proxy). [Snip] [Brave support: Safe Browsing](https://support.brave.app/hc/articles/15222663599629-Safe-Browsing-in-Brave)
- Chromium site isolation is partial on Android (about 3-5% overhead for logged-in sites at Chrome 77; not supported on devices with under 2 GB RAM or in WebView). [P] [Chromium site isolation](https://www.chromium.org/Home/chromium-security/site-isolation/)

**Desktop (Windows/macOS/Linux): what small teams actually ship**
- Dia: macOS and Windows. [P] [diabrowser.com](https://www.diabrowser.com/)
- Orion (WebKit): macOS and iPhone/iPad. Kagi pulled it from Windows (cancelled) and Linux (beta stopped updating 2 Oct 2026) because the team is "far too few to cover three versions"; porting WebKit to Windows/Linux added maintenance burden; Kagi is seeking foundations to adopt the code (Digital Trends, 5 Oct 2026). [S] [Digital Trends](https://digitaltrends.com/computing/kagi-is-pulling-orion-from-windows-and-linux-leaving-its-cross-browser-extension-dream-behind/)
- Ladybird alpha (macOS and Linux) released 23 Nov 2026; Windows "planned for a later stage"; mobile "not a current focus." [P] [Ladybird site](https://ladybird.org/), [Ladybird newsletter archive](https://buttondown.com/ladybird/archive/)
- Zen (Firefox fork) is described as desktop-only by choice (small team). [Snip] [LinuxCompatible via search](https://www.linuxcompatible.org/story/zen-browser-1242b-drops-as-its-most-complete-release-yet/)
- Chromium's own updater (open-source Omaha replacement) supports Windows, macOS and Linux. [P] [Chromium updater design doc](https://chromium.googlesource.com/chromium/src.git/+/HEAD/docs/updater/design_doc.md)

### Inferences (mine, labeled)
- **Product implication:** a "full browser" on iPhone in 2026 means: WebKit engine, your own UI/sync/AI/tab features around it, and Safari Web Extension-style extensions only. Differentiation lives in the shell, not the engine. Do not promise Chrome-engine behavior, Chrome extensions parity, or desktop-class ad blocking on iOS.
- The EU/Japan engine route would force (a) a separate EU-only/Japan-only app (OWA, MacRumors), (b) meeting WPT 90%/Test262 80% with an engine you must build or port, (c) a 15-30 day security SLA owned by you. Realistic only for engine vendors (Google, Mozilla, Microsoft, maybe Ladybird); not for a startup building on top of an engine. **Recommendation framing:** assume WebKit on iOS through at least 2027 unless the Commission opens proceedings and Apple's conditions change; revisit after the CMA browser work.
- Android is the cheapest mobile platform to ship a Chromium-based product (Chromium for Android exists; extension support is the differentiator because Chrome itself lacks it). Firefox/Gecko on Android gives extensions but a reduced API set.
- Desktop order of difficulty (my judgement, not sourced): macOS and Windows first for revenue and users; Linux is a small user share and an extra QA/packaging burden, as Kagi's retreat suggests. Founders should decide platform sequencing; engineers should size it per platform.
- **Who decides:** Founders: which platforms/order, willingness to ship iOS as a WebKit shell, EU/Japan iOS strategy (almost certainly "no"). Engineers: per-platform feasibility, Android Chromium vs Gecko, WebKit extension API use.

### Gaps
- Exact Japan MSCA effective date: not found in fetched pages (Apple page only says iOS 26.2+). The brief says Dec 2025; not independently confirmed here.
- Whether any browser has shipped under the Japan entitlement: no evidence found either way (OWA/MacRumors speak to the EU only).
- Whether Mozilla's Gecko has an entitlement or iOS plans: no 2026 source found (only 2024 coverage of Mozilla's criticism of the EU rules).
- Current Android Gecko (GeckoView) embedding terms/health: not researched.
- Google Play policies affecting browsers (default-browser/choice screens, WebView policies): not researched.
- Firefox for Android's exact current extension scope on AMO (page content for the install guide failed to load).

---

## 2. Extension compatibility: Chrome Web Store, Manifest V3 vs V2, Firefox add-ons, Safari extensions, strategy options

### Takeaway
Manifest V2 is dead in Chrome (final removal from the Web Store on 31 Aug 2026), so full uBlock Origin now survives only in Firefox and in a few Chromium forks that host or patch MV2 themselves (Brave, Opera "for now", Helium); Brave's own commitment is "as long as we're able." For a new browser the extension decision is really a decision about how much of Chrome Web Store compatibility to claim and whether to take on MV2 maintenance.

### Cited Findings
- Chrome's official MV2 timeline: Web Store stopped new MV2 listings in 2022; stable disabled installed MV2 from Oct 2024; MV2 disabled by default on all channels 31 Mar 2025; Chrome 138 was the last version supporting MV2 (via enterprise policy); Chrome 139 removed the policy so MV2 extensions stop working for all users; on **31 Aug 2026** "All remaining Manifest V2 extensions have been removed from the Chrome Web Store" (installed copies on Chrome 138 or earlier can no longer update or reinstall). [P] [Chrome MV2 deprecation timeline](https://developer.chrome.com/docs/extensions/develop/migrate/mv2-deprecation-timeline)
- Press reports of further hardening: PiunikaWeb (12 Jun 2026) says Chrome 150 "quietly removed the flags that let users keep uBlock Origin running," Chrome 151 closes remaining workarounds, leaving only enterprise deployments and DLL patching. This is more granular than Google's own page and the two are not fully reconcilable (official page says MV2 stopped for all users at Chrome 139). [S] [PiunikaWeb](https://piunikaweb.com/2026/06/12/chrome-ublock-origin-mv2-brave-firefox-ad-blocker-alternatives/)
- Edge: reported to have already begun disabling uBlock Origin (June 2026); Firefox posted on 10 Aug 2026 that "Our support for uBlock Origin isn't going anywhere" in response to Edge's moves. [S] PiunikaWeb above; [Snip] [PC Gamer](https://pcgamer.com/software/browsers/firefox-stunts-on-edge-as-microsoft-gears-up-to-neuter-adblockers-ublock-origin-isnt-going-anywhere)
- Firefox: Mozilla said (13 Mar 2024 blog, cited by PiunikaWeb) it has no plans to drop MV2; Firefox implements MV3 with its own approach so MV2-style blocking remains available. [S] PiunikaWeb above.
- Brave: as of v1.81 hosts four MV2 extensions on its own backend (AdGuard, uBlock Origin, uMatrix, NoScript), enabled at brave://settings/extensions/v2; support "for as long as we're able," best effort, may drop stale ones; other removed MV2 extensions are disabled; Brave expects to keep limited MV2 support after upstream code removal (post dated 27 Jun 2024, updated 11 Jul 2025). [P] [Brave blog](https://brave.com/blog/brave-shields-manifest-v3/)
- Brave caveat: PiunikaWeb (26 Jun 2026) found MV2 extensions missing on the latest **Beta** build (Nightly still ran them; Stable unaffected at the time), cause not confirmed. [S] [PiunikaWeb](https://piunikaweb.com/2026/06/26/latest-brave-beta-drops-support-for-manifest-v2-extensions-but-nightly-remains-unaffected/)
- Brave's built-in Shields is not an extension, so it is unaffected by MV2/MV3 rules (Brave CEO statement cited by PiunikaWeb). [S] PiunikaWeb 12 Jun 2026.
- Opera: position "unchanged" for now; will support MV2 as long as technically reasonable; its store will eventually become MV3-only (no date). Vivaldi: has its own built-in ad blocker; no MV2 policy statement in that article. Helium (Chromium fork) says it will keep MV2 working "for the foreseeable future." [S] PiunikaWeb 12 Jun 2026. One German user report claims Vivaldi 8.1 disabled uBlock Origin (unverified). [Snip] [Neowin summary result](https://www.neowin.net/news/google-chrome-is-killing-all-ublock-origin-bypasses-microsoft-edge-opera-to-follow/)
- Chrome Web Store access for forks: Vivaldi says that because it is built on Chromium you can install extensions "freely" from the Chrome Web Store (some behave differently). Brave users click "Add to Brave" on the Web Store. [Snip] [Vivaldi blog](https://vivaldi.com/blog/chrome-web-store-extensions-in-vivaldi-browser/)
- Brave runs its own component/extension update server (go-update): Google-compatible XML endpoint that handles extensions Brave controls and redirects other extension update requests to Google, letting Brave block any extension before redirect. [Snip] [brave/go-update](https://github.com/brave/go-update)
- Safari/WebKit: `WKWebExtension` APIs (iOS/macOS 18.4) let third-party WebKit browsers host web extensions; Orion claims about 70% of WebExtensions API coverage on macOS and "over 150,000" Chrome/Firefox extensions. [P] [WebKit blog](https://webkit.org/blog/16574/webkit-features-in-safari-18-4/); [Snip] [Orion macOS help](https://help.kagi.com/orion/browser-extensions/macos-extensions.html)
- Safari extension rules for App Store: guideline 4.4.2 (Safari extensions must run on the current Safari, not interfere with system/Safari UI, request only necessary site access). [P] [Apple guidelines](https://developer.apple.com/app-store/review/guidelines/)

### Inferences (mine)
- **Options for a new browser:** (A) Chromium + Chrome Web Store compatibility, MV3-only (cheapest; accept loss of full uBlock Origin; build your own native ad/tracker blocking like Brave Shields or Vivaldi, which cannot be killed by MV3). (B) Chromium + host MV2 for a short allowlist (Brave model; ongoing engineering cost each Chromium rebase because upstream deletes MV2 code; Brave says only "as long as we're able"). (C) Gecko base: full MV2/MV3 and AMO (Firefox add-on store) compatibility; smaller extension catalog and weaker Chrome Web Store parity. (D) WebKit base (Orion model): Safari + ported WebExtensions, partial API coverage, small team load.
- **Product implication:** "uBlock Origin works" is now a real differentiator but a maintenance liability. A native blocker is a safer product promise.
- **Cost/risk:** Google controls the Web Store; no published term was found barring forks from using it, but nothing guarantees access either (no contractual right found). Plan a fallback (own curated store or Firefox-style catalog) as a strategic risk.
- **Who decides:** Founders: the ad-blocking promise and whether extension compatibility is a headline feature. Engineers: how MV2 is hosted, API coverage, rebase cost.

### Gaps
- No Chrome Web Store consumer terms or developer agreement text found that explicitly permits or forbids non-Chrome Chromium browsers; only observed practice. Needs a legal read.
- No current (2026) statement from Vivaldi on MV2/uBlock Origin; Microsoft's own Edge MV2 end date not confirmed from a Microsoft source.
- Whether Brave's Beta change (June 2026) reached Stable is unresolved.
- Safari-extension distribution costs for a third-party browser app on iOS: not researched.

---

## 3. Sync infrastructure and encryption

### Takeaway
Chromium forks cannot use Google's Chrome Sync; Google cut that off in March 2021 and its own docs say Google APIs are "not intended for use in derived products." Every serious fork runs its own sync server (Brave: open-source Go server speaking Chromium's sync protocol; Vivaldi: its own servers in Iceland; Firefox: Mozilla's own account system). End-to-end encryption is feasible and already implemented in Chromium's code (custom passphrase), but you must run the servers.

### Cited Findings
- Chromium's API-keys doc: Chrome Sync API and Safe Browsing API are on the list of Google APIs needing keys; "Many of the Google APIs used by Chrome are specific to Google and not intended for use in derived products"; keys acquired for yourself may be used in distributed software but "cannot be shared with parties outside the legal entity that accepted the API ToS"; sign-in needs a restricted OAuth token, so sign-in to Chromium builds "generally fails" unless a test account is in an allowed group; some APIs have no purchasable additional quota. [P] [Chromium API keys](https://www.chromium.org/developers/how-tos/api-keys/)
- Google's 2021 cutoff (effective 15 Mar 2021): private APIs used for Google account sync (bookmarks etc.), geolocation, Click to Call, spelling, contacts and translate element were revoked for all Chromium builds, including older builds; Google's stated reason was security and that third-party browsers let users sync Chrome data unintentionally. Vivaldi and Edge unaffected because they use their own sync engines; Safe Browsing unaffected. [S] [OMG! Ubuntu, 2021](https://www.omgubuntu.co.uk/2021/01/chromium-sync-google-api-removed) (older fact, 2021)
- **Brave Sync v2:** Go server (`brave/go-sync`, MPL-2.0), wire-compatible with Chromium's `sync.proto`, pinned to Chromium 116.0.5845.183, implements Commit and GetUpdates; datastore is DynamoDB. Clients authenticate with an Ed25519 key derived (HKDF-SHA512) from a 32-byte seed encoded as a BIP39 phrase; no sign-in required. Data encrypted client-side using Chromium's custom-passphrase feature with the passphrase forced to the seed phrase, stretched with scrypt (N=2^13, r=8, p=11) into an AES128-CTR-HMAC key. Server sees device name/type, opaque item IDs, versions and timestamps, not payloads. iOS support partial. Recovery path not described. [P] [Brave Sync v2 wiki](https://github.com/brave/brave-browser/wiki/Brave-Sync-v2), [P] [brave/go-sync README](https://github.com/brave/go-sync)
- **Vivaldi Sync:** uses Chromium's sync engine with a separate encryption password never sent to the server; encryption mandatory; servers in Iceland; a backup encryption key is the recovery option; resetting loses remote data. Vivaldi's own incident post noted Chromium's sync engine does not encrypt browsing history by default. [Snip] [Vivaldi encryption blog](https://vivaldi.com/blog/encryption-keys-and-usability-in-vivaldi-and-other-browsers/), [Vivaldi sync privacy](https://vivaldi.com/privacy/sync)
- **Firefox Sync (2018 design):** Firefox Account passphrase never leaves the device; PBKDF2 (1000 rounds, to be increased) derives an auth token and an encryption key; server stores scrypt hash of the token; a client-generated data-encryption key is wrapped by the derived key; data encrypted AES-256-CBC with HMAC; password change re-wraps the key without re-encrypting data. [P] [Mozilla Hacks, Nov 2018](https://hacks.mozilla.org/2018/11/firefox-sync-privacy/) (older design; Mozilla may have changed details since)
- **Chrome Sync (Google's own):** data always encrypted in transit/at rest; optional passphrase means Google cannot read synced data; without a passphrase, saved history may be added to Web & App Activity and used to personalize Google products; with a passphrase some items (Google Wallet payment methods/addresses) are not covered and passwords.google.com access is lost. [P] [Google Chrome Help](https://support.google.com/chrome/answer/165139)

### Inferences (mine)
- **Product implication:** "Sign in with Google and your bookmarks follow you from Chrome" is not available to a fork. Import-from-Chrome (one-time) is the migration story; ongoing cross-browser sync is not.
- **Options:** (1) Reuse Chromium's sync client + run a Brave-style open-source server (go-sync is MPL-2.0 so its server code is reusable; check license terms with counsel) - lowest engineering effort; ties you to Chromium's sync protocol versions (Brave pins an old Chromium proto). (2) Build your own sync service/protocol (needed on a WebKit/Gecko/custom engine; Firefox uses Mozilla's own) - highest control, highest cost. (3) Skip sync at launch (Zen-style) - cheapest but users churn when they have multiple devices.
- **Cost drivers (qualitative; no vendor cost figures found):** storage per user (bookmarks, passwords, history, tabs) is small, so the cost is mostly engineering/on-call, database ops (DynamoDB-style), abuse prevention, account system, and support for lost-key recovery. E2EE means you cannot reset a forgotten passphrase for users; that is a support and trust trade-off.
- **Who decides:** Founders: trust model (E2EE mandatory vs optional), account requirement (anonymous seed vs email sign-in), "no recovery" policy, whether sync is free or a paid feature. Engineers: protocol choice, server stack, key-management details.

### Gaps
- No published sync operating costs from Brave/Vivaldi/Mozilla.
- No current Google statement beyond the 2021 cutoff on whether any non-Chrome browser can negotiate Chrome Sync access (assume no).
- Vivaldi's cryptographic scheme details not found.
- Whether Mozilla changed Firefox Sync crypto since 2018 not checked.

---

## 4. Security and sandboxing: multi-process sandbox, Safe Browsing, site isolation, patch cadence, Widevine DRM

### Takeaway
Chromium gives you a strong sandbox and site isolation for free, but you inherit an obligation to ship every security fix fast: Chrome now releases a new major version every two weeks (since Chrome 153, 8 Sep 2026) with weekly security updates, and Google fixed 8 exploited zero-days in 2025 and 6-7 through early Sept 2026. Two Google-controlled dependencies need licenses/keys and are not guaranteed: Safe Browsing (non-commercial API terms; commercial use goes to the paid Web Risk API) and Widevine DRM (free but needs a discretionary license agreement; without it Netflix-class streaming does not work).

### Cited Findings
**Sandbox and site isolation**
- Chromium sandbox: broker (browser process) / target (renderers etc.) model at process granularity; assumes sandboxed code is malicious; Windows mechanisms include restricted token, job object, alternate desktop, integrity levels, Win32k lockdown, Code Integrity Guard, ACG, AppContainer/LPAC; renderers run at Untrusted integrity, GPU Low, browser Medium. macOS and Linux details are in separate docs (not read). Known limits: OS bugs, DLL-injecting security software, non-securable resources. [P] [Chromium sandbox design](https://chromium.googlesource.com/chromium/src/+/main/docs/design/sandbox.md)
- Site isolation (separate sandboxed process per site): default on desktop since Chrome 67 (about 10-13% more memory with many tabs at launch); Chrome 77 extended to compromised-renderer defense; Chrome 92 isolated extensions; Android partial (3-5% overhead). [P] [Chromium site isolation](https://www.chromium.org/Home/chromium-security/site-isolation/)

**Patch cadence and zero-days**
- Chrome moved from a four-week to a two-week stable cycle (announced 3 Mar 2026; first two-week milestone Chrome 153, stable 8 Sep 2026, then Chrome 154 on 22 Sep). Beta ships three weeks before each stable; Extended Stable keeps its eight-week cycle "for enterprise administrators and Chromium embedders"; weekly security updates introduced in 2023. [P] [Chrome Developers blog](https://developer.chrome.com/blog/chrome-two-week-release)
- Brave's published schedule (approximate, "subject to change"): Brave 1.95 (Chromium 153) 11 Sep 2026; 1.96 (Chromium 154) 24 Sep; 1.97 (155) 7 Oct; 1.98 (156) 22 Oct; 1.99 (157) 5 Nov; 1.100 (158) 17 Nov; minor Chromium/security releases about weekly; Release channel ships within about 24 hours of a new Chromium release; "We always want to be on the same Chromium version as Chrome." Chromium releases Tuesdays, Brave usually Wednesday-Friday; building a release candidate can take a full day. [P] [Brave release schedule wiki](https://github.com/brave/brave-browser/wiki/Brave-Release-Schedule)
- Zero-days: BleepingComputer (9 Sep 2026) calls CVE-2026-87491 (V8 out-of-bounds write, fixed in Chrome 153.0.8010.36/37) the "seventh" exploited Chrome zero-day of 2026 but lists only six CVEs (CVE-2026-2441 CSS font feature values, mid-Feb; -3909 Skia and -3910 V8, March; -5281 Dawn, April; -85046 V8, early Sept; plus the new one); notes Google fixed eight exploited zero-days in 2025. Components hit include V8, Skia, Dawn (all inside Chromium, so all forks are exposed). [S] [BleepingComputer](https://www.bleepingcomputer.com/news/security/google-patches-seventh-chrome-zero-day-exploited-in-attacks-this-year/)
- Apple's iOS engine entitlement requires fixing exploited vulnerabilities in about 30 days and shipping embedded-engine updates within 15 days (see section 1). [P] [Apple EU page](https://developer.apple.com/support/alternative-browser-engines/)

**Safe Browsing**
- Google's Safe Browsing page: "The Safe Browsing API is for non-commercial use only"; for "sale or revenue-generating purposes" use the Web Risk API. [P] [Safe Browsing home](https://developers.google.com/safe-browsing/)
- Safe Browsing API terms: "you may not use the Safe Browsing API for commercial purposes" without a separate agreement; you must give attribution/notice that accuracy cannot be guaranteed; cannot warn about a URL unless the app received updated Google data within the past 30 minutes; Google may use submitted URLs and share them; Google APIs Terms of Service apply. [P] [Safe Browsing terms](https://developers.google.com/safe-browsing/terms)
- Chromium has no API key by default; Brave reports vanilla Chromium's Safe Browsing Update API returns HTTP 400 without a key. Brave routes desktop Safe Browsing list updates through a Brave-operated proxy so Google does not see user IPs, and says it disables Chromium's client-side phishing detection. [Snip] [Brave support: Safe Browsing](https://support.brave.app/hc/articles/15222663599629-Safe-Browsing-in-Brave), [Chromium API keys](https://www.chromium.org/developers/how-tos/api-keys/)
- Web Risk pricing could not be retrieved (page did not render).

**Widevine DRM**
- Google: "A license agreement is required for the use of Widevine products or services"; Widevine "does not assess any fee"; supported browsers include Chrome, Chromium, CEF/Electron, Firefox, Edge, Opera (Safari not on desktop); client devices never contact the license service directly, requests go through a partner HTTPS proxy. [P] [Widevine overview](https://developers.google.com/widevine/drm/overview)
- Anecdotal evidence of difficulty: a solo browser developer (Metastream, Electron) waited four months and was refused; Brave faced 2017 delays; Zen Browser (July 2026 GitHub discussion post, user-authored) says it "currently lacks" DRM streaming and is waiting for "license approval from Google." [Snip] [OSNews, 2019](https://www.osnews.com/story/129731/i-tried-creating-a-web-browser-and-google-blocked-me/); [S] [Zen GitHub discussion](https://github.com/zen-browser/desktop/discussions/14536)
- The Register (2019): Netflix complained about a missing WidevineCdm component for Linux Vivaldi users. [S] [The Register, 19 Dec 2019](https://www.theregister.com/2019/12/19/vivaldi_user_agent/) (older fact)

**Password/cookie storage security (see also section 6)**
- Chrome's App-Bound Encryption (Chrome 127, July 2024) binds decryption to the Chrome process via a SYSTEM service; infostealers (Lumma, StealC/Vidar, MetaStealer, XenoStealer, Phemedrone) bypassed it within weeks. [S] [Elastic Security Labs, 28 Oct 2024](https://www.elastic.co/security-labs/katz-and-mouse-game) (older fact)

### Inferences (mine)
- **What a small team must do:** (1) Subscribe to Chrome Releases blog and Chromium security bug notifications; (2) automate rebase onto each Chromium stable and security point release; (3) ship to users within roughly 1-3 days of Chrome (Brave's practice per its schedule) - aim for this as an internal SLA; (4) keep a patch queue small to minimize rebase conflicts; (5) own a signed, fast auto-update channel (section 5). This is a permanent on-call function, not a one-time project.
- **Cadence math (my arithmetic from the sourced schedule):** two-week majors plus weekly security releases means 26 major rebases and about 52 security-update windows a year.
- **Safe Browsing is a business risk:** Safe Browsing API is licensed non-commercial; a commercial browser should plan on (a) a Web Risk contract (priced per call; pricing not retrieved), (b) a proxy architecture like Brave's for privacy, or (c) an alternative feed (e.g., partner or self-built blocklists). Ask counsel and Google sales early; do not assume the free API is permitted for a commercial product.
- **Widevine is a launch dependency:** apply early; plan for weeks to months and a possible refusal. Without it, Netflix/Disney+/Prime Video do not play; product impact is large for consumer browsers, smaller for work-focused or AI-agent browsers.
- **Who decides:** Founders: accept the permanent security-update obligation; budget for Web Risk/Widevine relationships; risk appetite on DRM. Engineers: sandbox hardening, patch pipeline, key management. Legal: Safe Browsing/Widevine agreements.

### Gaps
- Web Risk per-call pricing and any browser-specific terms.
- Widevine security levels (L1 vs L3) and what resolution tiers a software-only desktop browser gets; no source fetched.
- macOS/Linux sandbox specifics (separate Chromium docs not read).
- Whether the Chrome two-week cycle changes Extended Stable/embedder guidance in practice (Google says it is "adapting these channels").
- Counts of zero-days disagree inside one BleepingComputer article (says seventh, lists six); treat as 6-7 through 9 Sep 2026; no data for Sept-Nov 2026.

---

## 5. Updates and maintenance: auto-update, Chromium rebase burden, real-world team sizes/costs, time to ship

### Takeaway
Auto-update is solved by open-source components (Chromium Updater/Omaha, Sparkle on macOS), but the rebase treadmill is the real cost: independent Chromium forks employ tens to hundreds of engineers (Vivaldi about 60 staff, Brave an estimated 340-357), while a small-team alternative is to be a thin skin or a non-Chromium project funded by donations (Ladybird, Zen) or sold to a larger company (The Browser Company, $610M).

### Cited Findings
**Update infrastructure**
- Chromium Updater is "an open-source drop-in replacement for Google Update/Omaha" for Windows, macOS and Linux; polls an Omaha-protocol server; "can be customized by 3rd party embedders for updating non-Google client software"; sends telemetry (actives, install/update outcomes, error codes) to the server. [P] [Chromium updater design doc](https://chromium.googlesource.com/chromium/src.git/+/HEAD/docs/updater/design_doc.md)
- Brave's stack (older wiki/slide material, possibly outdated): Omaha client on Windows, Sparkle on macOS, package manager on Linux; a Go component-update server (MongoDB + S3 per wiki) that also redirects to Google for components it does not handle; Omaha repo forked at `brave/omaha`. [Snip] [Brave Omaha wiki](https://github.com/brave/brave-browser/wiki/Brave-omaha), [brave/go-update](https://github.com/brave/go-update)

**Release rhythm** - see section 4 (Chrome two-week cycle; Brave ships within about 1-3 days).

**Teams, funding, scale**
- Brave: 101 million MAU and 42 million DAU at 30 Sep 2025 (Brave blog); about 340-357 employees (third-party estimates, not company-confirmed); Sacra estimates $100M annualized revenue in March 2025 (estimate, not audited); revenue from Brave Ads, Search API, Premium (Leo, Talk, VPN with nearly 100,000 subscribers) and Search. [P] [Brave blog](https://brave.com/blog/100m-mau/); [Snip] [Sacra](https://sacra.com/c/brave/), [Dealroom](https://dealroom.co/companies/brave/)
- Vivaldi: 60 employees (April 2025, Wikipedia), employee-owned, financed by founder's Vivaldi Invest AS (about 81.3% holder), will not go public or take VC; revenue from search-engine partners (DuckDuckGo, Ecosia, Qwant, Startpage, Yahoo, Yandex; Google not a partner), bookmark partners, Direct Match, Proton VPN affiliate revenue (since Mar 2025) and donations; no revenue figures disclosed. [S] [Wikipedia: Vivaldi Technologies](https://en.wikipedia.org/wiki/Vivaldi_Technologies); [P] [Vivaldi business model](https://vivaldi.com/blog/vivaldi-business-model/)
- The Browser Company (Arc, Dia): raised $128M total, last round $50M at $550M valuation (2024); Atlassian agreed to acquire for $610M cash (4 Sep 2025); Josh Miller: deal lets the company "hire and ship features faster and support multiple platforms"; Dia now on macOS and Windows. Arc entered maintenance mode (no new features) in May 2025 and the deal was reported completed on 21 Oct 2025 (both from search-result summaries, not fetched). [S] [TechCrunch, 4 Sep 2025](https://techcrunch.com/2025/09/04/atlassian-to-buy-arc-developer-the-browser-company-for-610m); [P] [Atlassian announcement](https://www.atlassian.com/blog/announcements/atlassian-acquires-the-browser-company); [Snip] [The Register on Arc, May 2025](https://www.theregister.com/2025/05/27/arc_browser_development_ends/)
- Ladybird (from-scratch engine): nonprofit (501(c)(3)), "small full-time engineering team," donation/sponsor funded (tiers $1,000-$100,000/yr), aims for 18 months of runway, no search deals or monetization; alpha for macOS/Linux released 23 Nov 2026; roadmap per a search-result summary of the site: 2027 beta, 2028 stable; initial $1M gift from GitHub co-founder Chris Wanstrath (2024). [P] [Ladybird](https://ladybird.org/), [P] [Ladybird newsletter](https://buttondown.com/ladybird/archive/); [Snip] [Unixism, 2024](https://unixism.net/2024/07/ladybird-web-browser-becomes-a-non-profit-with-1-million-from-github-founder/)
- Zen (Firefox fork): small volunteer team, funded by Patreon/Ko-fi, about 500,000 users reported June 2026; no budget disclosed. [Snip] [PiunikaWeb, Jun 2026](https://piunikaweb.com/2026/06/11/zen-indie-browser-500000-users/)
- Orion/Kagi: team "far too few" to cover three OS versions (see section 1). [S] [Digital Trends](https://digitaltrends.com/computing/kagi-is-pulling-orion-from-windows-and-linux-leaving-its-cross-browser-extension-dream-behind/)
- Mozilla: royalties $498.2M in 2024 (about 75% of total revenue by one calculation) per Mozilla Foundation's audited statements as summarized in search results; Mozilla's own blog (8 Sep 2025) says the court rejected a ban on search payments to small independent browsers and calls Gecko "the only independent browser engine left." Judge Mehta's Sept 2025 remedy lets Google keep paying for default placement but bars exclusive deals. [Snip] [Mozilla audited financials PDF](https://stateof.mozilla.org/pdf/Mozilla%20Fdn%202024%20-%20AuditedFinancials.pdf) (PDF not machine-readable in this session); [P] [Mozilla blog](https://blog.mozilla.org/en/mozilla/internet-policy/defending-an-open-web/); [Snip] [It's FOSS](https://itsfoss.com/news/mozilla-lifeline-is-safe/)

### Inferences (mine)
- **Rebase burden:** every two weeks Chromium changes code your patches touch. Brave keeps its code in a separate `brave-core` repository (referenced in its update/sync docs) that it must re-align with each Chromium release; the more of Chromium's UI/internals you modify, the more each rebase likely costs. Rule of thumb for founders: **keep the patch set small and push features into a separate layer**. (My inference; no engineering-hours figures found.)
- **Team-size sanity check:** independent, full-featured, multi-platform Chromium forks in public data run about 60 (Vivaldi, with years of history and a founder-funded balance sheet) to roughly 340+ (Brave, with about $100M revenue estimate). A team of 5-15 can credibly maintain a thin Chromium shell on 1-2 desktop platforms plus a sync/AI layer, not a deep fork with its own UI everywhere. (My estimate; flagged as such.)
- **Time to ship:** public anchors: Dia (work started 2024 per TechCrunch) was an "AI-first browser" in beta by June 2025; Ladybird, building its own engine, reached alpha only in Nov 2026 with a 2027 beta / 2028 stable roadmap (search summary). A Chromium-based first public beta in 9-15 months for a small team is plausible (my estimate; not sourced), plus ongoing rebase from day one.
- **Revenue dependence:** the most common funding for a free browser is a search/partner deal (Mozilla ~$498M royalties; Vivaldi's partners). After Mehta, deals must be non-exclusive; a new entrant without market share has limited leverage. Brave shows alternatives (ads, premium) but needed about 100M MAU scale.
- **Who decides:** Founders: build vs buy vs thin-skin, headcount, funding model. Engineers: patch architecture, update server design.

### Gaps
- No public figure for Brave/Vivaldi engineer-hours spent on rebase, or number of engineers dedicated to Chromium upgrades.
- Opera team/cost figures: fetches blocked (403); personnel expense data seen only in snippets and not reliable enough to cite.
- Arc end-of-life date: one search result claimed Arc ends 22 Dec 2026; a targeted search found no corroboration. Do not rely on it.
- Brave/Vivaldi headcount: third-party estimates only.
- Dia's engine (Chromium) not re-verified in this session.
- Code-signing, notarization and Microsoft Store/App Store costs not researched.

---

## 6. Browser data storage: profile data, local vs cloud, encryption at rest, password-manager security, privacy

### Takeaway
By default Chromium stores profile data locally and protects secrets with OS-level keys; that protects against casual file theft but not against malware running as the user, which is why infostealers routinely extract Chrome passwords and cookies even after Chrome's 2024 App-Bound Encryption. For cloud sync, whether data is end-to-end encrypted by default is a product choice that changes both user trust and your legal exposure.

### Cited Findings
- App-Bound Encryption (Chrome 127, July 2024): addresses attacks that exploit DPAPI (any process in the user's context could decrypt); encrypted data is released by a SYSTEM service only to the Chrome process. Bypasses appeared within weeks: remote debugging port (Phemedrone), reading CookieMonster memory (StealC/Vidar, Lumma, ChromeKatz), COM elevation-service calls (MetaStealer, XenoStealer); Lumma bypass confirmed against Chrome 130 (Oct 2024). Elastic notes Chrome's team anticipated bypasses and that ABE is not complete protection. [S] [Elastic Security Labs](https://www.elastic.co/security-labs/katz-and-mouse-game) (2024)
- Later: VoidStealer (first seen Dec 2025) uses a debugger technique to extract Chrome's decryption key without privilege escalation; SpyCloud says bypasses also reach macOS Keychain and Linux secret storage. [Snip] [Kaspersky](https://www.kaspersky.com/blog/chrome-application-bound-encryption-bypass-voidstealer/55735/), [SpyCloud](https://spycloud.com/blog/infostealers-bypass-new-chrome-security-feature/)
- Google's own page: synced data types can include bookmarks, reading list, passwords, payment info, identity docs, tabs, history, extensions, settings; custom passphrase makes Google unable to read it; without one, history can feed Web & App Activity. [P] [Google Chrome Help](https://support.google.com/chrome/answer/165139)
- Brave/Vivaldi/Firefox sync designs: see section 3 (client-side encryption; servers hold ciphertext plus metadata).
- Apple's iOS engine requirements include per-site storage partitioning and blocking third-party cookies by default. [P] [Apple EU page](https://developer.apple.com/support/alternative-browser-engines/)
- Chromium site isolation and sandbox protect against web content attacks, not local malware. [P] [Chromium sandbox doc](https://chromium.googlesource.com/chromium/src/+/main/docs/design/sandbox.md): "Security depends on the system not already being compromised."

### Inferences (mine)
- **Decision menu:** (1) Local-only default, optional E2EE sync (Brave/Vivaldi style); (2) account-based cloud with server-side keys (easier recovery, richer AI features across devices, but you hold decryptable data); (3) hybrid: E2EE for passwords/history, server-readable for AI context. AI features that read page/tab history conflict with E2EE unless inference runs on-device or the user opts in.
- **Password manager:** building your own is a major security liability; most forks inherit Chromium's. Partnering with an established password-manager provider (e.g., via extension APIs or OS credential managers/passkeys) is a lower-risk option. (Judgment, not sourced.)
- **Privacy/legal:** if you store any user data server-side you take on GDPR/CCPA duties, breach-notification obligations and subpoena exposure; E2EE with no metadata beyond device info (Brave's model) minimizes this.
- **Who decides:** Founders: privacy stance, E2EE default, recovery policy, whether AI sees browsing data. Engineers: key storage, OS keychain use, hardening against stealers. Legal/security: data-protection assessment.

### Gaps
- No source on Windows DPAPI vs macOS Keychain vs Linux libsecret details beyond secondary reports.
- Firefox primary-password behavior and current Firefox local encryption: not retrieved.
- No independent audit found for Brave Sync or Vivaldi Sync (Brave wiki is self-authored).

---

## 7. Infrastructure and operational costs: updates/CDN, sync, crash reporting, telemetry, search/suggestions, AI inference

### Takeaway
Hosting and delivery are cheap relative to engineering if you pick egress-friendly providers; the big, open-ended cost driver is AI inference, which scales with usage. Most browser-specific cost numbers (sync, crash reporting, suggestions) are not published by Brave, Vivaldi or Mozilla, so figures below are provider list prices plus my labeled estimates.

### Cited Findings
- Cloudflare R2: Standard storage $0.015 per GB-month; Class A ops $4.50/million; Class B $0.36/million; **egress free**; free tier 10 GB-month, 1M Class A, 10M Class B per month. [P] [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing/)
- AWS CloudFront flat-rate plans (per distribution, per month, no overage): Free $0 (1M requests, 100 GB transfer, 5 GB S3 storage); Pro $15 (10M requests, 50 TB, 50 GB); Business $200 (125M requests, 50 TB, 1 TB); Premium $1,000 (500M requests, 50 TB, 5 TB). Pay-as-you-go per-GB rates were not on the fetched page. [P] [AWS CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/)
- Brave Sync server uses DynamoDB on Brave's infrastructure, so sync data is not sent to Google. [P] [go-sync README](https://github.com/brave/go-sync), [Brave Sync v2 wiki](https://github.com/brave/brave-browser/wiki/Brave-Sync-v2)
- The Chromium updater reports app "actives" and install/update outcomes to the update server, so the update server doubles as a basic usage-metrics source. [P] [Chromium updater design doc](https://chromium.googlesource.com/chromium/src.git/+/HEAD/docs/updater/design_doc.md)
- Safe Browsing: free API is non-commercial only; Web Risk is the commercial route (price not retrieved). [P] [Safe Browsing page](https://developers.google.com/safe-browsing/)
- Widevine: no license fee. [P] [Widevine overview](https://developers.google.com/widevine/drm/overview)
- AI inference list prices (Anthropic API, Nov 2026 page; other vendors differ): Haiku 5.5 $0.10 input / $0.50 output per million tokens (prompts up to 100k tokens); Sonnet 5.5 $2 / $10; Opus 5.5 $4 / $20; Batch API 50% discount; cache reads 0.1x base input (0.05x for Sonnet 5.5 and Opus 5.5); models 4.7 and later use a tokenizer producing about 30% more tokens for the same text; web search $10 per 1,000 searches; browser-use toolset adds about 6,600 input tokens per request plus screenshots billed as image input. [P] [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Revenue side for reference: Brave Search API free to 2,000 queries/month, paid tiers around $5 CPM; Brave VPN nearly 100,000 subscribers; Vivaldi earns from search/bookmark partners; Ladybird forbids search deals. [P] [Brave blog](https://brave.com/blog/100m-mau/); [P] [Vivaldi](https://vivaldi.com/blog/vivaldi-business-model/); [P] [Ladybird](https://ladybird.org/)

### Inferences (mine; ESTIMATES, not sourced numbers)
- **Update/CDN bandwidth (formula + illustration):** monthly egress = (new installs x installer size) + (active users x update download per month). Assumptions (mine): installer about 150 MB, full-size browser update about 100 MB, delta updates much smaller, 2 updates/month. For 100,000 users that is roughly 20 TB/month if full-size updates; 1M users about 200 TB/month. On egress-free storage (R2) that is mostly request fees; on a CDN with per-GB billing it becomes a real line item, and CloudFront's flat plans (50 TB included at $15-$1,000/mo) could cover the 100k-user case. Differential updates reduce this a lot. Treat as order-of-magnitude only.
- **Sync server:** at launch scale (under 100k users) likely a small managed database plus a few app servers; cost dominated by engineering and monitoring, not cloud bills. No source; do not quote as fact.
- **Crash reporting/telemetry:** use open-source (Crashpad + self-hosted collector) or a SaaS; no pricing sourced. Telemetry also carries privacy-policy implications (see section 6).
- **AI inference illustration (ESTIMATE):** assume 50 assistant calls/user/day, each 3,000 input + 500 output tokens: on Haiku 5.5 about $0.03 per user-day (about $0.80/month); on Sonnet 5.5 about $0.55 per user-day (about $16/month); agentic page-browsing calls with screenshots will cost multiples of that. Prompt caching and batching can cut it, but a free tier with a mid-tier model can cost more than a $15-20/month subscription brings in. Use a small model for default features and meter the premium tier.
- **Search and suggestions:** a browser needs a search-suggestion endpoint; Chromium defaults to Google's. Using a different provider (or your own) is a product/commercial choice; no sourced cost data.
- **Who decides:** Founders: pricing/free-tier limits for AI, whether to take a search deal, willingness to run servers vs rely on providers. Engineers: CDN/update design, delta updates, observability.

### Gaps
- No sourced figures for: sync hosting cost, crash-reporting cost (Sentry/Backtrace pricing not retrieved), telemetry pipeline cost, search-suggestion service cost, Web Risk per-call pricing, CloudFront pay-as-you-go per-GB, code-signing certificates.
- No public per-user AI cost data from Dia/Opera Neon/Comet; Dia site lists no pricing or limits.

---

## 8. Engine base: Chromium vs Gecko vs WebKit (plus independents)

### Takeaway
Chromium is the default practical base (largest ecosystem and web-compat, permissive license) but ties you to Google's roadmap and gives Google leverage through keys, Safe Browsing, Widevine and the Web Store. Gecko offers independence, MV2 compatibility and a mature engine, but with Mozilla-funded maintenance and a trademark rebrand requirement. WebKit is realistic only on Apple platforms (Orion's retreat from Windows/Linux shows why). Writing your own engine (Ladybird) is a multi-year, donor-funded project.

### Cited Findings
- Market share (StatCounter, Oct 2026, all platforms): Chrome 68.79%, Safari 16.59%, Edge 5.36%, Firefox 2.57%, Opera 2.16%, Samsung Internet 2.05%. [S] [StatCounter](https://gs.statcounter.com/browser-market-share)
- Licenses: Chromium is BSD-3-Clause (cannot use Google/contributor names to endorse derived products). WebKit is "portions licensed under the LGPL and BSD licenses": modified LGPL library files must carry change notices, be offered to all third parties under LGPL, source must be provided with binaries; linking combined works trigger relinking/source obligations. "WebKit and the WebKit logo are trademarks of Apple Inc." [P] [Chromium LICENSE](https://chromium.googlesource.com/chromium/src/+/main/LICENSE); [P] [WebKit licensing](https://webkit.org/licensing-webkit/)
- Gecko/Firefox: Mozilla's trademark policy forbids using Mozilla trademarks in a fork's user-facing name or branding (no "[Something]-fox"), requires your own identity and a statement that the project is "not officially associated with Mozilla"; a code license "does not give permission to use Mozilla's trademarks." [P] [Mozilla trademark policy](https://www.mozilla.org/en-US/foundation/trademarks/policy/)
- Mozilla (8 Sep 2025) calls Gecko "the only independent browser engine left." [P] [Mozilla blog](https://blog.mozilla.org/en/mozilla/internet-policy/defending-an-open-web/)
- Who is doing what: Zen (Gecko/Firefox fork, desktop-only, about 500k users June 2026); Floorp (named in the brief as Gecko-based; not independently verified here); Orion (WebKit, Apple platforms only after Oct 2026); Ladybird (independent engine, alpha 23 Nov 2026, no search deals); Brave, Vivaldi, Edge, Opera, Arc (Chromium; Arc keeps receiving "Chromium updates" per search coverage). [Snip] PiunikaWeb Zen; [S] Digital Trends; [P] Ladybird newsletter; [Snip] [The Register on Arc](https://www.theregister.com/2025/05/27/arc_browser_development_ends/)
- Gecko's constraint on Apple platforms: iOS non-WebKit only in EU/Japan with conditions (section 1). Edge's Blink-on-iOS prototype shows Blink would be faster than WebKit on iOS if allowed (preliminary). [S] MacRumors June 2026.
- Google's own Workspace support: Chrome "fully supported"; Firefox, Safari and Edge "work well" with gaps (no offline Gmail/Docs on Firefox/Safari, no client-side encryption in Meet on Firefox); unsupported browsers "some features might not work." [P] [Google Workspace supported browsers](https://knowledge.workspace.google.com/admin/support/troubleshooting/supported-browsers-for-google-workspace)
- Google's dependencies for Chromium forks: API keys required for sync, Safe Browsing, geolocation, etc.; 2021 revocation (section 3); Web Store not contractually guaranteed (section 2); Widevine license (section 4). [P] [Chromium API keys](https://www.chromium.org/developers/how-tos/api-keys/)

### Inferences (mine)
| Criterion | Chromium | Gecko (Firefox) | WebKit | From scratch (Ladybird) |
|---|---|---|---|---|
| Web compatibility | Highest (de facto target) | Good, occasional gaps | Good on Apple; porting elsewhere costly | Alpha; 2027-28 for stable |
| License | BSD-3 (permissive) | Mozilla license (not re-verified here) + trademark rules | LGPL/BSD (copyleft obligations on library changes) | Open source, donor-funded (license not checked) |
| Extensions | Chrome Web Store, MV3 (MV2 only if you maintain it) | AMO, MV2+MV3 | Safari/WebExtensions subset | None yet |
| Mobile | Android yes; iOS no (WebKit shell) | Android yes; iOS no | iOS yes (the only option in most markets) | Not a focus |
| Maintenance | Two-week rebase treadmill | Mozilla cadence; fork must track upstream | Apple cadence tied to OS; porting burden | Entire engine is yours |
| Key risk | Google leverage (keys, Safe Browsing, DRM, Store) | Mozilla funding depends on Google deal | Platform lock to Apple | Time and money |
- **Recommendation framing (my judgment):** for a venture-backed product aiming at mainstream consumers or enterprise AI browsing, Chromium is the lowest-risk base; for a privacy/independence brand with a small team, Gecko is credible (Zen shows it); WebKit only if Apple-only; custom engine only as a long-term mission project. **Founders** should decide the strategic dependency they are willing to carry (Google vs Mozilla vs Apple); **engineers** should size the rebase and compatibility work.

### Gaps
- Gecko's current licensing text (MPL 2.0 terms) not re-fetched this session; widely stated but unverified here.
- Floorp and LibreWolf/Waterfox status not researched.
- No cost/effort data comparing Gecko-fork vs Chromium-fork rebase work.
- Dia's engine not verified.

---

## 9. Website compatibility risk

### Takeaway
Sites and Google services officially "support" Chrome best; other browsers usually work but can lose features or be blocked. Chromium forks mitigate by presenting a Chrome-compatible user agent (Vivaldi did this in 2019), while non-Chromium engines face a higher, ongoing site-breakage burden. Google also blocks Google sign-in inside embedded web views.

### Cited Findings
- Google Workspace supported browsers: Chrome fully supported (latest version only); Firefox, Safari, Edge supported for current and previous versions; Firefox/Safari lack offline access in Gmail/Calendar/Docs/Sheets/Slides; unsupported/old browsers: "some features might not work, or an application might not open." [P] [Google Workspace](https://knowledge.workspace.google.com/admin/support/troubleshooting/supported-browsers-for-google-workspace)
- Vivaldi (Dec 2019): began sending a Chrome user agent by default because some sites rejected it; Vivaldi QA lead said sites that block by browser name "almost never remove" blocks; Google Docs, WhatsApp Web and Microsoft Teams Online named as problems (The Register found Teams did block; Docs and WhatsApp worked in its tests); spokesperson: "so many sites are incompatible." (older fact, 2019) [S] [The Register](https://www.theregister.com/2019/12/19/vivaldi_user_agent/)
- Google OAuth: since 30 Sep 2021, sign-in from embedded webviews (Android WebView, iOS/macOS WKWebView) is blocked with a `disallowed_useragent` error; Google recommends opening the system browser or Custom Tabs/SFSafariViewController. (Older fact; still the stated policy on that page.) [P] [Google Developers blog](https://developers.googleblog.com/en/upcoming-security-changes-to-googles-oauth-20-authorization-endpoint-in-embedded-webviews/)
- Chromium builds' Google sign-in: API-key doc says sign-in "generally fails" for Chromium builds unless allow-listed; leaving OAuth client ID/secret in a build can cause failed sign-ins to Google web properties. [P] [Chromium API keys](https://www.chromium.org/developers/how-tos/api-keys/)

### Inferences (mine)
- **Practical risk list:** (1) Google sign-in and Workspace features in a fork or non-Chromium engine; (2) bot-detection/CAPTCHA services treating unfamiliar engines as suspicious (no source found; anecdotal in my experience, unverified); (3) enterprise web apps with allow-lists of "supported browsers" (corporate IT); (4) DRM (section 4); (5) extension-dependent sites. Chromium forks inherit most of Chrome's compatibility for free; Gecko/WebKit/custom engines need a dedicated web-compat team and UA-override list (general industry practice; not sourced here).
- **Mitigations:** ship a Chrome-compatible UA string with a product token; run a continuous compatibility test suite on the top 1,000 sites plus Google Workspace, Microsoft 365, banking, streaming; a kill-switch/override server for per-site fixes.
- **Who decides:** Founders: whether to market "works everywhere" and how much compat support to staff. Engineers: UA policy, intervention system, test automation.

### Gaps
- No 2026 data on Google services behaving differently on forks or on Google blocking/degrading non-Chrome browsers; no source on how Edge or other forks behave on Google services.
- No data on Cloudflare/Akamai-style bot-detection treatment of new engines (Ladybird alpha may have first-hand reports).
- Brave/Opera current UA policy not retrieved.

---

## 10. Cross-cutting: who should decide what (founders vs engineers) and rough cost scale

### Takeaway
Five decisions are founder-level because they change the business, risk and brand: engine/dependency choice, platform scope (especially iOS), privacy/E2EE stance, ad-blocking/extension promise, and AI cost model. Engineers own implementation but need these decided first. Several Google-controlled licenses (Safe Browsing, Widevine, Web Store access, API keys) are business-development/legal tasks that should start before engineering is finished.

### Cited Findings
- (Summary of sourced facts used below) Chrome two-week cycle with weekly security updates [P] [Chrome blog](https://developer.chrome.com/blog/chrome-two-week-release); Safe Browsing non-commercial terms [P] [Google](https://developers.google.com/safe-browsing/terms); Widevine license required, no fee [P] [Google](https://developers.google.com/widevine/drm/overview); iOS WebKit rule [P] [Apple](https://developer.apple.com/app-store/review/guidelines/); sync cutoff for forks [S] [OMG! Ubuntu](https://www.omgubuntu.co.uk/2021/01/chromium-sync-google-api-removed); MV2 gone from Chrome Web Store [P] [Chrome](https://developer.chrome.com/docs/extensions/develop/migrate/mv2-deprecation-timeline); team-size anchors (Vivaldi 60, Brave about 340-357 estimated, Ladybird "small full-time team") [S] [Wikipedia](https://en.wikipedia.org/wiki/Vivaldi_Technologies), [Snip] [Dealroom](https://dealroom.co/companies/brave/), [P] [Ladybird](https://ladybird.org/).

### Inferences (mine; summary matrix)
| Decision | Option / default recommendation | Main cost/risk | Dependency | Decider |
|---|---|---|---|---|
| Engine | Chromium (default) vs Gecko vs WebKit | Rebase treadmill (about 26 majors/yr) vs ecosystem/funding risk | Google (keys, Store, DRM) or Mozilla | Founders (strategy), engineers (sizing) |
| Platforms | Desktop (macOS+Windows) first; Android second; iOS as WebKit shell | Each OS adds QA/sign/update burden (Kagi retreated) | Apple rules; Play/Apple fees (not researched) | Founders |
| iOS engine | Assume WebKit through 2027 | Engine route needs separate app, 90% WPT, 15-30 day SLA | Apple, EU Commission, CMA | Founders (policy), legal |
| Extensions | MV3 + native blocker; optional MV2 allowlist | MV2 upkeep each rebase | Chrome Web Store access | Founders (promise), engineers (how) |
| Sync | Chromium sync client + own server; E2EE by default | Server ops, recovery trade-off | None on Google (forbidden) | Founders (trust), engineers (build) |
| Security/patching | Two-week majors, weekly security updates, 1-3 day ship SLA | Permanent on-call; zero-days in V8/Skia/Dawn | Chromium upstream | Founders (budget), engineers (pipeline) |
| Safe Browsing | Web Risk contract or proxy/alternative feed | Licensing and per-call cost unknown | Google | Founders/legal |
| Widevine | Apply immediately | Possible delay or refusal | Google | Founders/BD |
| Data/privacy | Local-first, optional E2EE sync | Stealer malware, legal duties if server-readable | OS keystores | Founders (policy), security engineers |
| AI | Small model by default, meter premium | Per-user inference can exceed subscription | Model vendor | Founders (pricing) |
- **Order of operations (my suggestion):** (1) pick engine and platforms; (2) start Widevine + Safe Browsing/Web Risk conversations; (3) design sync/E2EE; (4) stand up auto-update + patch pipeline before beta; (5) set AI unit economics before launching a free AI tier.

### Gaps
- Overall cost-to-build ranges (headcount x salary) were not sourced; only public team-size anchors exist.
- Platform store fees (Apple Developer Program, Google Play), code-signing, and legal costs not researched.
