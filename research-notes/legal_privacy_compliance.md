# Legal, Privacy, Security and Compliance Considerations of Launching a Web Browser (research notes for a non-lawyer founder)

> RESEARCH NOTES, NOT LEGAL ADVICE. Compiled 2026-11-29. Every area marked "needs counsel" below should be reviewed by a qualified lawyer or security professional before launch.
>
> Method and reliability flags (read first):
> - The WebSearch quota ran out mid-research, so several areas below are thin or unverified. They are listed under "Gaps" so the report writer does not treat silence as "no issue".
> - Source tags: "(fetched)" means I opened the page and read the relevant text. "(search snippet only)" means the URL appeared in search results and the claim comes from the search-result summary, not from reading the page. Treat snippet-only claims as lower confidence.
> - Where a search-result summary conflicted with a page I fetched, I used the fetched page and said so.
> - "Inferences" are my reasoning, not sourced facts.

---

## 1. Privacy law: GDPR/ePrivacy, UK, US states, India, Brazil, children; how existing browsers handle telemetry; enforcement 2024-2026

### Takeaway
A browser is both a software product that reads/writes data on the user's device (ePrivacy Art. 5(3) territory) and a service that may process personal data (sync, telemetry, crash reports, search suggestions). Existing browsers make telemetry opt-out in most places, crash reports mostly ask the user, and consent wording is the main reputational and regulatory risk. I found no fine against a browser maker in 2024-2026 in the sources I could open; the visible enforcement is noyb complaints (Google 2024, Mozilla 2024) with no outcome found, and a user backlash over Firefox's Terms of Use (2025).

