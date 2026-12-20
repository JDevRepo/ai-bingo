# Privacy and GDPR basics for AI Bingo 2027

Research for [#12](https://github.com/JDevRepo/ai-bingo/issues/12). Checked against primary sources on 20 Dec 2026.

> **Not legal advice.** This is a practical reading of the law and the official docs for a small hobby site. Where the sources leave a gap, it says so. For anything that matters a lot to you, ask a lawyer or your Land data protection authority.

## Assumptions

- The operator is **a private individual in Germany**. The site is **non-commercial**: no ads, no fees, no prizes, no sponsorship. German law (TDDDG, DDG, MStV) applies on top of the GDPR because the operator is established in Germany.
- Stack, from [#3](https://github.com/JDevRepo/ai-bingo/issues/3) and [#7](https://github.com/JDevRepo/ai-bingo/issues/7): Next.js on Vercel (Hobby plan), Supabase (Free plan, EU Frankfurt), Supabase anonymous auth for **Guests** (created lazily on the first save), optional Google/GitHub login for **Members**, public display names, Cloudflare Turnstile, and account deletion.
- No analytics or ads yet. If you add them, see [Analytics](#analytics).

**Where this matters:** if the site ever earns money (ads, donations framed as payment, sponsorship) or is run through a company, the Impressum answer changes (see [Impressum](#1-impressum-and-privacy-notice)). The Vercel Hobby terms also stop fitting: Hobby is for "personal or non-commercial use" only ([Vercel Terms §4](https://vercel.com/legal/terms)).

## TL;DR

| Question | Answer |
|---|---|
| Privacy notice (Datenschutzerklärung)? | **Yes, required.** The GDPR's household exemption doesn't cover a public website that collects strangers' data. |
| Impressum? | **Probably not strictly required** for a purely private, non-commercial site (§ 5 DDG covers *geschäftsmäßige* services). Grey zone: **publishing a minimal one is the safe choice.** You need contact details in the privacy notice anyway (Art. 13 GDPR). |
| Consent banner for the Guest session? | **No**, if it is set only when the user saves something and is used only for auth. That is the § 25(2) Nr. 2 TDDDG "strictly necessary for a service the user explicitly asked for" exception. Don't set it on page load. |
| Consent for Turnstile? | **Most likely no.** Bot protection that guards the sign-in system counts as "strictly necessary" in the DSK's view. Disclose it in the notice. Residual risk: Cloudflare also uses the signals for its own purposes. |
| Analytics? | **Consent needed** for any cookie- or storage-based third-party analytics. Vercel Web Analytics is cookieless and aggregated, so it can likely run without a banner. Or skip analytics for v1. |
| Legal basis | Art. 6(1)(b) (providing the game the user signed up for) for Accounts, Cards, Forecasts and display names. Art. 6(1)(f) (legitimate interest) for security logs and Turnstile. |
| DPAs | Supabase: automatic, part of the terms. Cloudflare: the DPA exists, but self-serve acceptance is unclear. **Vercel: its DPA covers only Pro and Enterprise, not Hobby.** This is the biggest gap; see [DPAs](#4-processors-and-dpas). |
| Deletion | Delete the Account, its Cards, its leaderboard entries **and its individual Forecasts**. Keep only aggregated crowd history with no user link. |
| Export | Offer a "Download my data" JSON (Art. 15 and Art. 20). For Guests, the session is their only proof of identity. |

---

## 1. Impressum and privacy notice

### Privacy notice: required

- The GDPR applies to anyone processing personal data, except a natural person acting "in the course of a purely personal or household activity" (Art. 2(2)(c) GDPR). The CJEU reads that exception narrowly. Publishing data on the internet to an indefinite audience falls outside it (CJEU C-101/01 *Lindqvist*, para. 47). A public site where strangers create Accounts and Forecasts is not a household activity. Operator = **controller**.
- Because data is collected from the user, Art. 13 GDPR lists what the notice must contain. Here, collection is by your own site, and through Google/GitHub when users log in.
- The TDDDG requires that information about device storage follow the GDPR's rules ([§ 25(1) TDDDG](https://www.gesetze-im-internet.de/ttdsg/__25.html): "Die Information des Endnutzers und die Einwilligung haben gemäß der Verordnung (EU) 2016/679 zu erfolgen"). So the same notice also covers cookies and local storage.

**What the notice must cover (Art. 13(1)–(2) GDPR), filled in for this site:**

1. Controller's name and contact details (an email is enough for contact, but the name and a postal address are expected). No DPO is needed: Art. 37 doesn't apply to a hobby site.
2. Each purpose with its legal basis (see [§3](#3-legal-basis)):
   - Guest Account and session.
   - Member login via Google/GitHub, and the data received from them: provider user id, email, name, avatar, which Supabase stores in `auth.users` / `auth.identities`. Say that you **never show** the email or provider name.
   - Cards, Forecasts (yes/no + Confidence, with history), and their use in the public crowd probability and its timeline.
   - Public display names and leaderboards: what is public, and that a generated name is used until the user picks one.
   - Turnstile bot protection.
   - Server, auth and API logs.
3. Legitimate interests relied on (Art. 13(1)(d)), for security and abuse prevention.
4. Recipients / processors: Supabase (database and auth, EU Frankfurt), Vercel (hosting and functions), Cloudflare (Turnstile). Google and GitHub are separate controllers for their own sign-in step; link their privacy policies.
5. Third-country transfers (Art. 13(1)(f)):
   - Vercel and Cloudflare are US companies. Vercel says it is certified under the EU-US Data Privacy Framework ([Vercel Privacy Policy](https://vercel.com/legal/privacy-policy)). Cloudflare's DPA relies on the DPF, with SCCs as fallback ([Cloudflare DPA §6](https://www.cloudflare.com/cloudflare-customer-dpa/)).
   - Supabase hosts the data in Frankfurt, but it is a US company with sub-processors. Its DPA includes the 2021 SCCs ([Supabase DPA §12, Schedule 2](https://supabase.com/legal/dpa)).
6. Retention per category (see [§6](#6-retention)), including "empty Guests deleted after 30 days, Guests with data kept until deleted or until the site is retired".
7. Data subject rights: access, rectification, erasure, restriction, portability, objection (for the Art. 6(1)(f) parts), and the right to complain to a supervisory authority. In Germany that is the Land authority for your residence.
8. Whether providing the data is required: it is optional, and browsing needs no Account.
9. No automated decision-making with legal effect (the Dealt Card is random, but has no legal effect). Say "none".
10. Device storage, listed explicitly: the Supabase auth cookie `sb-<project_ref>-auth-token` ([Supabase SSR docs](https://supabase.com/docs/guides/auth/server-side/creating-a-client)), and Turnstile's storage or cookies, if any (see [§2](#2-cookies-local-storage-and-consent)).

Put the notice behind a link in the footer of every page, and next to the save and sign-in actions. Art. 12(1) requires the information to be "easily accessible" and in "clear and plain language". Target audience: English only, matching the site. Writing it in English is fine; German is not required by the GDPR.

### Impressum: grey zone, publish a minimal one

- **§ 5 DDG** (formerly § 5 TMG) applies to "geschäftsmäßige, in der Regel gegen Entgelt angebotene digitale Dienste" ([§ 5 DDG](https://www.gesetze-im-internet.de/ddg/__5.html)). A purely hobby, free, ad-free site is arguably not *geschäftsmäßig*, so § 5 DDG likely doesn't apply.
- **§ 18(1) MStV** requires name and address from every telemedia provider, "die nicht ausschließlich persönlichen oder familiären Zwecken dienen" ([§ 18 MStV](https://www.gesetze-bayern.de/Content/Document/MStV-18); [Medienanstalt NRW explainer](https://www.medienanstalt-nrw.de/fileadmin/user_upload/lfm-nrw/Regulierung/Beschwerde/Infos_kompakt/Infos_kompakt-Impressumspflicht.pdf)).
  - A public game open to everyone, with leaderboards, is **not** "exclusively personal or family", so § 18(1) MStV **probably applies**: name + ladungsfähige address.
  - § 18(2) (a named editorial responsible person) applies only to journalistic-editorial offers. Prediction texts are arguably not that.
- **Recommendation:** publish a short Impressum page with name, a postal address and an email.
  - Privacy tip: some people use a paid address service (Impressum-Service / c/o address) rather than their home address. Courts disagree on whether a pure mailbox is "ladungsfähig", so this is a known grey zone.

---

## 2. Cookies, local storage and consent

### The rule

[§ 25 TDDDG](https://www.gesetze-im-internet.de/ttdsg/__25.html), which implements Art. 5(3) ePrivacy Directive (renamed from TTDSG in May 2024), requires consent for **any** storing of, or access to, information on the user's device. That includes cookies **and** localStorage / sessionStorage / IndexedDB: EDPB [Guidelines 2/2023 on the technical scope of Art. 5(3)](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-22023-technical-scope-art-53-eprivacy-directive_en), v2.0, 16 Oct 2024. Whether you use a cookie or localStorage makes **no** legal difference.

**Exception, § 25(2) Nr. 2:** no consent if storage or access is "unbedingt erforderlich, damit der Anbieter eines digitalen Dienstes einen vom Nutzer ausdrücklich gewünschten digitalen Dienst zur Verfügung stellen kann". There is no balancing test: legitimate interest can't replace consent here.

The German regulators' reading is in the DSK [Orientierungshilfe Digitale Dienste, v1.2, Nov 2024](https://datenschutzkonferenz-online.de/media/oh/OH_Digitale_Dienste.pdf):

- **Rn. 74, 76:** Log-in areas including authentication are *additional* functions. They count as "explicitly wanted" only once the user actually uses them; just opening the site isn't enough.
- **Rn. 78:** "Unbedingt erforderlich" means *technically* necessary, read strictly.
- **Rn. 79–81:** Check when the item is stored, for how long, what it contains (unique IDs need special justification), and who can read it. Long-lived unique IDs are only rarely justified. Regular use across sessions can be assumed "only for a service that requires sign-in" (*anmeldepflichtiger Dienst*, Rn. 80).
- **Rn. 74:** Fraud prevention and IT security components can be counted as part of the basic service.
- **Rn. 83:** "Nutzerorientierte Sicherheitscookies", for example detecting repeated failed logins "und andere ähnliche Mechanismen, die das Login-System vor Missbrauch schützen sollen", can be strictly necessary. A bare "security" label isn't enough. It does **not** cover cookies that protect *third-party* services the user didn't request.

### Applied to AI Bingo

| Storage | Consent? | Why / conditions |
|---|---|---|
| Supabase auth cookie for a **Member** | No | Sign-in the user actively asked for is the textbook exception. Persisting across visits is fine for a service that requires sign-in (Rn. 80). |
| Supabase auth cookie for a **Guest** | **No, if** it is created only on the first save | Lazy Guest creation (#7) fits the DSK reading exactly. The user clicked "save Card" or "submit Forecast", which is the explicit wish (Rn. 76, by analogy to the shopping cart in Rn. 80). The unique ID *is* the function: without it the user can't get their Cards back. **Don't** create Guests or set auth storage on page load. Disclose in the notice that the Guest session persists so the Cards stay reachable. |
| Turnstile | **Probably no** | Protects your *own* sign-up/save from bots (Rn. 74, 83). Cloudflare calls its challenge cookies "strictly necessary" ([Cloudflare cookies](https://developers.cloudflare.com/fundamentals/reference/policies-compliances/cloudflare-cookies/)). Residual risk below. |
| A theme or "dismissed tooltip" preference | No | Use a non-identifying value such as `theme: dark`, not a user ID (Rn. 81). |
| Third-party analytics with cookies/IDs (GA, PostHog with persistence, etc.) | **Yes** | Not part of the basic service. DSK refuses to bless "Reichweitenmessung" without consent in general (Rn. 87–89). |

**Result:** v1 needs **no consent banner** if it has no analytics, no ads, no embeds (YouTube, X embeds) and no third-party fonts loaded from a CDN. Self-host fonts with `next/font`, which does that by default. Clicking a Google/GitHub sign-in button is the user's explicit request, so the provider's own cookies on its own domain are its business.

### Turnstile: residual risk

- Cloudflare is a **processor** for bot detection and a **controller** for "improving Turnstile's bot detection algorithms", based on its own legitimate interest ([Turnstile Privacy Addendum](https://www.cloudflare.com/turnstile-privacy-policy/)).
- Signals collected: IP, TLS fingerprint, User-Agent, sitekey/origin. The page says these are "strictly necessary" and doesn't name a retention period.
- The FAQ says Turnstile can issue a cookie for pre-clearance in SPAs, without naming it ([Turnstile FAQ](https://developers.cloudflare.com/turnstile/frequently-asked-questions/)).
- The access to device information (running the challenge script, fingerprinting) is for your security, which fits Rn. 83. Cloudflare's controller-side reuse is a separate GDPR question (Art. 6(1)(f), and transparency).
- **Mitigation:** render Turnstile **only at the moment of the first save or sign-in**, not on every page. Name it, with Cloudflare's privacy addendum link, in the notice. Some German privacy authors still recommend consent for any Cloudflare script; this note found **no** DSK/EDPB statement on Turnstile specifically.

### Analytics

- **Simplest:** none in v1. Supabase table counts (Cards made, Forecasts) already show how the site is used.
- **If wanted:** [Vercel Web Analytics](https://vercel.com/docs/analytics/privacy-policy) uses no cookies, a request hash that is discarded after 24 h, and aggregated data only. That is the closest match to DSK's "simple counting" example (Rn. 88), so it is plausible without consent. List it in the notice under Art. 6(1)(f), and use `beforeSend` to strip Card ids from URLs if those identify a user. Note the Vercel DPA gap below.
- Anything that stores an ID on the device for analytics needs opt-in consent, with "Reject" as easy as "Accept" (DSK OH, consent section: rejecting must take no more clicks than accepting).

---

## 3. Legal basis

| Processing | Basis (Art. 6(1) GDPR) | Note |
|---|---|---|
| Guest Account, Cards, Forecasts, Member login, display name, leaderboard entries, Dealt Card | **(b)** necessary to perform the user agreement (the game they chose to play) | Needs short Terms of Use, or a "how it works" page that makes the deal clear: Forecasts feed public crowd odds, and Members appear on leaderboards under their display name. Members choose to link a login, and the Main Leaderboard is part of being a Member (#7). |
| Showing the display name publicly | (b) | User-chosen pseudonym; a generated default until then. Block real-name/email defaults (#7 already does). |
| Turnstile, rate limits, auth and API logs, abuse handling | **(f)** legitimate interest in security | Mention the right to object (Art. 21). |
| Optional cookieless analytics | (f) | Or skip. |
| Anything storage-based beyond strictly necessary | **(a)** consent | Not planned. |

Avoid basing the core game on consent. Consent can be withdrawn at any time (Art. 7(3)), which would make the stored Forecasts awkward.

**Children:** if you rely on (b), Art. 8 (age 16 in Germany for consent) doesn't apply directly. Minors' contracts are still a civil-law question. A one-line "intended for users 16+" in the terms is a cheap safeguard.

**Records of processing (Art. 30):** the <250-employee exemption doesn't apply where processing is "not occasional", which is true here. Keep a one-page list (purposes, data, recipients, retention, security). The privacy notice draft is 90% of it.

---

## 4. Processors and DPAs

Art. 28(3) GDPR requires a written contract (DPA) with each processor.

| Provider | Role | DPA status | Action |
|---|---|---|---|
| **Supabase** | Processor (DB, auth, storage), EU Frankfurt | DPA "supplements and forms part of" the ToS; acceptance = execution, including SCCs (§12.2). Sub-processor list with 30-day notice: <https://supabase.com/legal/customer-resources/subprocessor-list> ([Supabase DPA](https://supabase.com/legal/dpa)) | Nothing to sign. Download a PDF of the DPA for your records, and optionally subscribe to sub-processor changes. |
| **Vercel** | Processor for end-user data in your app; controller for its own data ([Privacy Policy](https://vercel.com/legal/privacy-policy)) | **The DPA applies to "Customers who are on Enterprise and Pro plans"** (§1, [Vercel DPA](https://vercel.com/legal/dpa)). The Terms §11.1 say Vercel processes personal information "in accordance with Vercel's Data Processing Addendum", for all users ([Terms](https://vercel.com/legal/terms)). The two documents conflict for **Hobby**. | **Biggest compliance gap.** Options: (1) accept the risk, relying on Terms §11.1 + DPF, and document that decision; (2) minimise what flows through Vercel (DB access is server-side, so request bodies with Forecasts pass through functions, but nothing is stored on Vercel; set the function region to `fra1`); (3) move to Pro ($), or host Next.js elsewhere (e.g. Cloudflare Workers, whose DPA covers self-serve customers). Recommendation for a hobby site: (1) + (2), and say so plainly in the notice. |
| **Cloudflare (Turnstile)** | Processor for bot checks; controller for model improvement | The DPA covers a "Self-Serve Subscription Agreement", effective once "the parties otherwise agreed". DPF plus SCC fallback ([Cloudflare DPA](https://www.cloudflare.com/cloudflare-customer-dpa/)). Whether a free Turnstile account has "agreed" is not explicit. | Check the Cloudflare dashboard for a DPA acceptance option, and keep a copy. |
| **Google / GitHub OAuth** | **Separate controllers** for authenticating their users | No DPA: you are not instructing them, the user is | Link their privacy policies. Request minimal scopes: `openid email profile` (Google), and for GitHub the default `read:user user:email`, or less. |

---

## 5. Data subject rights: Guests vs Members

General rules:

- Answer within **one month** (Art. 12(3)), free of charge.
- Verify identity reasonably (Art. 12(6)). If you genuinely can't identify someone, Art. 11(2) lets you say so, and the rights then don't apply unless they give you identifying info.

### Erasure (Art. 17)

**Members** (#7 already promises "removes all their data and their entries on both leaderboards"). A deletion must remove:

1. `auth.users` row, plus `auth.identities` (provider id, email, name, avatar) and sessions/refresh tokens. Use the Supabase admin `deleteUser`, and make sure app tables have `ON DELETE CASCADE`, or delete them in the same transaction.
2. Profile: display name.
3. All Cards (including discarded ones) and Open/Main Leaderboard entries. Shared links show "Card not found", like discarded Cards.
4. **Forecasts.** The individual Forecast rows and their history are personal data: they are linked to a user id and reveal the user's opinions over time. Options, in order of preference:
   - **a. Aggregate first, then delete.** Store the crowd probability timeline as aggregated snapshots (e.g. a daily `prediction_probability_history(prediction_id, day, weighted_yes, weight_total, n)`). On deletion, delete the user's Forecast rows, and recompute current probabilities from the remaining rows. Past snapshots stay. They are anonymous aggregates, so not personal data (Recital 26). The past timeline stays stable, and **this is the recommended design.**
   - **b. Unlink.** Set `user_id = NULL` on Forecast rows and keep them. This is acceptable only if a row can't be re-linked to the person (no stable pseudonymous id, timestamps coarse enough). Weaker than a., because the sequence of one user's edits stays recognisable.
   - Don't keep Forecasts tied to a user id "because the history needs them". None of the Art. 17(3) exceptions (legal obligation, public interest, legal claims, etc.) fits a hobby game.
5. Logs: Supabase API/DB logs on the Free plan expire after **1 day** ([Supabase logs](https://supabase.com/docs/guides/platform/logs)). `auth.audit_log_entries` lives in your own DB and can contain IPs and user ids, so prune it on a schedule (see [§6](#6-retention)) and on account deletion.
6. Backups: data may linger in provider backups until they rotate out. Say so in the notice ("removed from backups within N days"). The Free plan has no customer-accessible backups, so this is mainly Supabase's own rotation. Confirm in the Supabase dashboard.

**Guests** have the same right. The session is their identity proof, so:

- Offer **"Delete my data"** in the UI for Guests too. It runs the same flow for the current anonymous user.
- After sign-out or cleared storage, the Guest can't prove ownership. Art. 11(2) applies, and the stale-Guest cleanup handles abandoned data.
- **Merge** (#7) deletes the Guest after moving its data. That is fine; mention it in the notice.

### Access and portability (Art. 15, Art. 20)

- Art. 20 applies to processing based on contract or consent, done by automated means. That covers Cards and Forecasts.
- Simplest compliant answer: a **"Download my data" button** returning JSON with:
  - Profile: display name, linked providers, email as stored.
  - Cards: Predictions, created/discarded dates.
  - Leaderboard entries.
  - Full Forecast history.
- It covers Art. 15 copies too. Add the Art. 15 meta-info (purposes, recipients, retention) by linking the privacy notice.
- Available to Guests and Members alike, through their session.

### Rectification / objection

Members can change their display name (rectification). Forecasts are editable until resolution, by design. Objection (Art. 21) applies only to the (f) parts; answering it means explaining why security logging is needed, or deleting the Account.

---

## 6. Retention

Art. 5(1)(e): keep data no longer than needed, and state periods or criteria (Art. 13(2)(a)).

| Data | Suggested retention | Mechanism |
|---|---|---|
| Empty Guest (no Cards, no Forecasts) | 30 days after creation (#7) | Scheduled SQL (pg_cron or the daily keep-alive cron). Supabase "doesn't delete anonymous users automatically" and shows exactly this 30-day query ([Supabase anonymous auth](https://supabase.com/docs/guides/auth/auth-anonymous)). |
| Guest with data | Until deleted by the user, or until the game ends. **Suggest a hard end:** e.g. delete inactive Guests' data by 30 Jun 2028, or "12 months after the 2027 game ends". "Indefinitely" is hard to justify under Art. 5(1)(e). | Same cron. Announce the date in the notice. |
| Member data | Until account deletion, or until the site is retired. Consider the same post-game horizon for inactive Members, with an email warning (you have their email). | — |
| Auth audit log (`auth.audit_log_entries`) | 30–90 days | Cron `DELETE ... WHERE created_at < now() - interval '90 days'`. |
| Supabase platform logs | 1 day (Free plan, provider-controlled) | — |
| Vercel runtime logs | Provider-controlled, short on Hobby | Don't log request bodies or Forecasts in functions. |
| Aggregated probability history | Unlimited | Not personal data. |
| Turnstile signals | Cloudflare doesn't state a period | Disclose as "per Cloudflare's policy". |

---

## 7. Must-dos before launch (checklist)

1. **Privacy notice** page in English covering the Art. 13 list in [§1](#privacy-notice-required), linked in the footer and at save/sign-in.
2. **Impressum** page (name, address, email), recommended under § 18 MStV.
3. **Short Terms / How it works**: Forecasts feed public crowd odds, Members are shown on leaderboards under their display name, 16+, no prizes, data retention end date.
4. **No device storage before an explicit action**: create Guests and load Turnstile only on the first save or sign-in. Check with DevTools that a fresh visit sets no cookies or localStorage. Self-host fonts; no third-party embeds or analytics without consent.
5. **Account deletion** for Members **and** Guests, cascading through all tables. The Forecast design keeps aggregated history only ([§5](#erasure-art-17), option a).
6. **Data export** button (JSON).
7. **Scheduled cleanup jobs**: empty Guests after 30 days, audit-log pruning, end-of-game retention.
8. **DPAs**: save PDFs of the Supabase and Cloudflare DPAs. Decide and document the Vercel Hobby position, and set the function region to `fra1`.
9. **Minimal OAuth scopes**; never display email or provider name (#7).
10. **One-page record of processing** (Art. 30) and a short note on a data-breach plan (Art. 33: notify the Land authority within 72 h if a breach risks users' rights). Supabase RLS + server-only DB access (#3) is your main technical measure (Art. 32).

---

## Uncertainties

- **Vercel Hobby DPA**: the DPA text limits itself to Pro/Enterprise, while the Terms §11.1 refer to the DPA for everyone. No official statement resolves this for Hobby.
- **Cloudflare self-serve DPA**: whether a free Turnstile account has accepted the DPA isn't stated on the DPA page. Check the dashboard.
- **Turnstile and § 25 TDDDG**: no DSK or EDPB statement on Turnstile specifically. The "strictly necessary" reading rests on DSK Rn. 74/83 and Cloudflare's own classification. Cloudflare's controller-side reuse of signals is the weak spot.
- **Persistent Guest session**: DSK Rn. 80 presumes a *single session* unless the service requires sign-in. A Guest is an Account created by an explicit save, so treating it as a sign-in service is reasoned by analogy, not an explicit regulator statement.
- **Impressum**: whether a free hobby game is "exclusively personal" under § 18 MStV is a judgment call. It probably isn't, hence the recommendation to publish one.
- **Supabase auth audit log contents and backup rotation on Free**: not confirmed from docs. Inspect `auth.audit_log_entries` in the project.
- **DSA**: as a host of user content (display names), the EU Digital Services Act could add a contact point and a notice mechanism. Not researched here; likely trivial (a report email).
- Secondary checks: the EDPB 2/2023 local-storage point and the CJEU *Lindqvist* citation come from memory of the primary texts and were not re-fetched for this note.
