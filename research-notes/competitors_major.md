# Major Incumbent Browsers: Chrome, Edge, Firefox, Safari, Brave (competitive intelligence as of 2026-11-29)

*Conventions. Dates are given for every claim. "(search summary)" means the claim comes from a search-result digest and I did not open the page myself, so treat it as lower confidence. "(vendor)" means the publisher sells or makes a competing browser or the browser tested. "(advocacy)" means a competitor or lobbying group. Reddit (r/chrome, r/firefox, r/edge, r/brave_browser, r/Safari) could not be reached at all: the search tool refuses the reddit.com domain and WebFetch refuses old.reddit.com. No Reddit quote appears below. Hacker News, Apple Community / MacRumors forums and Mozilla Connect were reachable only through search digests, except one HN thread I opened. The search budget ran out partway through, so several topics are marked as gaps.*

## 1. Cross-browser landscape: market share, user counts, and the major 2025-2026 market events (antitrust, Mozilla, Edge nudges, Safari, Brave)

### Takeaway
Chrome is at about 69% of all browsing worldwide (StatCounter, Oct 2026) and is moving toward an agentic, Gemini-first product. Safari holds a stable second place on Apple hardware. Edge's share is large only on desktop (13%), where Windows bundling drives it. Firefox is at about 2.6% overall and about 5.7% on desktop and is being pushed by its new CEO toward AI. Brave is the only one of the five growing fast in users (130.8M MAU, Oct 2026). The court did not force a Chrome sale. Google's default-search payments, which keep Safari and Firefox funded, survived in some form, but this is under appeal and the sources disagree on detail.

### Cited Findings