### Cited Findings
**EU / UK ePrivacy and GDPR**
- EDPB Guidelines 2/2023 on the technical scope of ePrivacy Art. 5(3): public consultation ran 16 Nov 2023 to 18 Jan 2024; version 2.0 is the current PDF (file path suggests an Oct 2024 upload). The page I fetched did not state the content or an adoption date. — [EDPB](https://www.edpb.europa.eu/our-work-tools/documents/public-consultations/2023/guidelines-22023-technical-scope-art-53-eprivacy_en) (fetched; page only, PDF text not read)
- UK ICO guidance on storage and access technologies (PECR): published 20 Dec 2024, updated 7 Jul 2025 for the Data (Use and Access) Act, finalised 29 Apr 2026 after two consultations. It has a new "exceptions" chapter (headings: communication, strictly necessary, statistical purposes, appearance, emergency assistance, "a simple means of objecting") and a section titled "Can we rely on browser settings and other control mechanisms for consent?" (the answer text was not in the excerpt I got). — [ICO](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-the-use-of-storage-and-access-technologies/) (fetched, headings only)
- EU Digital Omnibus (Commission proposal published 19 Nov 2025) would move terminal-equipment (cookie) consent rules into the GDPR (Art. 88a: single-click refusal, no re-asking for the same purpose for at least 6 months; first-party aggregated audience-measurement exemption kept; Art. 88c would allow AI processing as a possible legitimate interest). EDPB-EDPS joint opinion (11 Feb 2026) supported the automated consent signal. The Council's fifth compromise text (18 Jun 2026) removed Art. 88b (the browser-signal provision). Parliament had not taken a position at the time of that article. — [PPC Land](https://ppc.land/eu-council-drops-cookie-signal-after-google-lobbying-eur-40-50-bn-at-stake/) (fetched; trade press, relays noyb)
  - Corroboration that Art. 88b was the browser-signal provision and was dropped from the Council text: [Taylor Wessing](https://www.taylorwessing.com/de/global-data-hub/2026/the-digital-omnibus-proposal/gdh---the-digital-omnibus---cookies) and [Dig.Watch](https://dig.watch/?p=259943) (search snippet only; Dig.Watch returned HTTP 403 when fetched).

**US**
- California AB 566 ("Opt Me Out Act") signed 8 Oct 2025; operative 1 Jan 2027; "No later than January 1, 2027, all web browsers, whether accessed on a desktop or mobile device, must include" an opt-out preference signal (OOPS) setting. Under the CCPA, businesses must honor such signals; Global Privacy Control is an example. — [CPPA announcement](https://cppa.ca.gov/announcements/2025/20251008_2.html) (fetched); [California Privacy Protection Agency consumer page, 15 Jan 2026](http://privacy.ca.gov/2026/01/californias-opt-me-out-act-your-privacy-just-got-easier/) (fetched)
- AB 566 details: the setting must let the consumer send a single signal to all businesses; browser operators must explain how the signal works and its intended effect; browser operators get a safe harbor from liability when a business fails to honor a signal; the CPPA may issue implementing regulations. — [Hunton](https://www.hunton.com/privacy-and-information-security-law/california-enacts-first-in-nation-law-requiring-web-browser-opt-out-preference-signal) (fetched). Note: the CPPA page I fetched did not mention a safe harbor; Hunton does.
- Search-result summaries (not opened) say the final AB 566 text does not directly impose the mandate on mobile operating systems or browser engines (earlier drafts were broader) — [Orrick](https://infobytes.orrick.com/2025-10-10/california-enacts-browser-opt-out-signal-legislation) / [BCLP](https://www.bclplaw.com/en-US/events-insights-news/how-the-california-opt-me-out-act-ab-566-will-impact-the-adtech-ecosystem.html) (search snippet only). Verify against bill text.
- Amended US COPPA Rule announced 16 Jan 2025: separate verifiable parental consent before disclosing children's data to third parties for targeted advertising etc.; no indefinite retention; personal information definition expanded to biometric and government identifiers; compliance within one year of Federal Register publication for provisions without earlier dates. — [FTC press release](https://www.ftc.gov/news-events/news/press-releases/2025/01/ftc-finalizes-changes-childrens-privacy-rule-limiting-companies-ability-monetize-kids-data) (fetched; page does not give the exact effective or compliance dates)

**India**
- DPDP Rules 2025 notified 14 Nov 2025 (date per [AZB](https://www.azbpartners.com/bank/indias-digital-personal-data-protection-act-phased-rollout-and-key-compliance-milestones/), search snippet only). Phasing per Baker Botts: Rules 1, 2, 17-21 effective on publication; Rule 4 (consent managers) after 1 year; Rules 3, 5-16, 22, 23 (notice, security safeguards, breach notification, retention, children's data, significant data fiduciaries, cross-border transfers) 18 months after publication. Children: verifiable parental consent (Rules 10-12). Breach: notify affected persons "without delay" and the Data Protection Board within 72 hours of awareness. Cross-border transfers broadly permitted, but the central government can impose restrictions. — [Baker Botts](https://ourtake.bakerbotts.com/post/102lund/india-notifies-final-rules-for-digital-data-protection-act) (fetched)
- CONFLICT: Legal500 states that children's data, cross-border transfer, breach notification and penalty provisions take effect immediately from 13 Nov 2025. — [Legal500](https://www.legal500.com/developments/?p=53484) (search snippet only). Baker Botts (fetched, more detailed) says 18 months. Unresolved; counsel must confirm against the Gazette notification.

**How existing browsers handle telemetry and consent**
- Firefox (Privacy Notice effective 4 May 2026): "technical and interaction data" can be switched off in settings (implied on by default; the page does not state the default explicitly); the Daily Usage Ping is separate and not affected by that setting; crash reporter on desktop/Android asks the user (may include sites open at crash time) and iOS crash reports are sent by default but with less data; lawful basis stated as legitimate interest for usage understanding "plus consent where required under applicable law", consent for crash reports containing browsing data, contract/legitimate interest for core functions; Firefox supports Global Privacy Control in jurisdictions including California, EU, UK; pre-release builds may send more by default. — [Mozilla Firefox Privacy Notice](https://www.mozilla.org/en-US/privacy/firefox/) (fetched)
- Brave (privacy policy): anonymous product analytics (P3A) can be deactivated in settings; update checks counted for statistics; crash reports sent only at the user's choice; pre-release channels may auto-send usage statistics and crash reports; Sync data stored encrypted and "Only you have access to the decryption key, which is stored on your devices"; Safe Browsing uses locally stored hashes, on desktop Brave proxies the service so Google does not see the IP, on Android the OS service exposes the IP to Google, on iOS the Safari service goes via Apple. — [Brave privacy policy](https://brave.com/privacy/browser/) (fetched)
- Chrome and Edge defaults: the Chrome privacy whitepaper page returned no body text and the Edge privacy whitepaper URL returned 404, so I have no verified Chrome/Edge telemetry defaults. See Gaps.

**Enforcement and controversies involving browser makers (2024-2026, what I could verify)**
- noyb filed a complaint against Google with the Austrian DPA (June 2024) over Chrome's Privacy Sandbox ("information to obtain consent"). — [The Register, 13 Jun 2024](https://www.theregister.com/2024/06/13/noyb_gdpr_privacy_sandbox/) (search snippet only); [noyb complaint PDF](https://noyb.eu/sites/default/files/2024-06/Google%20Sandbox%20Complaint%20EN_redacted.pdf) (search listing only). Privacy Sandbox was later retired by Google (see section 2), so the complaint's practical target has largely gone; no ruling found.
- noyb filed a complaint against Mozilla (25 Sep 2024) with the Austrian DPA over Privacy-Preserving Attribution (PPA): alleged failure to inform users and enabling the feature by default after an update via opt-out rather than opt-in; noyb asked for deletion of data collected. Mozilla said only a limited test on its own sites had run, the feature was easy to disable, no end-user data had been recorded, and its communications had been poor. No outcome reported. — [TechCrunch, 25 Sep 2024](https://techcrunch.com/2024/09/25/mozilla-hit-with-privacy-complaint-in-eu-over-firefox-tracking-tech) (fetched)
- Firefox Terms of Use backlash (late Feb to 3 Mar 2025): first-ever Firefox Terms of Use plus Privacy Notice update drew criticism for broad data-rights language and the removal of a "we don't sell your data" statement; Mozilla rewrote the terms on 3 Mar 2025 to say "You give Mozilla the rights necessary to operate Firefox. This includes processing your data as we describe in the Firefox Privacy Notice." — [TechCrunch 28 Feb 2025](https://techcrunch.com/2025/02/28/mozilla-responds-to-backlash-over-new-terms-saying-its-not-using-peoples-data-for-ai), [TechCrunch 3 Mar 2025](https://techcrunch.com/2025/03/03/mozilla-rewrites-firefoxs-terms-of-use-after-user-backlash/) (search snippet only)
- I found no sourced fine or formal decision against Chrome, Edge, Brave or Firefox for browser telemetry in 2024-2026 within the sources opened. This is "not found", not "none exist". See Gaps.

### Inferences
- Because Brave/Firefox put telemetry behind a visible toggle and keep identifiers out, a new browser that wants a privacy-forward positioning should default to the least data that still supports product decisions, and write ToU/privacy text in plain, narrow language (the Firefox 2025 backlash shows wording alone can trigger a PR crisis).
- Anything the browser writes to or reads from the device for non-essential purposes (telemetry IDs, experiments, attribution features) is likely to be argued as needing prior consent in the EU/UK; the noyb v. Mozilla complaint targeted exactly an "on by default after update" feature. Opt-out defaults in the EU are therefore a risk area needing counsel, whatever Firefox does today.
- Launching in California means the OOPS setting is a legal deadline (1 Jan 2027) for any browser available to Californians, i.e. effectively already a launch requirement for a product shipping in 2027.
- India's main DPDP duties (notice, security, breach, children, retention) are not in force until about mid-May 2027 if the 18-month reading is right (14 Nov 2025 + 18 months); if Legal500's reading is right they apply now.

### Gaps
- Not verified (no source fetched): the content of EDPB Guidelines 2/2023 (that telemetry/SDK reads of device info are in Art. 5(3) scope), GDPR Arts. 6, 7, 27, 33-35, DPIA triggers, EU/UK representative duties, DPO duties, data-transfer mechanism status (EU-US Data Privacy Framework challenge and appeal), UK GDPR specifics, Brazil LGPD (including ANPD enforcement and Brazil's 2025 child-protection statute "ECA Digital"), other US state laws (Colorado, Connecticut, Texas etc. and their GPC requirements), CCPA/CPPA enforcement cases on ignoring GPC (my attempt to fetch the California AG Healthline press release returned 404), UK Children's Code and California Age-Appropriate Design Code litigation, US state app-store age-verification laws (Texas, Utah), and the exact COPPA effective (reported as 23 Jun 2025) and compliance (reported as 22 Apr 2026) dates: those dates are commonly cited but the FTC page I fetched does not state them.
- Not verified: Chrome and Edge telemetry defaults and EU consent flows; Edge "required diagnostic data" handling; any Dutch/other DPA decisions on browser telemetry or Windows/Edge diagnostics.
- Not verified: other browser-related fines 2024-2026 (e.g., Google/CNIL cookie decisions, Texas v. Google privacy settlement, Incognito-mode class-action settlement). My Texas AG fetch returned HTTP 402. These are leads for counsel, not facts here.
- Outcomes of the noyb v. Google and noyb v. Mozilla complaints: none found.

---

## 2. Cookie handling: third-party cookies in 2025-2026, tracking protection, Global Privacy Control, Do Not Track, ePrivacy

### Takeaway
Chrome did not deprecate third-party cookies; Google retired the Privacy Sandbox (17 Oct 2025). A new browser is therefore free to block third-party cookies by default (as Apple requires of alternative iOS engines) but is not required to by law. The legal pressure is moving toward honoring and sending opt-out signals (GPC): mandatory for California browsers from 1 Jan 2027; the EU equivalent (Digital Omnibus Art. 88b) was dropped from the Council text in June 2026 and is unsettled.

### Cited Findings
- On 17 Oct 2025 Google said it will "maintain our current approach to offering users third-party cookie choice in Chrome" and retired these Privacy Sandbox technologies: Attribution Reporting API, IP Protection, On-Device Personalization, Private Aggregation (incl. Shared Storage), Protected Audience, Protected App Signals, Related Website Sets, SelectURL, SDK Runtime, Topics. It will keep CHIPS and FedCM, and maintain Private State Tokens. — [Privacy Sandbox blog, 17 Oct 2025](https://privacysandbox.google.com/blog/update-on-plans-for-privacy-sandbox-technologies) (fetched)
  - Correction of secondary coverage: a search-result summary said Topics "will continue"; the primary Google post lists Topics as retired. Use the primary.
- The earlier April 2025 decision not to roll out a standalone third-party-cookie prompt is reported in [The Register, 22 Apr 2025](https://www.theregister.com/2025/04/22/google_privacy_sandbox/) (search snippet only).
- Apple's requirements for alternative browser engines on iOS in the EU include: block third-party cookies by default, partition or block cross-site storage, no sharing of device identifiers with websites without informed consent and user activation, and (for the Web Browser Engine entitlement) no syncing of state (including cookies) with other apps without explicit permission. — [Apple, Alternative browser engines (EU)](https://developer.apple.com/support/alternative-browser-engines/) (fetched)
- GPC / opt-out preference signals: see section 1 (California AB 566 from 1 Jan 2027; Firefox already supports GPC in California, EU, UK per its privacy notice).
- Digital Omnibus: Art. 88b would have required websites to honor automated machine-readable consent choices (browser-level), with browser providers (other than SMEs) required to support sending them; removed from the Council's 18 Jun 2026 text; Germany, France, Poland reportedly pushed for removal; Google-commissioned study ("Gone in one click", estimated EUR 40-50 bn annual ad-revenue loss) cited as lobbying material; Parliament position still pending per that source. — [PPC Land](https://ppc.land/eu-council-drops-cookie-signal-after-google-lobbying-eur-40-50-bn-at-stake/) (fetched; trade press relaying noyb)
- ICO (UK): browser-settings-as-consent is addressed in the updated guidance but I could not read the answer. — [ICO](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-the-use-of-storage-and-access-technologies/) (fetched, headings only)

### Inferences
- "Must vs may": must (US/California) send an OOPS/GPC option by 1 Jan 2027; may (not legally required elsewhere found) block third-party cookies; Apple's EU alt-engine rules make third-party-cookie blocking a de facto requirement for iOS EU distribution with a custom engine.
- If the EU browser-signal provision is revived by Parliament in trilogue, a browser would need to support it with a longer phase-in; plan the architecture (a GPC-style signal plus a future consent-signal slot) rather than hard-code one.
- Since Chrome keeps third-party cookies, a browser that blocks them by default may cause some site breakage and ad-tech friction; that is a product and support issue more than a legal one.

### Gaps
- Do Not Track: no source fetched; legal status (largely superseded by GPC in CCPA) unverified.
- No source on Safari/Firefox/Brave tracking-protection legal implications, or on whether blocking third-party cookies exposes a browser to competition claims (the Privacy Sandbox/CMA/EU competition cases were not researched).
- Which other US state laws require honoring GPC and whether they impose any duty on browsers: not verified.
- Final status of the EU Art. 88b in Parliament and trilogue as of late Nov 2026: not verified.

---

## 3. Password and credential security: storage, encryption, breach liability, passkeys/WebAuthn, audits

### Takeaway
I could not retrieve primary sources on password-manager legal duties. What the sources do show: CRA essential cybersecurity requirements and breach-reporting apply to the browser as a product; Apple's alt-engine program imposes secure-development and memory-safety expectations; India and the CRA both impose fast breach/incident notification. Everything specific to password storage, passkeys and audits is in Gaps.

### Cited Findings
- Chrome published "Improving the security of Chrome cookies on Windows" on 30 Jul 2024 (the cookie-encryption hardening post). I could only retrieve the title and date, not the text. — [Google Security Blog](https://security.googleblog.com/2024/07/improving-security-of-chrome-cookies-on.html) (fetched, title/date only)
- Apple's EU alternative-engine entitlement requires: secure development practices (threat modeling, supply-chain monitoring), memory-safe languages or memory-safety features for code that processes web content, process separation with validated IPC (Web Browser Engine entitlement), support for modern TLS, and root-certificate policy participation. — [Apple](https://developer.apple.com/support/alternative-browser-engines/) (fetched)
- CRA treats a browser as an Important Class I product (section 5); security update obligations run for at least five years or the product's expected lifespan if shorter, per a law-firm summary. — [Matheson](https://www.matheson.com/insights/the-eu-cyber-resilience-act-recap-reporting-obligations/) (fetched)
- Breach/incident notification clocks: CRA 24h early warning / 72h notification for actively exploited vulnerabilities and severe incidents ([Commission](https://commission.europa.eu/news-and-media/news/safer-and-more-secure-digital-products-2026-09-11_en), fetched); India DPDP: Data Protection Board within 72 hours of awareness once Rule 7 applies (about 18 months after Nov 2025) ([Baker Botts](https://ourtake.bakerbotts.com/post/102lund/india-notifies-final-rules-for-digital-data-protection-act), fetched).
- Sync data: Brave states synced data is encrypted with a key only on the user's devices, so Brave cannot recover it if keys are lost. — [Brave](https://brave.com/privacy/browser/) (fetched)

### Inferences
- A password manager inside a browser makes the vendor a custodian of highly sensitive data; the strongest legal and PR risk reduction is architectural (local encryption with OS keystore, optional end-to-end-encrypted sync, no server-side plaintext), which also minimizes what a breach exposes.
- The CRA reporting duty (already applicable since 11 Sep 2026) is the clearest hard law touching breach handling for a browser sold in the EU.

### Gaps
- Not verified: GDPR Art. 32 security standard and Art. 33/34 breach notification (72h to regulator), US state breach-notification laws, FTC enforcement posture on password-manager breaches, ICO or other regulator action after password-manager breaches (e.g., LastPass), passkey/WebAuthn/FIDO obligations and certification, OS-level credential-store behavior on Windows/macOS/Linux, penetration-test/audit standards (ISO 27001, SOC 2) expectations, infostealer-malware limits of local encryption.

---

## 4. Data retention, deletion rights, portability, sync encryption

### Takeaway
Few sources retrieved. Retention and deletion duties exist in COPPA (no indefinite retention), India's DPDP Rules (retention and children's rules from about mid-2027), and the GDPR (unverified here). End-to-end-encrypted sync (Brave model) reduces the data a vendor must retain, delete or hand over.

### Cited Findings
- COPPA amendments: operators may keep children's personal information only as long as reasonably necessary for the purpose; "cannot retain the information indefinitely". — [FTC](https://www.ftc.gov/news-events/news/press-releases/2025/01/ftc-finalizes-changes-childrens-privacy-rule-limiting-companies-ability-monetize-kids-data) (fetched)
- DPDP Rules: retention, security safeguards, breach notice and children's data rules sit in the 18-month tranche. — [Baker Botts](https://ourtake.bakerbotts.com/post/102lund/india-notifies-final-rules-for-digital-data-protection-act) (fetched)
- Firefox: sync-related processing under Mozilla Accounts is governed by a separate notice (the Firefox Privacy Notice does not describe Sync encryption). — [Mozilla](https://www.mozilla.org/en-US/privacy/firefox/) (fetched)
- Brave: Sync is end-to-end encrypted; Brave cannot recover synced data if users lose keys. — [Brave](https://brave.com/privacy/browser/) (fetched)
- Apple's EU alt-engine rules prohibit syncing state (including cookies) between the alternative engine app and other apps without explicit permission. — [Apple](https://developer.apple.com/support/alternative-browser-engines/) (fetched)

### Inferences
- Designing sync as client-side encrypted with user-held keys is both a security design and a compliance simplifier: smaller breach scope, simpler access/deletion/portability answers, fewer law-enforcement-request outcomes. The trade-off is account recovery (data loss if keys lost), which must be disclosed.
- A browser should ship an in-product data-export (bookmarks, history, passwords in standard formats) and delete-account/delete-sync-data path to satisfy GDPR Arts. 15-20 and CCPA, but the legal basis of that statement is not verified here.

### Gaps
- Not verified: GDPR Art. 17 (erasure), Art. 20 (portability), CCPA/CPRA deletion and access request timelines (e.g., 45 days), UK equivalents, DMA/other portability mandates, Chrome's sync passphrase option, retention periods used by Chrome/Firefox/Edge for telemetry and crash data, backup-deletion expectations.

---

## 5. Security disclosure and incident obligations: VDPs, bug bounties, CVEs, patch SLAs, EU CRA and NIS2

### Takeaway
The EU Cyber Resilience Act applies to a browser distributed in the EU: vulnerability and incident reporting has been mandatory since 11 Sep 2026 (already in force today), and the main obligations (conformity assessment, secure-by-design, support period) apply from 11 Dec 2027. Browsers are expressly listed as Important Class I products. Fines reach EUR 15m or 2.5% of worldwide turnover. NIS2 was not researched.

### Cited Findings
**CRA dates and reporting**
- "As of 11 September 2026, manufacturers must report any actively exploited vulnerabilities and severe incidents": early warning within 24 hours, notification within 72 hours, final report within 14 days after a fix is available (vulnerabilities) or within one month (severe incidents); applies to products already on the EU market; "The main obligations introduced by the Act will apply from 11 December 2027." — [European Commission, 11 Sep 2026](https://commission.europa.eu/news-and-media/news/safer-and-more-secure-digital-products-2026-09-11_en) (fetched)
- Reporting goes via ENISA's Single Reporting Platform, stated as operational on 11 Sep 2026; manufacturers report once to the CSIRT of their main-establishment country, ENISA gets it at the same time; open-source software stewards must report under Art. 24(3) from 11 Dec 2027; a delegated act adopted 11 Dec 2025 sets when a CSIRT may delay dissemination. — [Commission CRA reporting page](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting) (fetched). One law firm said the platform was expected to go live on the day rather than already live ([Freshfields](https://www.freshfields.com/en/our-thinking/blogs/technology-quotient/cyber-resilience-act-reporting-obligations-take-effect-on-11-september-2026-102nzmk), search snippet only); the Commission page is the primary source.
- Scope per Skadden: manufacturers of "products with digital elements" including connected software; applies "regardless of when those PDEs were first released" and includes products made available in the EU for free; triggers are an actively exploited vulnerability or a severe incident (one that undermines the product's ability to protect important data or functions, or introduces/executes malicious code); if a vulnerability is in a third-party component (e.g., open-source library) the manufacturer must inform the component's maintainer and share any patch. — [Skadden, Sep 2026](https://www.skadden.com/insights/publications/2026/09/get-ready-reporting-faqs-and-checklist) (fetched)
- Browsers: Annex III Class I lists "standalone and embedded browsers" — [Matheson](https://www.matheson.com/insights/the-eu-cyber-resilience-act-recap-reporting-obligations/) (fetched). Commission Implementing Regulation (EU) 2025/2392 (adopted 28 Nov 2025, published 1 Dec 2025, in force 21 Dec 2025) gives the technical description of the Class I and II categories; a recital says a product that as a whole meets a category description is subject to that category's conformity assessment even if it has extra functions. I could not retrieve the text of the browser entry. — [EUR-Lex](https://eur-lex.europa.eu/eli/reg_impl/2025/2392/oj/eng), [TUV summary](https://www.tuv.com/regulations-and-standards/en/eu-commission-implementing-regulation-eu-2025-2392-on-the-technical-description-of-the-categories-of-important-and-critical-products-with-digital-elements.html) (search snippet only; EUR-Lex fetch returned empty, a mirror PDF was not machine-readable)
- Penalties: EUR 15m or 2.5% of worldwide turnover (essential requirements and core manufacturer obligations incl. reporting), EUR 10m or 2% (other obligations), EUR 5m or 1% (incorrect/misleading info to authorities), whichever is higher; open-source software stewards are excluded from the fines regime; support period "at least five years, or the product's expected lifespan if shorter". — [Matheson](https://www.matheson.com/insights/the-eu-cyber-resilience-act-recap-reporting-obligations/) (fetched; secondary source). Goodwin also reports a EUR 15m / 2.5% ceiling for reporting breaches ([Goodwin](https://www.goodwinlaw.com/en/insights/publications/2026/09/alerts-lifesciences-technology-preparing-for-eu-cyber-resilience-act), search snippet only).

**Disclosure and bounty norms (what I could verify)**
- Mozilla bug bounty (Client and Web programs): researchers acting in good faith under the policy get legal safe harbor, Mozilla states compliant research is "authorized" under the CFAA and waives ToS/AUP restrictions for it; no fixed disclosure deadline, only "a reasonable amount of time"; Mozilla reserves 7 days for internal automated detection of the same bug; duplicates submitted within 48 hours split the bounty; do not access user data; reward amounts are on separate pages. — [Mozilla Bug Bounty](https://www.mozilla.org/en-US/security/bug-bounty/) (fetched)
- Apple's EU alt-engine rules require a published vulnerability-disclosure-policy URL, a public page listing resolved vulnerabilities by engine and app version, and timely mitigation of exploited vulnerabilities ("e.g., 30 days for the simplest classes of vulnerabilities being actively exploited"; "Most vulnerabilities should be resolved in 30 days"). — [Apple](https://developer.apple.com/support/alternative-browser-engines/) (fetched)

### Inferences
- A new browser launched or updated in the EU after 11 Sep 2026 should assume reporting duties apply from day one; the company needs a named incident owner, a 24-hour triage path, and an ENISA/CSIRT account before the first release, not after a first exploited bug.
- Because browsers are Class I, expect that from 11 Dec 2027 the product will need a conformity route (self-assessment against harmonised standards or third-party assessment, depending on standards availability); I did not verify the Class I route text, so counsel/security auditor must confirm.
- A browser built on Chromium or Gecko inherits upstream vulnerabilities: the patch-latency between upstream security releases and the fork's release is a direct CRA, Apple-program and reputational exposure; the "5-year support" duty implies a staffed upstream-rebase pipeline.
- The CRA's third-party-component clause means the fork's supply-chain (SBOM, upstream notification) practices are legal obligations, not just good hygiene.

### Gaps
- Not verified: Chrome VRP rules and maximum rewards (the Bug Hunters page returned only the title), Brave's bounty, Google Project Zero 90-day norm, CVE CNA process and the 2025 funding uncertainty at MITRE, ISO 29147/30111, security.txt, NIS2 applicability and national transposition status (a browser vendor is likely not an "essential/important entity" by default but may be a supplier to them; unverified), CRA Class I conformity-assessment route text, CRA transitional rules for products placed on the market before 11 Dec 2027, CRA Annex I vulnerability-handling text (coordinated vulnerability disclosure policy requirement; the Matheson fetch did not address it), and whether browser vendors have publicly reported anything via the Single Reporting Platform.

---

## 6. Third-party integrations and licensing: Chromium/Gecko/WebKit licenses, Google API keys and ToS, Safe Browsing, Widevine, codecs, trademarks, Chrome Web Store

### Takeaway
Open-source code is only part of the picture. Google services baked into Chrome (sync, Safe Browsing, API keys) and Widevine DRM are not freely usable by forks; Safe Browsing's free API is non-commercial only; Mozilla's trademark policy requires rebranding any fork. Codec patents, Chrome Web Store terms and the exact Chromium/Gecko/WebKit license notices were not retrieved.

### Cited Findings
- Chromium API-key doc: keys may be used in distributed software, but "cannot be shared with parties outside the legal entity that accepted the API ToS" and "are not for distribution"; the OAuth client ID/secret is restricted because it gives access to Google services that handle user data such as Chrome sync, and builds should remove the Chromium client ID/secret; Safe Browsing is on the list of APIs to enable; "For APIs that do not have a 'Pricing' link, additional quota is not available for purchase." — [Chromium api_keys.md](https://chromium.googlesource.com/chromium/src/+/main/docs/api_keys.md) (fetched)
- Chromium-packagers thread (Jan 2021): Google removed Chromium derivatives' access to Google-exclusive APIs (Chrome sync) when they used the default Chromium OAuth client ID/secret. — [chromium-packagers thread](https://groups.google.com/a/chromium.org/g/chromium-packagers/c/SG6jnsP4pWM/m/9QBzNWK3DAAJ) (search snippet only)
- Safe Browsing API: "for non-commercial use only" (not for sale or revenue-generating purposes); commercial needs go to Web Risk; no cost; default quota with increases on request; warnings shown may only rely on valid cached matches; warnings from Safe Browsing data must carry the attribution "Advisory provided by Google" with a link; must not show the Google attribution for non-Google-derived warnings; wording must use qualifiers such as "suspected" or "potentially". — [Google Safe Browsing usage](https://developers.google.com/safe-browsing/v4/usage-limits) (fetched)
- Widevine: the Chromium repo's Widevine LICENSE says the CDM may not be used, modified, sold or distributed without a separate license from Google and is not open source; Google publishes a Widevine license only as part of its Mobile License Agreement and says to contact widevine@google.com for other purposes; a 2019 report by the maker of an Electron-based browser (Metastream) says Google never granted him a license after four months. — [Chromium Widevine LICENSE](https://chromium.googlesource.com/chromium/src/+/master/third_party/widevine/LICENSE), [Google Widevine mobile license page](https://developers.google.com/widevine/contact/widevine-mobile-license-use), [Metastream issue](https://github.com/samuelmaddock/metastream/issues/85) (search snippet only)
- Mozilla trademark policy: "All other uses of a Mozilla trademark require our prior written permission"; open-source licenses do not grant trademark rights; forks should choose their own branding and must not use a Mozilla trademark in the user-facing name; "Don't modify Mozilla's trademarks"; a separate distribution policy governs distribution of the Firefox browser (not read). — [Mozilla trademark policy](https://www.mozilla.org/en-US/foundation/trademarks/policy/) (fetched)
- Firefox's 2025 Terms of Use apply to Mozilla's branded Firefox; commentary noted a fork built on Mozilla's open-source code would not be bound by them. — [The Register, 2 Mar 2025](https://www.theregister.com/2025/03/02/mozilla_introduces_terms_of_use) (search snippet only)

### Inferences
- A Chromium fork must plan its own: sync backend (Google's Chrome sync is not available), safe-browsing arrangement (the free API is non-commercial; a revenue-generating browser would need Web Risk or another list), update service, extension store, and DRM licensing path. Each is a vendor-negotiation or build-it-yourself item that affects budget and launch timeline.
- Without Widevine, Netflix/Disney+/Spotify-type playback typically fails in a fork, and Google has historically not licensed small projects (one reported case); treat DRM as an "ask Google early" dependency.
- Using the words "Chrome", "Chromium" logos, "Firefox" or Mozilla logos in the product name is not covered by the open-source licenses; pick a distinct brand and run a trademark clearance.

### Gaps
- Not verified: Chromium's BSD-style license and the bundled third_party licenses/attribution requirements (about:credits), Gecko MPL 2.0 obligations (file-level copyleft), WebKit LGPL/BSD split, FFmpeg LGPL/GPL build choices, codec patent licensing (H.264/AVC pools, AAC, HEVC/HEVC Advance, AV1 and royalty-free status; Cisco OpenH264 option), Chrome Web Store developer terms and whether forks can use the Chrome Web Store (Chrome Web Store ToS not fetched), Google Chrome trademark guidelines, Google ToS for Safe Browsing Update API in a commercial browser context beyond the single usage page, Mozilla's Firefox distribution policy text, Microsoft Edge Add-ons policy.

---

## 7. Competition and platform law: DMA, iOS engine entitlements, app stores, default-browser APIs, Japan MSCA, UK DMCC

### Takeaway
Gatekeeper rules in the EU, Japan (and UK, not verified) make it easier for a new browser to be chosen as default and, in the EU, to use its own engine on iOS, but Apple attaches substantial technical and security conditions. A new browser benefits from (rather than owes duties under) these laws unless it becomes very large.

### Cited Findings
- EU DMA: on 23 Apr 2025 the Commission closed its investigation into Apple's "user choice obligations" after Apple changed its browser choice screen (streamlined selecting and setting a new default browser on iPhone) and made it easier to change defaults for calling, messaging, call filtering, keyboards, password managers and translation, with a centralised settings menu. — [Digital Markets Act site, 23 Apr 2025](https://digital-markets-act.ec.europa.eu/commission-closes-investigation-apples-user-choice-obligations-and-issues-preliminary-findings-rules-2025-04-23_en) (fetched)
- Apple's choice-screen design (from iOS 18.2) shows once per device rather than once per user and is not shown if the user already has a non-Safari default. — [Apple developer: browser choice screen in the EU](https://developer.apple.com/support/browser-choice-screen) (search snippet only)
- An April 2026 NBER working paper studies whether EU browser choice screens shifted usage away from preset defaults; I did not read its findings. — [NBER w35112](https://www.nber.org/system/files/working_papers/w35112/revisions/w35112.rev0.pdf) (search snippet only)
- iOS alternative browser engines (EU only per the Apple page, iOS 17.4+/iPadOS 18): Web Browser Engine Entitlement (dedicated browser apps; must hold the default-browser entitlement) and Embedded Browser Engine Entitlement (in-app browsing; must not hold it). Criteria include: distribution solely in the EU, 90% of Web Platform Tests, 80% of Test262, secure development and memory-safety practices, published vulnerability disclosure policy, public list of resolved vulnerabilities, 30-day mitigation of actively exploited issues, root-certificate/CA-Browser-Forum participation, modern TLS, block third-party cookies by default, no cross-app state sync. — [Apple](https://developer.apple.com/support/alternative-browser-engines/) (fetched; page covers the EU only)
- Japan Mobile Software Competition Act (MSCA): came into force for designated companies on 17-18 Dec 2025 (Google says 17 Dec; Gigazine says 18 Dec, likely a time-zone difference); Apple Inc., iTunes and Google LLC designated in March 2025 per Gigazine; Google says it will show browser and search choice screens on Android phones in Japan and in Chrome on iOS; Apple's changes include a browser choice screen and, per Gigazine, an iOS 26.2 default-browser choice screen on first launch of a browser after the update. — [Google blog](https://blog.google/company-news/inside-google/around-the-globe/google-asia/complying-with-mobile-software-competition-act/), [Gigazine](https://gigazine.net/gsc_news/en/20251218-msca-apple-google), [Apple newsroom](https://www.apple.com/newsroom/2025/12/apple-announces-changes-to-ios-in-japan/) (search snippet only; the JFTC page jftc.go.jp/msca/ is the primary source and was not opened)
- Apple App Store age ratings: all apps were auto-updated to a new rating system (visible on iOS 26 and equivalent OS versions); developers had to answer the new age-rating questions by 31 Jan 2026 to avoid interruption when submitting updates. — [Apple developer news](https://developer.apple.com/news/upcoming-requirements/?id=07242025a) (fetched; the tier names were not on the page)

### Inferences
- The EU default-browser and choice-screen regime is an opportunity: a new browser can be offered in the choice screen only if it meets Apple's/Google's selection criteria (not researched), so launch planning should check eligibility.
- Apple's alt-engine criteria are demanding enough (WPT 90%, Test262 80%, 30-day patching, memory-safe code) that a small team would likely start on WebKit on iOS and treat a custom engine there as a later project.
- Japan's rules apply to the designated platforms, not to a new browser; for the browser they mainly lower distribution barriers.

### Gaps
- Not verified: UK DMCC strategic-market-status decisions on Apple/Google mobile platforms and the CMA's conduct requirements on browsers (my gov.uk fetch returned 404), the specific default-browser APIs and prompt rules on Windows 11, macOS, Android, Linux (e.g., Windows default-app protections), Google Play and Microsoft Store browser-specific policies, Apple's App Store rules on browser apps (WebKit requirement outside the EU), the US DOJ v. Google search remedies about Chrome, and whether Android/iOS app-store age-assurance laws in Texas/Utah apply.

---

## 8. Accessibility law: European Accessibility Act (June 2025), ADA / Section 508

### Takeaway
A browser is not named in the EAA's list; the EAA covers adjacent categories (operating systems, e-commerce, banking, etc.), so exposure is likely indirect and needs legal confirmation. ADA/Section 508 were not researched.

### Cited Findings
- The Commission's EAA page lists covered products and services: computers and operating systems, self-service terminals, smartphones, digital TV equipment, telephony services and equipment, access to audio-visual media services and related equipment, air/bus/rail/water passenger transport services, banking services, e-books, and e-commerce. It does not mention software or web browsers explicitly, does not state the application date (28 Jun 2025), and does not mention the microenterprise exemption. — [European Commission, European Accessibility Act](https://commission.europa.eu/strategy-and-policy/policies/justice-and-fundamental-rights/disability/union-equality-strategy-rights-persons-disabilities-2021-2030/european-accessibility-act_en) (fetched)

### Inferences
- A standalone browser sold or given to EU consumers is not clearly in the EAA product list, but the browser's own website, account sign-up and any paid subscription/e-commerce flow may be. Whether the browser counts as part of an operating-system bundle or "consumer terminal equipment with interactive computing capability" is a question for accessibility counsel.
- Practically, browsers are expected by users and partners to be keyboard- and screen-reader-accessible; WCAG 2.1/2.2 AA on the browser UI and web properties reduces lawsuit and procurement risk (US public-sector buyers use Section 508 / VPAT documents). This is an inference, not a verified requirement.

### Gaps
- Not verified: EAA application date and microenterprise exemption (June 2025 per the task brief, not on the page I fetched), national transposition status, whether any EAA harmonised standard (EN 301 549) applies to browsers, US ADA Title III case law on software/apps, Section 508 and the Revised 508 Standards, VPAT practice, US DOJ web accessibility rule for state/local governments (April 2024) and its relevance.

---

## 9. AI-related compliance: EU AI Act, third-party AI providers, agentic-action liability, crawling/ToS issues

### Takeaway
If the browser adds AI features, the EU AI Act's transparency duties (Art. 50) have applied since 2 Aug 2026; high-risk obligations were postponed to Dec 2027/Aug 2028 by the AI Omnibus (adopted 8 Jul 2026). The biggest live legal risk for agentic features is not AI regulation but computer-access law and site terms: Amazon v. Perplexity (Comet browser) went from a preliminary injunction (9 Mar 2026) to reversal by the Ninth Circuit (reported 4 Aug 2026), with the case continuing.

### Cited Findings
**EU AI Act status**
- The Digital Omnibus on AI was adopted by the co-legislators on 8 Jul 2026 and enters into force on 27 Jul 2026 (Official Journal reference OJ:L_202601744). Annex III high-risk obligations apply from 2 Dec 2027; Annex I (product-embedded) from 2 Aug 2028; Art. 50(2) obligations for generative systems already on the market before 2 Aug 2026 apply from 2 Dec 2026; other transparency obligations are not deferred. — [Slovenia AKOS FAQ](https://www.akos-rs.si/en/umetna-inteligenca/explore/frequently-asked-questions-and-answers/digital-omnibus-on-artificial-intelligence) (fetched; national regulator)
- Gibson Dunn (pre-adoption summary, after a 6 May 2026 provisional agreement confirmed by Council representatives 13 May): Art. 50 transparency largely unchanged and due 2 Aug 2026; GPAI obligations have applied since 2 Aug 2025; AI literacy (Art. 4, applicable since 2 Feb 2025) softened to "support" rather than guarantee a level; AI Office gains investigation and fining powers. — [Gibson Dunn](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/) (fetched)
- Goodwin's Aug 2026 alert is titled "Not Delayed, Not Deferred: EU AI Act Transparency Obligations Are Now in Force". — [Goodwin](https://www.goodwinlaw.com/en/insights/publications/2026/08/alerts-technology-dpc-eu-ai-act-transparency-obligations-now-in-force) (search snippet only, title)
- Digital Omnibus (data law side): Art. 88c would let AI processing be a possible legitimate interest; retained in the Council's text per PPC Land. — [PPC Land](https://ppc.land/eu-council-drops-cookie-signal-after-google-lobbying-eur-40-50-bn-at-stake/) (fetched)

**Agentic browsing liability**
- Amazon v. Perplexity: Amazon sued in Nov 2025 under the federal Computer Fraud and Abuse Act and California's CDAFA over Perplexity's Comet browser agent shopping on Amazon accounts. On 9 Mar 2026 Judge Maxine Chesney (N.D. Cal.) granted a preliminary injunction, finding Comet accessed password-protected accounts with the user's permission but without Amazon's authorization; Amazon had sent a cease-and-desist on 31 Oct 2025 and asked Perplexity to stop five times; the order required Comet to stop accessing Amazon accounts and to delete collected Amazon customer data. — [CyberScoop](https://cyberscoop.com/amazon-perplexity-comet-browser-injunction/) (fetched)
- Reversal: an Engadget article dated 4 Aug 2026 reports the Ninth Circuit lifted the injunction on the reasoning that a Comet user, not Perplexity, accesses Amazon's servers; Amazon's CFAA claim therefore appeared unlikely to succeed; the case itself continues in San Francisco federal court and Amazon could seek rehearing or Supreme Court review. — [Engadget](https://www.engadget.com/2230471/) (fetched; single source, ruling text not read)
- Amazon also alleged Comet concealed agent activity by posing as human traffic. — [CyberScoop](https://cyberscoop.com/amazon-perplexity-comet-browser-injunction/) (fetched)

### Inferences
- A browser AI feature that sends page content, history or credentials to a third-party model is a GDPR/DPDP processor/international-transfer and DPIA question, and a security-disclosure question (prompt injection is a vulnerability class that could trigger CRA reporting if actively exploited); none of this was verified in sources.
- The Ninth Circuit reasoning (reported) favors browsers whose agent acts as the user's tool; but it is one preliminary-stage appellate ruling in one circuit, the underlying case continues, and EU/UK law and site ToS may reach different results. The law on agent access is unsettled.
- Practical risk reducers: identify the agent honestly in requests (Amazon's complaint alleged concealment), respect robots.txt/explicit site blocks, require explicit user confirmation for purchases/irreversible actions, and keep logs.

### Gaps
- Not verified: whether an in-browser AI assistant is a "limited-risk" or other category under the AI Act, provider/deployer role allocation when using a third-party model, GPAI downstream-provider obligations, EU AI Act fines, US state AI laws (e.g., Colorado, California), FTC treatment of AI claims, copyright and robots.txt/ToS cases about AI crawling (Reddit v. Perplexity, Cloudflare v. Perplexity, NYT cases) — not searched; liability for agent mistakes (consumer-protection law), and reported security research on agentic-browser prompt injection.
- Whether the Amazon v. Perplexity case changed after Aug 2026 (rehearing/cert/district-court merits) is unknown.

---

## 10. Corporate and other: app-store age ratings, export controls, content moderation, lawful intercept/government requests, transparency reports

### Takeaway
Only the app-store age-rating and Safe Browsing wording items were verified. Export controls (encryption), lawful-intercept and transparency-report practices were not retrieved; they are standard checklist items for counsel.

### Cited Findings
- Apple moved all App Store apps to a new age-rating system; developers needed to answer updated questions by 31 Jan 2026 or face interruption submitting updates. — [Apple developer news](https://developer.apple.com/news/upcoming-requirements/?id=07242025a) (fetched)
- Safe Browsing: Google requires attribution ("Advisory provided by Google") and non-definitive wording ("suspected", "potentially") on warnings from its data, which constrains how a browser phrases malware/phishing blocks and affects defamation-style exposure from false positives. — [Google Safe Browsing](https://developers.google.com/safe-browsing/v4/usage-limits) (fetched). (The defamation/false-positive link is my inference.)
- Mozilla's bug-bounty safe-harbor wording is a model for researcher legal protection (authorization under CFAA, waiver of ToS). — [Mozilla](https://www.mozilla.org/en-US/security/bug-bounty/) (fetched)

### Inferences
- A browser that runs its own blocklist or routes DNS/search traffic can be asked by governments or rights-holders to block or hand over data; a published policy for handling such requests, plus a transparency report once volume exists, is standard practice among larger vendors, but I did not verify what Mozilla/Brave/Google publish.
- End-to-end-encrypted sync and minimal server logs reduce what can be compelled.

### Gaps
- Not verified: US encryption export rules (EAR Category 5 Part 2, License Exception ENC, mass-market classification, annual self-classification reporting; app-store encryption questionnaires), other countries' import/declaration rules, content-moderation duties for blocklists (DSA, UK Online Safety Act applicability to browsers), lawful-intercept/data-request laws (CLOUD Act, EU e-evidence, India IT Rules/CERT-In 6-hour incident reporting), government-request transparency-report norms, Google Play and Microsoft Store age-rating/data-safety rules.

---

## 11. Which areas need professional review, and a suggested checklist and sequence of who to hire

### Takeaway
The areas with hard dates or real exposure that a non-lawyer should not self-certify are: privacy/consent design (EU/UK/California/India), the CRA (reporting already live, conformity from Dec 2027), trademark/licensing of Chromium/Gecko-derived code and Widevine/Safe Browsing dependencies, AI/agentic features, and security assurance. The sequence below is my recommendation (inference), organized by what blocks launch.

### Cited Findings (hard dates that drive the sequence)
- 11 Sep 2026: CRA reporting in force (already passed). — [Commission](https://commission.europa.eu/news-and-media/news/safer-and-more-secure-digital-products-2026-09-11_en) (fetched)
- 11 Dec 2027: main CRA obligations; browsers are Class I. — [Commission](https://commission.europa.eu/news-and-media/news/safer-and-more-secure-digital-products-2026-09-11_en); [Matheson](https://www.matheson.com/insights/the-eu-cyber-resilience-act-recap-reporting-obligations/) (both fetched)
- 1 Jan 2027: California browsers must offer an opt-out preference signal. — [CPPA](https://cppa.ca.gov/announcements/2025/20251008_2.html) (fetched)
- 2 Aug 2026 (in force): AI Act Art. 50 transparency; 2 Dec 2026: Art. 50(2) for pre-existing generative systems; 2 Dec 2027 / 2 Aug 2028: high-risk. — [AKOS](https://www.akos-rs.si/en/umetna-inteligenca/explore/frequently-asked-questions-and-answers/digital-omnibus-on-artificial-intelligence) (fetched)
- About mid-May 2027 (18 months after 14 Nov 2025): India DPDP notice/security/breach/children/cross-border rules, if Baker Botts' reading is right. — [Baker Botts](https://ourtake.bakerbotts.com/post/102lund/india-notifies-final-rules-for-digital-data-protection-act) (fetched)

### Inferences (suggested sequence; not legal advice)
1. Before any code decision on telemetry and sync (weeks 0-4): privacy counsel (EU/UK GDPR + ePrivacy, California/US states, India) to decide lawful bases, consent UX, telemetry defaults, DPIA need, EU/UK representative, DPO need, data-transfer mechanism; and decide jurisdictions of launch. Output: data map, privacy notice, ToU.
2. In parallel: IP/open-source counsel to run license compliance (Chromium/Gecko/WebKit third-party notices, FFmpeg/codec patent exposure), trademark clearance and brand name, and to scope Google dependencies (sync, Safe Browsing/Web Risk, API keys, Widevine, extension store). Output: brand cleared, Google-services dependency plan, codec/DRM plan.
3. Security: appoint a product-security lead; adopt a coordinated vulnerability disclosure policy, security.txt, and a bounty/safe-harbor statement (Mozilla's is a model); set up a 24h/72h incident runbook and an ENISA Single Reporting Platform/CSIRT contact (CRA, already live); build upstream-patch SLAs and an SBOM. Engage an external security auditor/penetration-test firm before public beta, focused on password storage, sync encryption, update channel and extension model; later, a CRA-specialist consultant or notified-body-capable assessor for the Dec 2027 conformity route.
4. Before beta in the US: California OOPS (GPC) setting and disclosure text (AB 566) and a children's-data stance (age-gate or "not directed to children" analysis under COPPA, plus app-store age ratings) reviewed by privacy counsel.
5. Before shipping AI/agent features: AI/tech counsel for AI Act Art. 50 duties, third-party AI provider contracts (data processing, no-training clauses, transfers), and an agentic-action policy informed by the Amazon v. Perplexity litigation.
6. Platform distribution: counsel or experienced release manager to confirm Apple (WebKit vs EU alt-engine entitlement), Google Play, Microsoft Store and Windows default-app rules; export-control classification of encryption (US EAR) for app-store questionnaires.
7. Accessibility consultant for an audit (WCAG 2.2 AA, EN 301 549) and a VPAT; EAA counsel only if there is EU consumer e-commerce/subscription.
8. Insurance broker: cyber and tech E&O (inference; no source).
- Needs counsel specifically because the law is unsettled or contested: DPDP phasing conflict (Baker Botts vs Legal500), EU Art. 88b browser-signal fate, agentic-access liability (Amazon v. Perplexity continuing), CRA Class I conformity route and open-source treatment for a company's own fork, and EAA scope for software.

### Gaps
- No source on typical legal/security-audit cost or lead times; no source on specific firm recommendations; no verified list of professional certifications for browser security audits.

---

## Source reliability summary for the report writer
- Primary / official pages actually read: Google Privacy Sandbox blog; European Commission CRA news and CRA reporting pages; Commission DMA page (Apple closure); Commission EAA page; Chromium api_keys.md; Google Safe Browsing usage page; Mozilla trademark policy, bug bounty and Firefox Privacy Notice; Brave privacy policy; Apple alternative-browser-engines and age-rating pages; CPPA and privacy.ca.gov AB 566 pages; FTC COPPA release; ICO and EDPB pages (partial); Slovenia AKOS AI Omnibus FAQ.
- Secondary (law-firm / press) read: Matheson, Skadden, Baker Botts, Hunton, Gibson Dunn, TechCrunch (Mozilla noyb), CyberScoop, Engadget, PPC Land.
- Search-snippet only (lower confidence): The Register (Privacy Sandbox, noyb v Google, Firefox ToU), Orrick/BCLP (AB 566 scope), Google/Gigazine/Apple (Japan MSCA), Legal500 and AZB (DPDP), Freshfields and Goodwin (CRA, AI Act), TUV/EUR-Lex (Implementing Regulation 2025/2392), NBER, Chromium Widevine LICENSE and Metastream issue.
- Known source conflicts: (1) Topics API status (primary Google post says retired; a search summary said continuing); (2) DPDP children/breach/cross-border commencement (Baker Botts 18 months vs Legal500 immediate); (3) CRA reporting platform live-ness on 11 Sep 2026 (Commission says operational; Freshfields snippet said expected that day); (4) AB 566 safe harbor (Hunton says yes; CPPA page does not mention it); (5) Amazon v. Perplexity (CyberScoop says Ninth Circuit paused order; Engadget 4 Aug 2026 says injunction overturned; later status unknown).
