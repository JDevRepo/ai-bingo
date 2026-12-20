# Free-tier TypeScript stack options for AI Bingo 2027

Research for [#2](https://github.com/JDevRepo/ai-bingo/issues/2) (map [#1](https://github.com/JDevRepo/ai-bingo/issues/1)). The pick itself is made by the human in [#3](https://github.com/JDevRepo/ai-bingo/issues/3).
Sources were checked on 2026-12-20 against official docs and pricing pages. Pricing changes often, so re-check before committing.

## What the app needs

- Small dataset: the Pool (~100–200 Predictions), Cards (5×5), Forecasts (yes/no + 1–5 Confidence, with every change kept), admin Resolutions, and two leaderboards (Main Leaderboard and Open Leaderboard).
- **Browser-only identity**, so no login is needed, plus **optional Google/GitHub login**. A browser-only user must be able to sign in later and **keep their data** (Cards, Forecasts).
- Leaderboards need social login. The Dealt Card is created when the account is created.
- Free tier only, hosted Postgres or something equivalent, easy deploy, and a free subdomain.
- Scheduled jobs are nice to have: for example, recomputing Bingo odds or leaderboard snapshots, or cleaning up stale anonymous users. Nothing needs to run more than daily.

## The three setups

### A. Next.js on Vercel (Hobby) + Supabase (Free: Postgres + Auth)

| Area | Finding | Source |
|---|---|---|
| Hosting limits | Hobby: 1M function invocations, 4 active-CPU hours, 360 GB-hrs memory, 100 GB Fast Data Transfer, 1M CDN requests per month. | [Vercel Hobby](https://vercel.com/docs/plans/hobby) |
| Exceeding limits | "you will have to wait until 30 days have passed". A paused Hobby team "doesn't resume on its own". | [Hobby](https://vercel.com/docs/plans/hobby), [Fair use](https://vercel.com/docs/limits/fair-use-guidelines) |
| Cold starts | Fluid compute (default for new projects since Apr 2025) cuts cold starts with bytecode caching and "function pre-warming on production deployments". | [Fluid compute](https://vercel.com/docs/fluid-compute) |
| DB limits | Supabase Free: 500 MB database per project, 5 GB egress, 50,000 auth MAU, 2 active projects. | [Supabase pricing](https://supabase.com/pricing) |
| Pausing | "Free projects are paused after 1 week of inactivity." Current docs say you can restore one from Studio for up to 1 year (the 2024 policy was 90 days). | [Pricing](https://supabase.com/pricing), [Project pausing](https://supabase.com/docs/guides/platform/free-project-pausing) |
| Anonymous auth | Built in: `signInAnonymously()`. The user gets the `authenticated` role and an `is_anonymous` JWT claim. The default rate limit is 30 anonymous sign-ins per IP per hour. Supabase recommends CAPTCHA/Turnstile and does **not** auto-delete anonymous users (it gives a SQL cleanup example). With Next.js, use dynamic rendering so one user's data isn't cached and served to another. | [Anonymous sign-ins](https://supabase.com/docs/guides/auth/auth-anonymous) |
| Account linking | `supabase.auth.linkIdentity({ provider: 'google' })`: the user "returns to your app with the identity linked to the same user ID". This needs **manual linking** turned on, which is still marked beta. Because the user ID stays the same, no data migration is needed. | [Convert anonymous user](https://supabase.com/docs/guides/auth/auth-anonymous/convert), [Identity linking](https://supabase.com/docs/guides/auth/auth-identity-linking) |
| Scheduled jobs | Vercel Hobby cron: once per day at most, run "anywhere" within the scheduled hour. Supabase Cron (pg_cron) can run SQL or call HTTP/Edge Functions on schedules from every second to yearly. The cron docs don't say whether it's available on Free. | [Vercel cron](https://vercel.com/docs/cron-jobs/usage-and-pricing), [Supabase Cron](https://supabase.com/docs/guides/cron) |
| Deploy | Git push to Vercel; Supabase is managed. Free subdomain: `*.vercel.app`. | — |
| Lock-in | Medium. The data is plain Postgres you can dump. Auth (GoTrue users, RLS that relies on `auth.uid()`) is Supabase-specific. | — |

### B. Cloudflare Workers (static assets + API) + D1 + Better Auth (self-hosted library)

| Area | Finding | Source |
|---|---|---|
| Hosting limits | Workers Free: 100,000 requests/day, **10 ms CPU per invocation**, 128 MB memory, 50 subrequests. Static asset requests are "free and unlimited". | [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/), [Limits](https://developers.cloudflare.com/workers/platform/limits/) |
| Cold starts | Practically none. Isolates start "around a hundred times faster than a Node process". | [How Workers works](https://developers.cloudflare.com/workers/reference/how-workers-works/) |
| DB limits | D1 Free: 5M rows read/day, 100k rows written/day, 5 GB total storage, 10 DBs. Over the limit, D1 errors until the 00:00 UTC reset. **D1 is SQLite, not Postgres.** It never pauses. | [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/) |
| Anonymous auth | Better Auth `anonymous()` plugin: `authClient.signIn.anonymous()` creates a user with a generated email and starts a session. | [Better Auth anonymous](https://www.better-auth.com/docs/plugins/anonymous) |
| Account linking | `onLinkAccount({ anonymousUser, newUser })` runs when the anonymous user signs in with another method. **You** move the data (Cards, Forecasts) to the new user ID in that callback. The anonymous user is then deleted unless `disableDeleteAnonymousUser: true`. | [Better Auth anonymous](https://www.better-auth.com/docs/plugins/anonymous) |
| D1 support | Native D1 support since Better Auth 1.5: you pass the binding directly. D1 has no interactive transactions, so Better Auth uses `batch()`. CLI migrations for D1 have to run through a Worker endpoint (`getMigrations`, Kysely adapter only). | [Better Auth 1.5](https://better-auth.com/blog/1-5), [Database concepts](https://better-auth.com/docs/concepts/database.mdx) |
| Workers notes | Needs Node compat (on by default from compat date 2026-08-04). No connection pools across requests; use HTTP drivers. Read the client IP from `CF-Connecting-IP` for rate limiting. | [Better Auth Cloudflare guide](https://www.better-auth.com/docs/guides/cloudflare) |
| Scheduled jobs | Cron Triggers: 5 per account on Free, 10 ms CPU each. | [Limits](https://developers.cloudflare.com/workers/platform/limits/) |
| Deploy | `wrangler deploy` or Git integration. Free subdomain `<worker>.<account>.workers.dev`, which Cloudflare describes as meant for "personal or hobby projects". | [workers.dev](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/) |
| Lock-in | Low for auth (an open-source library in your own DB). Medium for the runtime (Workers bindings) and the DB (SQLite dialect, not Postgres). | — |

**Risk:** 10 ms of CPU per request is tight for server-rendering a whole framework, or for computing Bingo odds over many Cards. Waiting on I/O doesn't count toward it. Social login needs no password hashing, but the budget should be tested early.

### C. Next.js on Vercel (Hobby) + Neon (Free Postgres) + Better Auth (self-hosted)

| Area | Finding | Source |
|---|---|---|
| Hosting | Same as A (Vercel Hobby). | above |
| DB limits | Neon Free: 1 GB storage per project (writes blocked past that), 100 CU-hours/project/month, 5 GB egress/project/month, 100 projects. When CU-hours or egress run out, compute is suspended until the next period. | [Neon pricing](https://neon.com/pricing) |
| Sleeping | Scale-to-zero after 5 min idle, "cannot be turned off" on Free. It restarts "typically within a few hundred milliseconds". It does **not** pause for days the way Supabase does. | [Neon pricing](https://neon.com/pricing) |
| Anonymous auth | Use the self-hosted Better Auth `anonymous()` plugin (same as B), against Postgres. **Neon's own Managed Better Auth (Neon Auth) does not list the anonymous plugin** and doesn't let you add plugins, so it doesn't meet the browser-only requirement. | [Neon Auth plugins](https://neon.com/docs/auth/guides/plugins), [Neon Auth overview](https://neon.com/docs/auth/overview) |
| Account linking | Same as B: `onLinkAccount` with a manual data move. | [Better Auth anonymous](https://www.better-auth.com/docs/plugins/anonymous) |
| Scheduled jobs | Vercel Hobby cron: daily at most, within the scheduled hour. | [Vercel cron](https://vercel.com/docs/cron-jobs/usage-and-pricing) |
| Deploy | Git push to Vercel; Neon has a Vercel integration. Subdomain `*.vercel.app`. | — |
| Lock-in | Lowest. Plain Postgres plus an open-source auth library. Only the hosting is Vercel-specific, and Next.js can run elsewhere. | — |

## Side-by-side

| | A: Vercel + Supabase | B: Workers + D1 + Better Auth | C: Vercel + Neon + Better Auth |
|---|---|---|---|
| Postgres | Yes | No (SQLite) | Yes |
| Sleeping/pausing | DB pauses after 1 week idle (needs manual restore) | None | DB sleeps after 5 min, wakes in ~100s of ms |
| Cold starts | Low (Fluid compute) | ~None | Low, plus the Neon wake-up |
| Anonymous auth | Built in | Plugin | Plugin |
| Anon → Google/GitHub | `linkIdentity`, same user ID, no migration (manual linking in beta) | `onLinkAccount`: you migrate rows | `onLinkAccount`: you migrate rows |
| Cron | Daily (Vercel) or pg_cron (Free availability unconfirmed) | 5 triggers, any schedule | Daily (Vercel) |
| Biggest free-tier risk | Week-long inactivity pause; 500 MB | 10 ms CPU/request; SQLite | 1 GB; 100 CU-h |
| Setup effort | Lowest (auth and DB in one dashboard) | Highest (Workers quirks, D1 migrations) | Medium |

## Recommendation (for #3 to decide)

**A (Next.js on Vercel + Supabase)** fits best. It is the only option where anonymous → social linking keeps the same user ID out of the box, so there's no merge code for Cards and Forecasts. It also bundles Postgres, auth, RLS and cron with the least setup, which suits a site that has to ship around 1 Jan 2027. The data fits easily in 500 MB. The one-week inactivity pause won't trigger during a live 2027 season with regular traffic. A daily Vercel cron that queries the DB is a cheap safety net, but check it against Supabase's definition of activity first.

**C** is the fallback if lock-in or the beta status of manual linking matters more. It has more portable auth, but you write the `onLinkAccount` data move. **B** has the best free limits and no sleeping, but SQLite and the 10 ms CPU budget make it the riskiest choice for a quick build.

## Uncertain / not confirmed in primary sources

- Whether Supabase anonymous users count toward the 50k MAU (not stated). It doesn't matter at this scale.
- What `linkIdentity` does when the Google/GitHub identity **already belongs to another user**, for example a user who signed in on a second device first. The docs only cover the email-conflict case: sign in to the existing account and copy the data over. The app needs a merge path for this either way. In setups B and C, `onLinkAccount` covers it by design.
- Whether Supabase Cron (pg_cron) is available on the Free plan: the cron docs don't say.
- What exactly counts as "activity" for Supabase's one-week pause (not on the pages fetched).
- Vercel Hobby's personal/non-commercial clause: the fair-use page loaded without the relevant text. AI Bingo looks non-commercial, but check the [Terms](https://vercel.com/legal/terms#fair-use) if ads or sponsorship are planned.