#### Market share (StatCounter)
- Worldwide, all platforms, October 2026: Chrome 68.79%, Safari 16.59%, Edge 5.36%, Firefox 2.57%, Opera 2.16%, Samsung Internet 2.05%. Brave is not listed on this view. — [StatCounter all-platform](https://gs.statcounter.com/browser-market-share) (page selector runs to 2026-11-27; the chart title says October 2026)
- A third-party write-up of the same month gives near-identical but not identical numbers (Chrome 68.81%, Safari 16.6%, Edge 5.33%, Firefox 2.56%), which reflects snapshot timing. — [PiunikaWeb, 2026-11-02](https://piunikaweb.com/2026/11/02/chrome-desktop-browser-market-share-october-2026/)
- Desktop worldwide, October 2026: Chrome 66.98%, Edge 13.24%, Safari 7.83%, Firefox 5.72%, Opera 2.65%, Brave 1.01%. — [StatCounter desktop](https://gs.statcounter.com/browser-market-share/desktop/worldwide)
- Mobile worldwide, October 2026: Chrome 70.37%, Safari 21.91%, Samsung Internet 3.16%, Opera 1.88%, UC 0.94%, Firefox 0.61%. — [StatCounter mobile](https://gs.statcounter.com/browser-market-share/mobile/worldwide)
- Trend commentary: Chrome desktop rebounded from about 65% in September; Edge desktop fell from 14.64% to 13.24% and Edge all-platform from 6.02% to 5.33%; Safari all-platform fell from 18.2% to 16.6%; Firefox desktop fell from 6.09% to 5.72% after it briefly passed Safari on desktop in June and hit 6.43% in July. The author says the September Chrome dip was probably a tracking anomaly, and that StatCounter relies on scripts on a limited set of sites, so ad blockers and bot filtering can move numbers. — [PiunikaWeb, 2026-11-02](https://piunikaweb.com/2026/11/02/chrome-desktop-browser-market-share-october-2026/)
- Conflicting secondary claim: a French outlet says Firefox desktop share is stagnating around 4.3% and some users are moving to forks (Waterfox, Tor Browser) over AI plans. This conflicts with StatCounter's 5.72% desktop figure and I did not verify it. — [Clubic (search summary)](https://clubic.com//actualite-597880-millions-d-utilisateurs-perdus-mozilla-investit-1-milliard-pour-defier-google.html)

#### User counts
- Chrome: about 3.8 billion users and about 67.7% share, per a Google Cloud Next 2026 write-up. — [The Next Web, 2026-04-22](https://thenextweb.com/news/google-chrome-enterprise-ai-coworker-agentic-browser)
- Firefox: about 200M monthly users, just over 2% share (Mozilla CEO comments, relayed June 2026). — [The Next Web, 2026-06-12](https://thenextweb.com/news/mozilla-firefox-ai-kill-switch-1-percent-smart-window-vpn)
- Brave: 130.77M monthly active users in October 2026 (first time above 130M), 126M in August, peak DAU 55.42M, 28-day average DAU 54.19M. Earlier points: 101M MAU / 42M DAU at 2025-09-30. — [PiunikaWeb, 2026-11-03](https://piunikaweb.com/2026/11/03/brave-130-million-monthly-active-users/); [Sacra](https://sacra.com/c/brave/); [Brave blog 100M](https://brave.com/blog/100m-mau/)
- Edge and Safari: no official active-user count found (see Gaps).

#### Chrome antitrust (US v. Google, search case)
- Judge Mehta's remedies order of 2025-09-02 declined to force a Chrome sale (and declined an Android spin-off). It bars Google from exclusive contracts for Search, Chrome, Assistant and the Gemini app, but does not bar payments for preloading/placement. The court was concerned that cutting payments could cause "crippling" downstream harm, with smaller browsers such as Mozilla named as at risk. It also orders sharing of search index and some user-interaction data with qualified competitors (not ads data). — [California Lawyers Association, Fall 2025](https://calawyers.org/publications/antitrust-and-consumer-protection/competition-volume-35-number-1-fall-2025-defaulting-to-the-status-quo-the-google-search-remedies-decision) (search summary); [Techdirt, 2025-09-03](https://www.techdirt.com/2025/09/03/judge-mehtas-google-antitrust-remedies-threading-the-needle-between-overkill-and-underkill/) (search summary; page returned 403 to me); [Public Knowledge](https://publicknowledge.org/google-search-remedies-a-missed-opportunity-for-tech-accountability/) (critical view)
- Final judgment entered 2025-12-05; Google filed notice of appeal 2026-01-16; the DOJ announced a cross-appeal 2026-02-03 aimed at the rejection of stronger remedies including Chrome divestiture. A D.C. Circuit filing stamped 2026-10-21 exists; I found no appellate decision as of 2026-11-29. — [PPC Land](https://ppc.land/google-files-appeal-challenging-six-year-search-remedies/); [Bloomberg Law via search summary](https://news.bloomberglaw.com/antitrust/google-search-remedy-to-be-appealed-by-state-attorneys-general); [Finviz/DOJ cross-appeal item (search summary)](https://finviz.com/news/299016/doj-reignites-antitrust-fight-against-google-challenges-courts-refusal-to-force-chrome-sale)
- Remedy period: six years, effective 180 days after the 2025-12-05 judgment (technical committee immediately); five-year syndication licences with competitors capped at 40% of US queries in year one; data shared at marginal cost with privacy safeguards. — [PPC Land](https://ppc.land/google-files-appeal-challenging-six-year-search-remedies/)
- CONFLICT on default payments: PPC Land says Google "cannot pay third-party browsers to set Google Search as the default" and that default deals must last at most one year and allow promotion of rival search/GenAI. The California Lawyers Association, Techdirt and a Reason summary say payments remain permitted and only exclusivity is banned. Both may be partly right (payments allowed, but exclusivity and long terms not), but the sources do not agree, so the final judgment text should be read before relying on either. — [PPC Land](https://ppc.land/google-files-appeal-challenging-six-year-search-remedies/) vs [CLA](https://calawyers.org/publications/antitrust-and-consumer-protection/competition-volume-35-number-1-fall-2025-defaulting-to-the-status-quo-the-google-search-remedies-decision)
- Apple moved to intervene on 2024-12-23 to protect roughly $20B per year of Safari/iOS default-placement revenue. — [PPC Land](https://ppc.land/google-files-appeal-challenging-six-year-search-remedies/)
- Docket numbers differ across sources (PPC Land: 25-05016; another digest: D.C. Cir. 26-5023). Unresolved. — [PPC Land](https://ppc.land/google-files-appeal-challenging-six-year-search-remedies/); [tech-insider (search summary)](https://tech-insider.org/google-antitrust-appeal-doj-search-monopoly-2026/)

#### Other 2025-2026 market events
- Google retired most Privacy Sandbox technologies on 2025-10-17 (Topics, Protected Audience, Attribution Reporting, IP Protection and others) and keeps the existing user-choice model for third-party cookies. — [Privacy Sandbox blog, 2025-10-17](https://privacysandbox.google.com/blog/update-on-plans-for-privacy-sandbox-technologies)
- Mozilla named Anthony Enzor-DeMeo CEO of Mozilla Corporation on 2025-12-16; he says Firefox will "evolve into a modern AI browser" and that AI should be "something people can easily turn off." — [OMG Ubuntu, 2025-12-18](https://www.omgubuntu.co.uk/2025/12/mozilla-new-ceo-firefox-ai-browser-strategy); [Phoronix via HN listing](https://www.phoronix.com/news/Mozilla-New-CEO-AI)
- Microsoft retired Edge "Copilot Mode" by 2026-05-13 and moved Actions to "Browse with Copilot" behind a Microsoft 365 Premium subscription (US only). — [Edge blog, 2026-05-13](https://blogs.windows.com/msedgedev/2026/05/13/new-updates-to-edge-across-desktop-and-mobile/)
- Apple shipped iOS 27/macOS 27 and a Gemini-based Siri AI on 2026-09-14; Safari gained AI tab grouping, "Notify Me," and "Describe an Extension." — [Apple newsroom (Ireland), 2026-09-14](https://www.apple.com/ie/newsroom/2026/09/next-generation-of-apple-intelligence-available-today/)
- Brave launched a paid, stripped-down "Brave Origin" ($60 one-time) on 2026-04-21. — [Privacy Guides, 2026-04-21](https://www.privacyguides.org/news/2026/04/21/brave-launches-paid-bloat-free-brave-origin/)
- Release cadence: Edge stable moved from 156 (2026-10-22) to 158 (2026-11-19); Chrome on iOS is at 158, Firefox at 161 (App Store, late Nov 2026). — [Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel); [Chrome App Store](https://apps.apple.com/us/app/google-chrome/id535886823); [Firefox releases](https://www.firefox.com/releases/)
- Store ratings (late Nov 2026, App Store US): Chrome 4.7 (4.1M ratings), Edge 4.7 (606K), Firefox 4.6 (220K), Brave 4.8 (683K). — [Chrome](https://apps.apple.com/us/app/google-chrome/id535886823); [Edge](https://apps.apple.com/us/app/microsoft-edge-ai-browser/id1288723196); [Firefox](https://apps.apple.com/us/app/firefox-private-safe-browser/id989804926); [Brave](https://apps.apple.com/us/app/brave-private-web-browser-vpn/id1052879175)

### Inferences
- Edge's gap between desktop (13.24%) and all-platform (5.33%) fits the idea that its share is driven by Windows distribution, not mobile pull. Safari's gap runs the other way (21.9% mobile vs 7.8% desktop), consistent with iPhone-driven share.
- Brave's 1.01% desktop figure in StatCounter probably understates its real base: Brave's own 130M MAU would be about 3-4% of Chrome's 3.8B claimed users, and Brave generally presents a Chrome-like user agent. This is my reasoning, not a sourced fact.
- Chrome and Edge version numbers moving two majors in four weeks (156 to 158) and Firefox 155 (2026-09-01, per a search summary) to 161 by late November suggest both engines moved to roughly two-week major releases in H2 2026. This is inferred from version numbers only.
- The remedy design (no sale, no exclusivity, payments possibly intact) protects Mozilla's and Apple's search income in the near term, which lowers the odds of a sudden funding shock for Firefox; the appeal leaves it uncertain.

### Gaps
- No official Edge or Safari active-user figures found.
- No reachable Reddit data for any browser; no Trustpilot data.
- The primary final-judgment text was not read (PDFs would not render), so the default-payment conflict above is unresolved.
- Search budget exhausted before I could research Chrome tab/memory features, Edge vertical tabs/sleeping tabs, Brave's agentic "AI browsing," or Firefox's 2025 Terms of Use controversy.

---

## 2. Google Chrome

### Takeaway
Chrome's moat is reach (about 3.8B users), web-platform control and Google account/AI integration. In 2026 it is spending that moat on Gemini (side panel, agentic "auto browse" for paying subscribers), which has produced the loudest complaints: layout cost, forced on-device model downloads, and the loss of full uBlock Origin under Manifest V3.

### Cited Findings

#### 1. Target audience
- Mass market worldwide, plus enterprise (Chrome Enterprise Premium at $6 per user per month with DLP, data masking, watermarking, AI governance). — [The Next Web, 2026-04-22](https://thenextweb.com/news/google-chrome-enterprise-ai-coworker-agentic-browser)

#### 2. Core value proposition
- Google positions Chrome as an AI "work" browser: Gemini in a side panel, agentic task completion, and Google app integration. Parisa Tabriz (VP Chrome) pitched the side panel as helping users "save time and multitask without interruption." — [Google blog, 2026-01-28](https://blog.google/products-and-platforms/products/chrome/gemini-3-auto-browse/); [The Register, 2026-01-29](https://www.theregister.com/2026/01/29/chrome_gemini_pane/)

#### 3. Key features (and why)
- Gemini in Chrome side panel (US: Windows, macOS, Chromebook Plus): solves "I need help without leaving this tab." — [Google blog, 2026-01-28](https://blog.google/products-and-platforms/products/chrome/gemini-3-auto-browse/)
- Auto browse: multi-step tasks (compare travel, fill forms, add to cart); can use Google Password Manager with permission; pauses for confirmation before purchases or social posts. Preview for US Google AI Pro/Ultra subscribers from 2026-01-28. — [Google blog](https://blog.google/products-and-platforms/products/chrome/gemini-3-auto-browse/)
- Connected Apps (Gmail, Calendar, YouTube, Maps, Shopping, Flights), Nano Banana in-page image editing (all Gemini in Chrome users), "Personal Intelligence" memory (announced as coming), and support for the Universal Commerce Protocol co-developed with Shopify, Etsy, Wayfair and Target. — [Google blog](https://blog.google/products-and-platforms/products/chrome/gemini-3-auto-browse/)
- Chrome Skills (saveable AI workflows) and a persistent Gemini panel linked to Gmail, Calendar, Docs, Drive, Photos. — [The Next Web, 2026-04-22](https://thenextweb.com/news/google-chrome-enterprise-ai-coworker-agentic-browser)
- Android: Gemini in Chrome opened to all US Android users on 2026-08-18, with auto browse for AI Pro/Ultra on phones. — [Unite.AI (search summary)](https://www.unite.ai/gemini-in-chrome-opens-to-all-u-s-android-users-as-auto-browse-goes-mobile/)
- iOS 158.x: autofill extended to passport, driver's license, national ID and vehicle data; new tab page customization and address-bar placement now sync across signed-in mobile devices. — [App Store listing](https://apps.apple.com/us/app/google-chrome/id535886823)

#### 4. UI/UX
- The Gemini button was changed so it shrinks the web page area to make room for the sidebar. — [The Register, 2026-01-29](https://www.theregister.com/2026/01/29/chrome_gemini_pane/)
- A German opinion piece (Aug 2026) calls the new Gemini navigation on Chrome for Android unnecessary and annoying. — [GoogleWatchBlog (opinion, search summary)](https://www.googlewatchblog.de/2026/08/android-neue-gemini-navigation-im-chrome-browser-ist-eine-frechheit-google-treibt-es-zu-weit-meinung/)

#### 5. Tab management
- Not verified in this session (see Gaps).

#### 6. Privacy and security
- Google retired Privacy Sandbox APIs (Topics, Protected Audience, IP Protection, etc.) on 2025-10-17, so Chrome's native ad-tech privacy replacements are gone and third-party cookies stay user-choice. — [Privacy Sandbox blog](https://privacysandbox.google.com/blog/update-on-plans-for-privacy-sandbox-technologies)
- Gemini Nano on-device model powers scam detection and developer APIs "without sending data to the cloud," per a Google spokesperson. — [Engadget, 2026-05-06](https://www.engadget.com/2166113/chrome-downloads-a-4gb-ai-file-without-user-consent-researcher-alleges/)
- Agentic risk: The Register notes sites are pushing back on AI agents (Amazon sued Perplexity; eBay updated its user agreement to bar orders placed without human review). — [The Register, 2026-01-29](https://www.theregister.com/2026/01/29/chrome_gemini_pane/)

#### 7. Performance and resource use
- Google-reported (vendor, not independent): Speedometer 3.1 score 61 (up 5% from June 2025), JetStream 3 score 469 (up 10% since the start of 2026), on an M5 MacBook Pro with macOS 26.0.1; Google says this beats "every other Mac browser, including Safari" but gave no competitor scores. — [MacRumors, 2026-06-05](https://www.macrumors.com/2026/06/05/chrome-browser-speed-record-2026/)
- Independent memory tests are in Section 7 (cross-browser table). Short version: Chrome sits mid-pack to high on RAM, and widest in run-to-run spread on a 20-tab Mac test (7.17-9.47 GB). — [Sigma Browser (vendor), 2026-09-11](https://www.sigmabrowser.com/blog/browser-ram-benchmark-20-tabs)

#### 8. Extensions and integrations
- Manifest V3 is now the only model: secondary sources say Google began disabling uBlock Origin in stable in Oct 2024, disabled MV2 extensions by default in March 2025, and removed remaining MV2 extensions from the Web Store around 2026-08-31; the successor uBlock Origin Lite catches fewer ads. A quote attributed to developer Raymond Hill: "There is no Manifest v3 version of uBO." Dates differ between sources and I did not see Google's own timeline. — [AdGuard blog](https://adguard.com/en/blog/ublock-origin-disabled-chrome.html) and [AllAboutCookies](https://allaboutcookies.org/ublock-origin-not-working-chrome) (search summaries, affiliate-adjacent sources); [Android Authority](https://androidauthority.com/chrome-ad-blockers-ruined-what-still-works-3700493) (title seen; page returned 403)

#### 9. AI capabilities
- As above: Gemini side panel, auto browse, Connected Apps, Nano Banana, Skills, Gemini Nano on device. Auto browse is documented as experimental and can make mistakes, per a Unite.AI summary of Google's docs; not available on iPhone/iPad; work/school accounts need admin enablement. — [Unite.AI (search summary)](https://www.unite.ai/gemini-in-chrome-opens-to-all-u-s-android-users-as-auto-browse-goes-mobile/)
- Controversy, 4 GB model: on 2026-05-06 researcher Alexander Hanff alleged Chrome silently writes a roughly 4 GB `weights.bin` (Gemini Nano) on qualifying machines and re-downloads it if deleted, and argued it may breach GDPR/ePrivacy. Engadget reproduced the file on one Mac but not on a second Mac. Google says Gemini Nano has been offered since 2024, the model auto-uninstalls when resources are low, and since February users can switch it off under Settings > System (after which it will not download or update). — [Engadget, 2026-05-06](https://www.engadget.com/2166113/chrome-downloads-a-4gb-ai-file-without-user-consent-researcher-alleges/); also [Tom's Hardware](https://www.tomshardware.com/tech-industry/cyber-security/google-chrome-silently-downloads-4gb-ai-model-to-your-device-without-permission-report-claims-researcher-says-practice-may-violate-eu-law-waste-thousands-of-kilowatts-of-energy) and [PCWorld](https://www.pcworld.com/article/3132803/chrome-silently-downloads-a-4gb-ai-model-heres-how-to-remove-it.html) (search listing only)
- Mozilla's CEO cited this as a contrast with Mozilla's approach ("Google downloading a 4 GB AI model ... without clear consent"). That is competitor messaging. — [The Next Web, 2026-06-12](https://thenextweb.com/news/mozilla-firefox-ai-kill-switch-1-percent-smart-window-vpn)

#### 10. Customization
- New tab page customization and address-bar placement now sync across mobile devices (see item 3). Desktop theming/layout options: not verified.

#### 11. Cross-device sync
- Google-account sync including autofill data types and the settings above. Beyond the App Store note, not verified.

#### 12. Strengths and weaknesses
- See Inferences.

#### 13. Recurring complaints
- Gemini panel and button eating page space (The Register, 2026-01-29, above).
- Forced/silent on-device AI model (May 2026, above). Engadget could not reproduce on every machine, and Google points to a settings toggle.
- Loss of full uBlock Origin under MV3 (AdGuard/AllAboutCookies/Android Authority headlines, 2025-2026, above).
- A low-quality troubleshooting blog claims Gemini in Chrome leaks memory (Chromium issue 468317754). I could not verify and treat it as unreliable. — [Supercharge Browser (vendor, search summary)](https://www.superchargebrowser.com/library/fix-gemini-crashing-chrome/)
- App Store average is high (4.7 from 4.1M ratings), so complaints are concentrated among power users and press, not reflected in aggregate store scores. — [App Store](https://apps.apple.com/us/app/google-chrome/id535886823)

#### 14. Pricing and business model
- Browser is free. AI Pro/Ultra subscription needed for auto browse (price not retrieved). Enterprise Premium is $6/user/month. — [The Next Web, 2026-04-22](https://thenextweb.com/news/google-chrome-enterprise-ai-coworker-agentic-browser)
- The court order covers Chrome as a distribution channel for Google Search and Gemini (no exclusive contracts), which is consistent with Chrome's role as a search/ads/AI funnel. — [CLA](https://calawyers.org/publications/antitrust-and-consumer-protection/competition-volume-35-number-1-fall-2025-defaulting-to-the-status-quo-the-google-search-remedies-decision) (search summary)

### Inferences
- Real advantage: distribution plus tight Gemini/Workspace integration (Connected Apps, Skills). Competitors cannot copy the account graph. The agentic push solves "multi-step web chores," but sites blocking agents and Google's confirmation prompts limit real-world utility today.
- Weakness: Chrome is trading goodwill for AI adoption. Layout cost, a possible silent model install and MV3 are each a different "you did not ask for this" story; Firefox and Brave are explicitly marketing against them.
- The aggregate App Store score staying at 4.7 suggests the controversies are not yet hurting mainstream satisfaction. That is weak evidence; star averages are slow to move.

### Gaps
- No Google or press source on Chrome tab features (Memory Saver, tab groups, vertical tabs, split view), Chrome's security features (Safe Browsing tiers, passkeys), or Chrome release-note highlights beyond the iOS 158 notes. Search budget exhausted.
- Google AI Pro/Ultra price not retrieved.
- No independent head-to-head Speedometer/JetStream/MotionMark test with all five browsers found for 2026. Tom's Guide RAM test page was truncated when fetched.
- No reachable Reddit or Play Store review text.

---

## 3. Microsoft Edge

### Takeaway
Edge is Chromium with a strong Copilot layer, an enterprise-grade management/security stack, and Windows bundling. Its AI strategy shifted from a separate "Copilot Mode" to Copilot built into the default browser, with the agentic piece paywalled. Its biggest reputation problem is not product quality (4.7 App Store) but nudging: Mozilla-commissioned research and tech press accuse Microsoft of steering users to Edge across Windows, Copilot and Windows Backup.

### Cited Findings

#### 1. Target audience
- Windows consumers by default, and organisations: the 2026 release notes are dominated by Edge for Business features (Intune-managed Protected Downloads, Microsoft Sentinel integration, Extension Leak Control, Protected Sessions, Redaction leak protection, Global Secure Access). — [Edge release notes, Nov 2026](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)

#### 2. Core value proposition
- Copilot and personalization in the browser, plus security/productivity. The feature page highlights Copilot summarization, compare-across-tabs, Copilot Memory, Remix, Journeys, scareware blocker, Secure Network, split screen and passkeys. — [Edge features page](https://explore.microsoft.com/en-us/edge/features)

#### 3. Key features and the problem they solve
- Multi-tab reasoning (compare info across open tabs), Copilot long-term memory, Voice and Vision, redesigned new tab page combining chat/search/browse, Study and Learn mode, writing assistant (US only), quizzes/flashcards, Podcasts from open tabs (English markets, Microsoft account sign-in). — [Edge blog, 2026-05-13](https://blogs.windows.com/msedgedev/2026/05/13/new-updates-to-edge-across-desktop-and-mobile/)
- Journeys (groups past browsing into topic cards with next steps) is free on desktop in English markets; mobile is US-only. — [Edge blog, 2026-05-13](https://blogs.windows.com/msedgedev/2026/05/13/new-updates-to-edge-across-desktop-and-mobile/)
- Remix (rewrites the look of supported pages via controls or natural-language requests) arrived in Edge 158 (2026-11-19). Edge 158 also added in-window workspace switching, pinned and emoji-labelled workspaces, auto-unsubscribe from notifications from sites SmartScreen flags as scam/phishing, and an anytime import of Google-account data (passwords, bookmarks, history, autofill) from Settings on Windows. — [Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)
- Edge 156 (2026-10-22): enhanced autofill (passports, driver's licenses), a key-icon panel to view/copy credentials and add notes, redesigned site-permission UI. — [Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)
- Retirements: Workspaces V1 (removed in 159), Express checkout, Performance detector (planned for 164), native XSLT off by default in Stable 159. — [Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)

#### 4. UI/UX
- New tab page now merges chat, search and navigation (desktop and mobile). — [Edge blog, 2026-05-13](https://blogs.windows.com/msedgedev/2026/05/13/new-updates-to-edge-across-desktop-and-mobile/)

#### 5. Tab management
- Split screen (two sites side by side), Journeys, Workspaces V2 with in-window switching and pinning (Edge 158). Vertical tabs and sleeping tabs were not on the fetched feature page and were not verified. — [Edge features page](https://explore.microsoft.com/en-us/edge/features); [Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)

#### 6. Privacy and security
- Microsoft Defender SmartScreen, scareware blocker (local AI, on by default on qualifying devices as of Oct 2025), enhanced security mode, InPrivate, passkeys, password generator, Edge Secure Network (the page does not call it a VPN). — [Edge features page](https://explore.microsoft.com/en-us/edge/features); [Edge blog, 2025-10-23](https://blogs.windows.com/msedgedev/2025/10/23/meet-copilot-mode-in-edge-your-ai-browser/)
- Copilot Mode privacy design (Oct 2025): browsing-history access is opt-in via "Page Context" setting, visual cues when Copilot is acting/listening/viewing, and a toggle back to the classic experience. — [Edge blog, 2025-10-23](https://blogs.windows.com/msedgedev/2025/10/23/meet-copilot-mode-in-edge-your-ai-browser/)
- Sensitive-content controls for enterprise (see audience). — [Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)

#### 7. Performance and resource use
- Notebookcheck (4 tabs, Windows 10 Home, Core i7-1195G7/16 GB, test dates 2025-03-09 and 2025-03-12): Edge (Chromium 134) 1,486 MB vs Chrome 1,516 MB, Firefox 1,327 MB, Brave 860 MB. The author concludes (paraphrased by my fetch tool) that Edge is not a good choice on low-RAM systems. — [Notebookcheck, 2025-03-10](https://www.notebookcheck.net/Checking-how-much-RAM-popular-Web-browsers-use.975889.0.html)
- MakeUseOf test relayed by Techwalla (fresh 8 GB Windows 11 VM, 10 tabs, median of three runs, mid-2026, exact date not given): Edge 1,827 MB vs Chrome 1,461 MB. — [Techwalla / MakeUseOf (2026)](https://www.techwalla.com/13780209/brave-vs-chrome-vs-edge-vs-firefox-performance-explained)
- Brave's own M2 Mac mini test (vendor): Edge ~1,620 MB, CPU ~53%, page load ~6.0 s (slowest), energy ~35.3 mWh. — [Brave blog, 2026-09-02](https://brave.com/blog/brave-outperforms-other-browsers/)
- Edge is retiring its "Performance detector" feature (planned for version 164). — [Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)

#### 8. Extensions and integrations
- Imports Chrome and Google-account data (see item 3). Chrome Web Store compatibility, MV2 policy, and Edge Add-ons store details were not verified.
- Integrations: Microsoft 365 data via Copilot (emails, files, calendars), Intune, Sentinel, Entra Global Secure Access. — [Edge features page](https://explore.microsoft.com/en-us/edge/features); [Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)

#### 9. AI capabilities
- Timeline: Copilot Mode launched with Actions, Journeys and history access on 2025-10-23 (US limited preview, free). By 2026-05-13 Microsoft says Copilot Mode is "retired," Copilot features are in the default browser, existing users keep priority access via "Copilot in Edge Preview," and Actions became "Browse with Copilot" for Microsoft 365 Premium subscribers in the US with usage limits. — [Edge blog, 2025-10-23](https://blogs.windows.com/msedgedev/2025/10/23/meet-copilot-mode-in-edge-your-ai-browser/); [Edge blog, 2026-05-13](https://blogs.windows.com/msedgedev/2026/05/13/new-updates-to-edge-across-desktop-and-mobile/)
- Early reception (late 2025): coverage called Actions short of fully hands-off agency; I found no 2026 hands-on review. — [Search summary of eWeek/Windows Central/Engadget results](https://www.engadget.com/ai/microsoft-makes-edges-copilot-mode-a-bit-smarter-160031147.html)
- Enterprise: Copilot browser-use allow/block list policies (new in Edge 158), Protected Sessions preview. — [Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)

#### 10. Customization
- AI Theme Generator, Image Creator, Remix. — [Edge features page](https://explore.microsoft.com/en-us/edge/features)

#### 11. Cross-device sync
- Mobile parity of Copilot features (memory, voice/vision, new tab page) is announced. Core sync features not verified. — [Edge blog, 2026-05-13](https://blogs.windows.com/msedgedev/2026/05/13/new-updates-to-edge-across-desktop-and-mobile/)

#### 12. Strengths and weaknesses
- See Inferences.

#### 13. Recurring complaints
- Mozilla-commissioned "Over the Edge 2.0" research (Harry Brignull and Cennydd Bowles) and Mozilla's follow-up post on 2026-10-07 allege that outside the EEA Windows Search/Widgets open links in Edge, Edge stays default for PDF/SVG after another browser is chosen; and that even in the EEA Edge is pre-pinned to the taskbar, Copilot opens web links in a side panel instead of the user's browser, and Windows Backup tries to set Edge as default during restore. Mozilla credits the EU Digital Markets Act for the EEA improvements. This is a competitor's advocacy and Microsoft's response was not included. — [Mozilla blog, 2026-10-07](https://blog.mozilla.org/en/mozilla/over-the-edge-2-100-days-later/)
- Press: TechRadar headlines such as "Microsoft's 'helpful' Edge pop-up strikes again" and a report that Edge auto-starts on Windows 11 (seen in a beta, Edge 147.0.3912.37) with a Browser Choice Alliance statement calling it an unnecessary obstacle. I saw headlines and digests only; the TechRadar article body would not load. — [TechRadar](https://techradar.com/computing/windows/microsofts-helpful-edge-pop-up-strikes-again-and-its-long-past-time-for-a-chat-about-boundaries); [Windows Report](https://www.windowsreport.com/browser-choice-alliance-slams-microsofts-edge-auto-start-test-on-windows-11); [Habr (search summary)](https://habr.com/ru/articles/1019360)
- A survey cited by Windows Central in connection with the Mozilla study reports that 26% of respondents said Microsoft's browser was set as their default in Windows 11 (search summary). — [Windows Central](https://www.windowscentral.com/software-apps/windows-undermines-user-expectations-survey-shows-windows-11-keeps-complicating-basic-browser-choices)
- Microsoft's own Edge 156/158 notes describe an "autolaunch opt-in experience" for managed devices, confirming Edge launch-at-startup is an actively tuned behavior. — [Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)
- App Store satisfaction is high (4.7 from 606K ratings). — [App Store](https://apps.apple.com/us/app/microsoft-edge-ai-browser/id1288723196)

#### 14. Pricing and business model
- Free. Podcasts have extended usage for Microsoft 365 Personal/Family/Premium; Browse with Copilot requires Microsoft 365 Premium (US only, usage limits); Journeys free in English markets. — [Edge blog, 2026-05-13](https://blogs.windows.com/msedgedev/2026/05/13/new-updates-to-edge-across-desktop-and-mobile/)
- Edge for Business is sold through Microsoft's management stack. — [Edge release notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)

### Inferences
- Real advantage: enterprise controls and Microsoft 365/Windows distribution; Chromium compatibility lowers switching cost. The Copilot layer is competitive but not unique (Gemini does similar). Retiring Copilot Mode suggests the separate "AI browser" framing was not needed; paywalling agentic Actions means agency is a Microsoft 365 upsell, not a free differentiator.
- Nudging is a risk to trust, not to share today: Edge desktop share slipped about 1.4 points in October but remains 13%. The advocacy sources are one-sided; the company notes are the only neutral confirmation.
- Edge was the heaviest on Windows RAM in the 2026 MakeUseOf test but lighter than Chrome in the 2025 Notebookcheck test, so any "Edge is efficient" claim is test-dependent.

### Gaps
- No Edge user count; no independent Speedometer score; no sourced details on vertical tabs, sleeping tabs, Efficiency mode, Edge's extension store, sync, or Edge's Bing/Rewards revenue model.
- Microsoft's response to the nudging claims not found.
- No Reddit r/edge content.

---

## 4. Mozilla Firefox

### Takeaway
Firefox is the last major independent engine (Gecko) and sells control and privacy, but its new CEO is repositioning it as an "AI browser" while its core funding still rests on search royalties. The AI announcement triggered a visible backlash; Mozilla shipped AI controls and a kill switch, and later data suggest few users actually flip it. Share keeps eroding (2.6% overall).

### Cited Findings

#### 1. Target audience
- Privacy- and control-oriented users and power users; Mozilla's own pitch is "user control." The CEO says Mozilla's differentiation is control, not the absence of AI. — [The Next Web, 2026-06-12](https://thenextweb.com/news/mozilla-firefox-ai-kill-switch-1-percent-smart-window-vpn); [Firefox features page](https://www.firefox.com/en-US/features/)

#### 2. Core value proposition
- Protection (Total Cookie Protection: cookies cannot follow you across sites; automatic tracker blocking), Focus (Tab Groups, vertical tabs), and Control (choose AI chatbots or skip them). — [Firefox features page](https://www.firefox.com/en-US/features/)

#### 3. Key features
- Smart Window (beta, launched in Firefox 150+, US and Canada at first; a search summary says Firefox 155.0 on 2026-09-01 added France): a third window type alongside Classic and Private with an assistant that can see open tabs, history and the current page. Needs a Mozilla account and accepting new terms. Models: "Fast" Gemini 2.5 Flash Lite, "Flexible" Qwen3-235B-A22B-Instruct-2507, "Personal" OpenAI gpt-oss-120B, or a custom endpoint. — [It's FOSS, 2026-05-27](https://itsfoss.com/firefox-smart-window/); [BetaNews (search summary)](https://betanews.com/article/firefox-155-smart-window-france-bug-fixes/)
- Built-in VPN: free, launched about May 2026, about 1.5M signups and about 800K active users by mid-June; covers browser traffic only. — [The Next Web, 2026-06-12](https://thenextweb.com/news/mozilla-firefox-ai-kill-switch-1-percent-smart-window-vpn)
- Planned redesign "Project Nova" (expected Sept/Oct 2026): up to 9% faster page loads, compact mode, rounded UI, AI tab grouping, accessibility improvements. Whether it shipped is not verified. — [The Next Web, 2026-06-12](https://thenextweb.com/news/mozilla-firefox-ai-kill-switch-1-percent-smart-window-vpn)
- Per State of Mozilla 2025/26: in 2025 Firefox shipped tab groups, vertical tabs, smart tabs and sidebar integrations with AI companies (search summary). — [State of Mozilla](https://stateof.mozilla.org/) (search summary)
- Perplexity added as a search option (late 2025). — [OMG Ubuntu, 2025-12-18](https://www.omgubuntu.co.uk/2025/12/mozilla-new-ceo-firefox-ai-browser-strategy)

#### 4. UI/UX
- Project Nova (above) is the only sourced UI direction. A "Classic/Smart Window switcher" sits in the title bar. — [The Next Web](https://thenextweb.com/news/mozilla-firefox-ai-kill-switch-1-percent-smart-window-vpn); [It's FOSS](https://itsfoss.com/firefox-smart-window/)

#### 5. Tab management
- Tab Groups and vertical tabs (marketed), AI-assisted tab organization in 155 (search summary), AI tab-group suggestions controllable under AI Controls. — [Firefox features page](https://www.firefox.com/en-US/features/); [eWeek (search summary)](https://www.eweek.com/news/firefox-ai-enterprise-controls/)

#### 6. Privacy and security
- Total Cookie Protection and default tracker blocking (above).
- Smart Window privacy caveats from a hands-on review: chats stored locally, but "Chats in Smart Window" and "Browsing activity across Firefox" feed memories by default; users can view/delete memories or turn learning off. Mozilla says it does not train models on chat data and filters sensitive info. — [It's FOSS, 2026-05-27](https://itsfoss.com/firefox-smart-window/); [The Next Web](https://thenextweb.com/news/mozilla-firefox-ai-kill-switch-1-percent-smart-window-vpn)
- Tor Browser removed various Firefox AI features in its 15.0a4 alpha (HN, 2025-10-16, 347 points, 219 comments), a signal from privacy-first downstream users. I saw the HN listing, not the Tor post. — [Tor Project blog](https://blog.torproject.org/new-alpha-release-tor-browser-150a4/)

#### 7. Performance and resource use
- Mixed, test-dependent: Notebookcheck (Mar 2025, 4 tabs Windows) Firefox 1,327 MB, lower than Chrome (1,516) and Edge (1,486) in that test; Sigma (vendor, 2026-09-11, 20 tabs, M3 Mac) 7.00 GB vs Chrome 8.25 GB; MakeUseOf via Techwalla (2026, Windows 11 VM, 10 tabs) Firefox highest at 2,018.5 MB. Brave's own test (vendor, M2 Mac mini, Firefox 146.0.1 Playwright build) shows Firefox with the highest CPU (~78%), ~5.3 s load, and ~36.1 mWh per load, and says Firefox trails Chromium browsers on Speedometer 3.1. — [Notebookcheck](https://www.notebookcheck.net/Checking-how-much-RAM-popular-Web-browsers-use.975889.0.html); [Sigma](https://www.sigmabrowser.com/blog/browser-ram-benchmark-20-tabs); [Techwalla](https://www.techwalla.com/13780209/brave-vs-chrome-vs-edge-vs-firefox-performance-explained); [Brave blog](https://brave.com/blog/brave-outperforms-other-browsers/)
- Caveat on Brave's test: it used Firefox 146.0.1 while the current stable at publication (2026-09-02) was around 155 (search summary), so it likely tested an old build. — [Brave blog](https://brave.com/blog/brave-outperforms-other-browsers/); [BetaNews (search summary)](https://betanews.com/article/firefox-155-smart-window-france-bug-fixes/)

#### 8. Extensions and integrations
- Secondary sources say Firefox keeps full uBlock Origin because it is not bound by Chrome's Manifest V3 limits. — [AdGuard blog (search summary)](https://adguard.com/en/blog/ublock-origin-disabled-chrome.html)
- A trade-press note says extensions can use third-party AI services even when Firefox's AI features are blocked. — [eWeek (search summary)](https://www.eweek.com/news/firefox-ai-enterprise-controls/)

#### 9. AI capabilities and the 2025-2026 controversy
- 2025-12-16: new CEO Anthony Enzor-DeMeo's post says Firefox will become a modern AI browser; AI should be easy to turn off; a "real kill switch" promised for Q1 2026. Heise noted it was unclear whether the switch would stop all network calls or just hide UI. — [OMG Ubuntu](https://www.omgubuntu.co.uk/2025/12/mozilla-new-ceo-firefox-ai-browser-strategy); [TechRadar](https://www.techradar.com/computing/firefox-responds-to-ai-backlash-by-promising-a-kill-switch-for-turning-off-controversial-new-features); [Heise](https://heise.de/-11121478) (search summary)
- Developer Jake Archibald said all AI features would be opt-in while acknowledging grey areas. — [GamingOnLinux (search summary)](https://www.gamingonlinux.com/2025/12/firefox-dev-clarifies-there-will-be-an-ai-kill-switch/comment_id=287457)
- HN thread on PC Gamer's "Firefox is becoming an AI browser and the internet is not at all happy about it" (133 points, 149 comments, 2025-12-17). Short comments as extracted by my fetch tool (not independently re-verified): binary132 asks why the framing is not "the user may choose to turn it ON"; simulator5g predicts "They'll let you turn it off until people don't care as much, then it will quietly become mandatory"; estimator7292 doubts the toggle "100% prevents that code from running"; zdragnar says AI "aren't what will move the needle on their core competency"; prophesi says "making agentic browsing secure is currently an unsolved problem." — [HN item 46302114](https://news.ycombinator.com/item?id=46302114)
- Mozilla Connect threads (Nov 2025 onwards) include posts titled "Remove AI garbage" and "Please DO NOT Add Agentic AI to Firefox," and commenters saying they would consider leaving. Vocal minority, not a representative sample. — [The Register, 2025-11-13](https://www.theregister.com/2025/11/13/firefox_adds_ai_window/); [Mozilla Connect](https://connect.mozilla.org/t5/discussions/building-ai-the-firefox-way-shaping-what-s-next-together/m-p/113447/highlight/true) (search summaries)
- Outcome: Firefox shipped AI Controls (block AI enhancements globally or per feature: translations, PDF alt text, tab-group suggestions, link-preview summaries, sidebar chatbots, Smart Window). Per CEO comments in June 2026, about 1% of users turned AI off completely and about 3% disabled some features. He said the choice matters more than usage and called AI "largely non-profitable." — [The Next Web, 2026-06-12](https://thenextweb.com/news/mozilla-firefox-ai-kill-switch-1-percent-smart-window-vpn); [eWeek (search summary)](https://www.eweek.com/news/firefox-ai-enterprise-controls/)
- Smart Window beta feedback on Mozilla Connect (2026) raised aggressive pop-ups, broken bookmark shortcuts and "Memories" privacy questions (search summary). — [Mozilla Connect](https://connect.mozilla.org/t5/discussions/smart-window-beta-feedback/m-p/131530)

#### 10. Customization
- Marketed as "customizable controls"; specifics not retrieved. — [Firefox features page](https://www.firefox.com/en-US/features/)

#### 11. Cross-device sync
- Smart Window requires a Mozilla account; Firefox Sync details were not verified. — [It's FOSS](https://itsfoss.com/firefox-smart-window/)

#### 12. Strengths and weaknesses
- See Inferences.

#### 13. Recurring complaints
- AI direction (above); share erosion (2.57% overall, 5.72% desktop, down from 6.43% in July); confusing staged-rollout messaging in "What's New" pages (search summary); forum users saying they chose Firefox because it lacked AI. — [PiunikaWeb](https://piunikaweb.com/2026/11/02/chrome-desktop-browser-market-share-october-2026/); [BetaNews (search summary)](https://betanews.com/article/firefox-155-smart-window-france-bug-fixes/)
- App Store rating 4.6 from 220K ratings (late Nov 2026). — [App Store](https://apps.apple.com/us/app/firefox-private-safe-browser/id989804926)

#### 14. Pricing and business model; Mozilla finances
- Browser is free; revenue is dominated by search royalties. 2024 audited figures per secondary reads: total revenue and support $680.4M (2023: $653.0M); royalties about $498.2M (2023: $494.9M); subscriptions and advertising about $66.4M. I could not parse the audited PDF directly and the 2024 total is from a secondary summarising it. — [Mozilla Foundation 2024 audited financials](https://stateof.mozilla.org/pdf/Mozilla%20Fdn%202024%20-%20AuditedFinancials.pdf) (PDF not readable by my tools); [FourWeekMBA (search summary)](https://fourweekmba.com/how-does-mozilla-make-money/); [OMG Ubuntu on 2023](https://www.omgubuntu.co.uk/2024/12/mozilla-financial-report-2023-revenue-increase)
- Mozilla's own ledger page: Firefox-related income $658.5M in 2024; about $1.4B in reserves and no debt; about $650M planned 2026 spending, roughly 80% on core products (Firefox, Thunderbird) and about 20% on trustworthy open-source AI. — [State of Mozilla ledger](https://stateof.mozilla.org/ledger)
- Portfolio strategy (search summary): target 20% year-over-year growth in non-search/non-Google revenue from an about $90M 2025 baseline. — [Mozilla portfolio strategy PDF (search summary)](https://blog.mozilla.org/wp-content/blogs.dir/278/files/2025/11/Mozilla-Summary-Portfolio-Strategy.pdf)
- Mehta ruling: per a search digest, the court was concerned that cutting default payments would cause "crippling" downstream harms for smaller browsers such as Mozilla (see Section 1).

### Inferences
- Real advantage: independence from Chromium plus a genuinely different privacy model and full-strength ad blocking; that matters most to users upset by Chrome's MV3 and AI moves. The AI controls are a credible differentiator only if the kill switch truly disables backends; Heise's open question and HN skepticism show trust is not automatic.
- Mozilla's 1%/3% disclosure cuts both ways: opponents were a loud minority, but Firefox's remaining base is self-selected for privacy, so even a small defection matters at about 200M MAU and falling share.
- Revenue risk: roughly three-quarters of revenue is search royalties, so Firefox's strategy (VPN, AI, subscriptions) is a diversification bet. The remedies order lowered near-term risk but the appeal keeps it open.
- Benchmark claims about Firefox are weak: no independent 2026 Speedometer data, and the only vendor test used an old Firefox build.

### Gaps
- Predecessor/leadership transition details (who preceded Enzor-DeMeo, why) not found in sources I opened.
- Firefox Sync, containers, customization, Terms of Use controversy, Project Nova release status: not verified.
- No Reddit r/firefox content; no independent Speedometer/JetStream numbers for Firefox 2026.
- Primary audited PDF unread.

---

## 5. Apple Safari

### Takeaway
Safari is the default on a billion-plus Apple devices (user count not sourced) and competes on integration and Apple-style privacy. In 2025-2026 it changed its UI twice (Liquid Glass in iOS 26 and AI-assisted features in iOS 27) and the iOS 26 redesign generated a clear thread of usability complaints. Its business exposure is the Google default-search payment, which the antitrust case tried and mostly failed to remove.

### Cited Findings

#### 1. Target audience
- Apple device owners (default browser). Mobile share 21.91%, desktop 7.83%. — [StatCounter mobile](https://gs.statcounter.com/browser-market-share/mobile/worldwide); [StatCounter desktop](https://gs.statcounter.com/browser-market-share/desktop/worldwide)

#### 2. Core value proposition
- Integrated, privacy-framed browsing. Apple says Safari's new intelligence works "without exposing personal browsing data to anyone, including Apple." — [Apple newsroom, 2026-09-14](https://www.apple.com/ie/newsroom/2026/09/next-generation-of-apple-intelligence-available-today/)

#### 3. Key features
- iOS/macOS 26 (2025): Liquid Glass design, Compact/Top/Bottom tab layouts, swipe to change tab groups, profile dropdown, sites added to Home Screen always open as web apps (toggle available), HDR images, WebGPU (iPhone 15 Pro+), Digital Credentials API (Wallet IDs; early partners Chime, Turo, Uber Eats, U.S. Bank), "Report a Website Issue." — [MacRumors guide, 2025-06-27](https://www.macrumors.com/guide/ios-26-safari-features/)
- iOS/macOS 27 (2026-09-14): tabs auto-grouped into topics (new tabs sorted continuously), "Notify Me" (describe a change to watch for, like a restock or price drop), "Describe an Extension" (Safari generates a custom toolbar-button extension from a description). — [Apple newsroom, 2026-09-14](https://www.apple.com/ie/newsroom/2026/09/next-generation-of-apple-intelligence-available-today/)

#### 4. UI/UX
- iOS 26 default layout is Compact; tab bar shrinks into a slim URL pill on scroll; the Top/Bottom layouts remain as options. MacRumors forum commenters criticised blur near screen edges, and one noted the Compact bar was removed on macOS Safari; PhoneArena's headline calls Safari on iOS 26 "a mess." — [MacRumors guide](https://www.macrumors.com/guide/ios-26-safari-features/); [Tom's Guide on layout choice](https://www.tomsguide.com/phones/iphones/ios-26-safari-lets-you-pick-your-own-tab-design-heres-how-to-do-it); [PhoneArena](https://www.phonearena.com/news/Safari-on-iOS-26-is-a-mess-but-you-can-fix-some-of-it_id175463)

#### 5. Tab management
- Tab groups and profiles (iOS 26), AI auto-grouping into topics (27). — [MacRumors guide](https://www.macrumors.com/guide/ios-26-safari-features/); [Apple newsroom](https://www.apple.com/ie/newsroom/2026/09/next-generation-of-apple-intelligence-available-today/)

#### 6. Privacy and security
- Advanced fingerprinting protection is on by default for all browsing in iOS 26 (not just Private), blocking known fingerprinting scripts from reading device details and from setting long-lived cookies or reading navigational tracking parameters. — [MacRumors guide](https://www.macrumors.com/guide/ios-26-safari-features/)
- Apple Intelligence runs on-device and via Private Cloud Compute, which Apple says does not store or make personal data accessible to Apple, with outside verification possible. — [Apple newsroom](https://www.apple.com/ie/newsroom/2026/09/next-generation-of-apple-intelligence-available-today/)

#### 7. Performance and resource use
- No independent Speedometer/JetStream/MotionMark Safari results found for 2026. Google claims Chrome beats Safari on an M5 MacBook Pro but published no Safari figure (vendor). — [MacRumors, 2026-06-05](https://www.macrumors.com/2026/06/05/chrome-browser-speed-record-2026/)
- Sigma (vendor), 20 tabs, M3 Mac 16 GB, macOS 26.6.2, 2026-09-11: Safari 8.30 GB median RAM, the highest of six, essentially tied with Chrome at 8.25 GB. Brave's own test excluded Safari because Playwright only offers a WebKit wrapper. — [Sigma](https://www.sigmabrowser.com/blog/browser-ram-benchmark-20-tabs); [Brave blog](https://brave.com/blog/brave-outperforms-other-browsers/)

#### 8. Extensions and integrations
- "Describe an Extension" is a new AI route to custom extensions (above). Extension ecosystem size and policy: not verified. A forum user notes ad blockers work as Safari extensions (anecdote, search summary). — [Apple newsroom](https://www.apple.com/ie/newsroom/2026/09/next-generation-of-apple-intelligence-available-today/); [Apple Community (search summary)](https://discussions.apple.com/thread/256138736)

#### 9. AI capabilities
- Apple says the new Apple Foundation Models were custom-built in collaboration with Google's Gemini models; Siri AI uses server models with daily usage limits and Apple says expanded server-side access will be offered for a fee in the future; not available in China. A separate digest says Siri AI will not ship on iPhone/iPad in the EU with iOS 27, but Apple's page does not mention the EU, so that point is unconfirmed. — [Apple newsroom](https://www.apple.com/ie/newsroom/2026/09/next-generation-of-apple-intelligence-available-today/); [ACS (search summary)](https://ia.acs.org.au/article/2026/apple-debuts--profoundly-more-capable--siri-ai.html)
- Siri AI can use screen, apps, tabs and camera context (digest of WWDC coverage). — [The Next Web (search summary)](https://thenextweb.com/news/apple-wwdc-2026-siri-ai-gemini-ios-27)

#### 10. Customization
- Choice of tab layout (Compact/Top/Bottom) on iOS 26; Mac Compact layout removed per a user report. — [MacRumors guide](https://www.macrumors.com/guide/ios-26-safari-features/); [MacRumors forum (search summary)](https://forums.macrumors.com/threads/safari-in-ios-26-everything-new-from-design-to-privacy.2459811)

#### 11. Cross-device sync
- Not verified in this session (iCloud sync, Handoff). The Digital Credentials API ties to Apple Wallet. — [MacRumors guide](https://www.macrumors.com/guide/ios-26-safari-features/)

#### 12. Strengths and weaknesses
- See Inferences.

#### 13. Recurring complaints
All below are from search digests of forum threads (not opened); paraphrased, with threads cited.
- Safari 26 Mac, Compact tab layout: close/refresh buttons not responding (fixed in Safari 26.0.1, per an Apple Developer Forums thread) and address bar/tab bar unclickable for some macOS Sequoia 15.7 users, with "Separate" tab layout as the workaround. — [Apple Developer Forums](https://developer.apple.com/forums/thread/800550); [MacRumors forum](https://forums.macrumors.com/threads/safari-26-for-macos-15-update-breaking-compact-tabs.2465966)
- iOS 26: address bar text missing, tab switching needing more taps, accidental swipe-up from the navigation bar minimising Safari, and one iPhone 17 Pro Max user reporting Safari stuck in Compact mode after 26.0.1/26.1. — [PhoneArena](https://www.phonearena.com/news/Safari-on-iOS-26-is-a-mess-but-you-can-fix-some-of-it_id175463); [Apple Community](https://discussions-cn-prz.apple.com/thread/256182810); [MacRumors forum](https://forums.macrumors.com/threads/safari-on-ipados-26.2458599/page-3)
- Slow page loads and URL-bar issues on macOS 26 (Apple Community; moderator suggested removing third-party optimizer/VPN/antivirus software). — [Apple Community](https://discussions.apple.com/thread/256137463)

#### 14. Pricing and business model
- Free, bundled. Google pays for default search placement (roughly $20B per year per the figure in Apple's 2024 intervention bid). Court outcome: exclusivity banned; whether payments continue is disputed between sources (see Section 1). — [PPC Land](https://ppc.land/google-files-appeal-challenging-six-year-search-remedies/); [CLA](https://calawyers.org/publications/antitrust-and-consumer-protection/competition-volume-35-number-1-fall-2025-defaulting-to-the-status-quo-the-google-search-remedies-decision)
- Siri AI: free with daily limits, fee-based expanded access planned. — [Apple newsroom](https://www.apple.com/ie/newsroom/2026/09/next-generation-of-apple-intelligence-available-today/)

### Inferences
- Real advantage: default placement, OS-level integration (Wallet IDs, web apps, PCC) and strong default anti-fingerprinting. AI features are shaped to protect the privacy brand (no browsing data exposure), but depend on Google's Gemini models, an interesting dependency.
- Weakness: the iOS 26 redesign cost usability (taps, compact layout bugs) and Safari tops the 20-tab RAM list in one vendor test. Safari desktop is weak outside Mac users.
- Safari's all-platform share fell 1.6 points in October (18.2% to 16.6%), but PiunikaWeb attributes similar month-to-month swings to tracking noise, so I would not read a trend into it.

### Gaps
- No Safari active-user count, no independent performance data, no sourced sync or extension-market facts, no confirmation of EU availability of Siri AI, no Safari summaries feature from 2025 verified, no Reddit r/Safari content, no App Store review (Safari has none).

---

## 6. Brave

### Takeaway
Brave is the fastest-growing of the five (130.8M MAU, up about 29% in a year per a search summary) and wins most memory tests because it blocks ads and trackers by default, but its monetisation (ads, crypto, VPN, search API, Origin) has produced a recurring "bloat" complaint that Brave answered with a $60 stripped-down edition.

### Cited Findings

#### 1. Target audience
- Privacy-conscious mainstream users who want a Chromium browser without Google. Privacy Guides lists Brave as a recommended browser for desktop and mobile for easy out-of-the-box privacy; the Tor Browser stays its top pick for maximum anonymity. — [Privacy Guides, 2026-04-21](https://www.privacyguides.org/news/2026/04/21/brave-launches-paid-bloat-free-brave-origin/)

#### 2. Core value proposition
- Built-in Shields blocking trackers, cross-site cookies and fingerprinting by default. Brave Search and Leo extend the same privacy story. — [Brave privacy features](https://brave.com/privacy-features/)

#### 3. Key features
- Brave Shields; DOM and network-state partitioning; query-parameter filtering; referrer reduction; bounce-tracking protection and debouncing; DeAMP; social-media blocking; temporary permissions; private windows with Tor; Brave Sync with client-side encryption; removal of Google's Topics, FLoC and FLEDGE; proxying of Google service calls; EasyList/EasyPrivacy/uBlock Origin lists. — [Brave privacy features](https://brave.com/privacy-features/)
- Product bundle (the "bloat" the Origin SKU removes): Leo, News, Playlist (iOS), Rewards (also disables Brave Ads), Speedreader, Talk, Tor, VPN, Wallet (Web3 domains), Wayback Machine, Web Discovery Project, plus the daily usage ping, crash logs and P3A analytics. — [Privacy Guides, 2026-04-21](https://www.privacyguides.org/news/2026/04/21/brave-launches-paid-bloat-free-brave-origin/)
- iOS 1.99 (2026-11-18): QuickView for links in Ask Brave and Leo sessions, Topsites, Duo support. — [App Store](https://apps.apple.com/us/app/brave-private-web-browser-vpn/id1052879175)

#### 4. UI/UX
- A fresh 2026 install shows sponsored wallpaper ads on the new tab page and pinned shortcuts for VPN, Talk, regional crypto rewards and Leo unless the user opts out (PiunikaWeb, May 2026; I saw only the search digest). — [PiunikaWeb (search summary)](https://piunikaweb.com/2026/05/29/brave-deletes-tweet-mocking-firefox-ads/)

#### 5. Tab management
- Leo can chat with any open tab and offers tab organization; native tab-management features (vertical tabs, groups) were not verified. — [Brave Leo](https://brave.com/leo/)

#### 6. Privacy and security
- Brave claims its network calls to Brave servers are limited and showed the least backend traffic "in independent research" (a Brave claim). P3A analytics are opt-out and open source; supports Global Privacy Control. — [Brave privacy features](https://brave.com/privacy-features/)
- Historical trust issue: the 2020 auto-added affiliate/referral codes to crypto-site links, which Brave reversed after apologizing. — [Coingape (search summary)](https://coingape.com/brave-browser-apologizes-heavy-criticism-referral-links/amp)

#### 7. Performance and resource use
- Independent: Notebookcheck (Mar 2025, 4 tabs, Windows 10) Brave 860 MB, the lowest tested, with the author crediting its blocking of ads by default. — [Notebookcheck](https://www.notebookcheck.net/Checking-how-much-RAM-popular-Web-browsers-use.975889.0.html)
- Independent: MakeUseOf (via Techwalla, 2026; 8 GB Windows 11 VM, 10 tabs, three runs median) Brave 738.8 MB vs Chrome 1,460.7 MB, Edge 1,827.4 MB, Opera 1,908.0 MB, Firefox 2,018.5 MB. — [Techwalla](https://www.techwalla.com/13780209/brave-vs-chrome-vs-edge-vs-firefox-performance-explained)
- Vendor: Brave's own test (2026-09-02; M2 Mac mini 8 GB; 50 popular sites; 10 runs) reports Brave ~1,200 MB vs Chrome ~1,750, Edge ~1,620, Firefox ~1,650; CPU ~33% vs 47/53/78; page load ~4.4 s vs 5.1/6.0/5.3; energy ~31.1 mWh vs 32.5/35.3/36.1; LCP indistinguishable from Chrome; Speedometer 3.1 clusters Chromium browsers together. — [Brave blog](https://brave.com/blog/brave-outperforms-other-browsers/)
- Vendor: Sigma (2026-09-11; M3 Mac, 20 tabs) Brave 6.76 GB vs Chrome 8.25 GB, Firefox 7.00 GB, Safari 8.30 GB. — [Sigma](https://www.sigmabrowser.com/blog/browser-ram-benchmark-20-tabs)

#### 8. Extensions and integrations
- Chromium-based. Extension store compatibility and MV2 handling not verified here. uBlock Origin lists are used in Shields. — [Brave privacy features](https://brave.com/privacy-features/)
- Brave Search is also an API product (see pricing) and, per a trade-press headline, was added to Chrome's list of search engines. — [PPC Land (headline only)](https://ppc.land/brave-search-gains-a-spot-on-chromes-engine-list-at-2-46-billion-queries/)

#### 9. AI capabilities
- Leo: summarizes pages/PDFs/Google Docs, chats with open tabs, temporary chats, local chat history, uses Brave Search for fresher answers; free (no login) and Premium (more models, higher limits; price not on the page); models from Mixtral, Anthropic Claude and Meta Llama per the page; Bring Your Own Model supported; Brave says Leo "doesn't retain or share chats, or use them for additional model training." The Leo page describes no agentic features. — [Brave Leo](https://brave.com/leo/)
- "Ask Brave" appears in iOS 1.99 release notes. — [App Store](https://apps.apple.com/us/app/brave-private-web-browser-vpn/id1052879175)

#### 10. Customization
- Social blocking, Shields controls, temporary permissions, and Origin's per-feature disabling (existing users can switch to Origin, which disables rather than removes features). — [Brave privacy features](https://brave.com/privacy-features/); [Privacy Guides](https://www.privacyguides.org/news/2026/04/21/brave-launches-paid-bloat-free-brave-origin/)

#### 11. Cross-device sync
- Brave Sync with client-side encryption, so Brave cannot read synced data. — [Brave privacy features](https://brave.com/privacy-features/)

#### 12. Strengths and weaknesses
- See Inferences.

#### 13. Recurring complaints
- Feature bloat and monetisation on by default (sponsored wallpapers, crypto/VPN/Leo shortcuts), which Brave Origin ($60) now monetises as the fix. A TechSpot forum thread about Origin includes commenters calling the feature creep excessive and saying Leo cannot be removed from the Android address bar (user opinion, search digest). Mixed community reaction is noted by Privacy Guides. — [PiunikaWeb](https://piunikaweb.com/2026/05/29/brave-deletes-tweet-mocking-firefox-ads/) (search summary); [TechSpot Community](https://www.techspot.com/community/topics/brave-is-charging-60-for-a-version-of-its-browser-that-removes-the-features-you-probably-never-wanted.297720/) (search summary); [Privacy Guides](https://www.privacyguides.org/news/2026/04/21/brave-launches-paid-bloat-free-brave-origin/)
- Confusion around whether standard Brave would keep the ability to disable Rewards after Origin was announced (end of 2025); CEO Brendan Eich responded on X (search summary). — [Search digest of piunikaweb/privacyguides coverage](https://www.privacyguides.org/news/2026/04/21/brave-launches-paid-bloat-free-brave-origin/)
- Reputational baggage: the 2020 affiliate-link episode (above) is still the most-cited trust critique.
- App Store 4.8 from 683K ratings (late Nov 2026), the highest among the five. — [App Store](https://apps.apple.com/us/app/brave-private-web-browser-vpn/id1052879175)

#### 14. Pricing and business model; growth and revenue
- Free browser. Revenue levers: Brave Ads (users share 70% in BAT, Brave keeps 30%), search-engine partnerships, VPN and Talk premium (annual tiers reported at $59-$199), Brave Origin ($59.99), Search API ($5 per 1,000 requests) and an LLM Context API ($4 per 1,000 searches plus $5 per million tokens). — [Sacra](https://sacra.com/c/brave/) (Sacra page has date inconsistencies; treat as secondary)
- Revenue: Sacra estimates $100M annualized in March 2025 (estimate, not a company disclosure). Brave has not published 2026 revenue; one trade-press digest says Brave claimed ad revenue grew 2.85x with MAU up 29% and search queries up 56% to 2.7B per month in an October 2026 release, but gave no dollar figures. — [Sacra](https://sacra.com/c/brave/); [PPC Land (search summary)](https://ppc.land/brave-search-queries-gain-56-in-a-year-to-2-7bn-a-month/)
- Search: 2.71B queries in October 2026, a 91.77M-query record day on 2026-10-25, 10.1% of searches from users not on the Brave browser. Eich said Brave "get[s] by on" search API, ads, browser ads, premium products and crypto deals. — [PiunikaWeb, 2026-11-03](https://piunikaweb.com/2026/11/03/brave-130-million-monthly-active-users/)
- User growth: 101M MAU (Sept 2025) to 130.77M (Oct 2026). Summer 2026 saw a peak-DAU slump headline (51M). — [Sacra](https://sacra.com/c/brave/); [PiunikaWeb](https://piunikaweb.com/2026/11/03/brave-130-million-monthly-active-users/); [PiunikaWeb Aug 2026 (headline)](https://piunikaweb.com/2026/08/05/brave-51-million-daily-users-summer-slump/)

### Inferences
- Real advantage: lowest-memory Chromium option in the two independent Windows/Mac-adjacent tests and the clearest default privacy posture without extensions; that is the only combination where ad blocking is a built-in browser feature, so it survives Chrome's MV3 change.
- The memory advantage is partly an ad-blocking effect, not engine efficiency. Brave's LCP matching Chrome and Speedometer clustering with Chrome/Edge support this reading. Chrome with a content blocker would likely narrow the gap, but I did not find a test that does this.
- The same monetisation levers that fund Brave (ads, crypto, VPN, search API) create the bloat complaint. Origin is an admission, and a new revenue stream.
- Growth appears real (company numbers; no independent audit found). StatCounter's 1.01% desktop figure may undercount.

### Gaps
- No verified information on Brave's agentic "AI browsing," vertical tabs, extension (MV2) policy, Leo Premium price, 2025 or 2026 revenue (only a third-party estimate), or Rewards opt-in rate (a trade-press digest says Brave does not disclose it).
- No independent audit of Brave's MAU.
- No Reddit r/brave_browser data; Trustpilot not reached.

---

## 7. Cross-browser performance benchmarks (vendor vs independent) and what they do and do not show

### Takeaway
There is no independent 2026 test I could find that runs Speedometer/JetStream/MotionMark across all five browsers. What exists is Google's self-reported records for Chrome, Brave's own Mac test, a vendor-run Mac memory test, and two independent RAM tests that both put Brave first but disagree on the rest of the ranking.

### Cited Findings
| Test | Date | Setup | Results | Independent? |
|---|---|---|---|---|
| Notebookcheck | 2025-03-09/12 (page updated 2026-02-18) | Win10, i7-1195G7, 16 GB, 4 tabs, 2 runs | Brave 860 MB, Firefox 1,327, Edge 1,486, Chrome 1,516 | Yes (journal-style, small sample) |
| MakeUseOf (via Techwalla) | mid-2026 (~6 weeks before 2026-09-02) | Win11 VM 8 GB, 10 tabs, 3 runs median | Brave 738.8 MB, Chrome 1,460.7, Edge 1,827.4, Opera 1,908.0, Firefox 2,018.5 | Yes, but I read it second-hand |
| Brave blog | published 2026-09-02 | M2 Mac mini 8 GB, 50 sites, 10 runs, Chrome/Edge 150, Firefox 146.0.1 | Brave ~1,200 MB, Edge ~1,620, Firefox ~1,650, Chrome ~1,750; CPU 33/53/78/47 | No (Brave) |
| Sigma Browser | 2026-09-11 | M3 Mac 16 GB, 20 tabs, 5 runs median | Sigma 6.50 GB, Brave 6.76, Firefox 7.00, Opera 7.08, Chrome 8.25, Safari 8.30 | No (Sigma) |
| Google | 2026-06-05 | M5 MacBook Pro, macOS 26.0.1 | Chrome Speedometer 3.1 = 61, JetStream 3 = 469 ("highest ever"), no competitor figures | No (Google) |

Sources: [Notebookcheck](https://www.notebookcheck.net/Checking-how-much-RAM-popular-Web-browsers-use.975889.0.html); [Techwalla/MakeUseOf](https://www.techwalla.com/13780209/brave-vs-chrome-vs-edge-vs-firefox-performance-explained); [Brave blog](https://brave.com/blog/brave-outperforms-other-browsers/); [Sigma](https://www.sigmabrowser.com/blog/browser-ram-benchmark-20-tabs); [MacRumors](https://www.macrumors.com/2026/06/05/chrome-browser-speed-record-2026/)

- A search digest mentions an older, undated Tom's Guide 20-tab test (Edge ~1.4 GB, Firefox ~1.6, Chrome ~1.8). I could not open the page, so it should not be relied on. — [Tom's Guide](https://tomsguide.com/news/chrome-firefox-edge-ram-comparison) (page truncated)
- Several digests say extensions and tab count often move memory more than browser choice. — [search digest](https://www.techtarget.com/enterprise-software/tip/Comparing-RAM-usage-across-common-web-browsers?amp=1)
- An unverified GitHub benchmark file claims Speedometer 3.1 results across browsers including Safari/Firefox/Brave-family browsers, with Safari scores read by eye. I did not open it and do not recommend citing it. — [GitHub (search summary)](https://raw.githubusercontent.com/risa-labs-inc/BossConsole/master/benchmark.md)

### Inferences
- Rankings flip across OS and tab count: Firefox is among the lowest on a 2025 Windows test and Mac 20-tab test but the highest on a 2026 Windows VM test. Treat memory rank as workload-dependent. Brave being lowest in all four tests is the most robust result, and it is consistent with ad-blocking explaining it.
- Chromium browsers are statistically tied on engine speed (Brave says Speedometer 3.1 clusters Brave/Chrome/Edge), so product differentiation has to come from features, privacy, AI and distribution rather than raw speed.

### Gaps
- No independent 2026 Speedometer/JetStream/MotionMark table for all five; no Tom's Hardware, PCWorld or ZDNet 2026 benchmark opened; no battery-life tests found (a major missing dimension for Safari and Edge).
