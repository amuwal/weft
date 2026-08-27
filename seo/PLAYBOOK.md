# Weft SEO Playbook

The strategy file. Read this first, every run. It changes rarely; `LOG.md` changes daily.

Site: https://getweft.xyz · App Store: https://apps.apple.com/us/app/weft-stay-close/id6770074864
Goal: grow organic traffic. Long-run target 10,000 visits/day — see "Honest expectations".

---

## Diagnosis (as of 2026-08-26) — discovery is SOLVED; the constraint is RANK. Read the top block first

> **🟢 2026-08-17 — THE DISCOVERY PROBLEM IS SOLVED, AND THE SITEMAP WAS NEVER THE ANSWER.**
> Indexed pages went **1 → 10 in 24 hours.** All nine URLs filed through **URL Inspection →
> Request Indexing** on 08-16 now report "URL is on Google — Page is indexed." `/support`, the
> control page nobody requested, still reports "URL is not on Google." Same domain, same sitemap,
> same deploy, same internal links — the only difference is the request. **That is causal:
> Request Indexing did it. Not the sitemap, not IndexNow, not the deploy.**
>
> Google has *still* never successfully read the sitemap, and it did not matter.
>
> **2026-08-19 update — the measurement landed, and the "lagging report" was a misreading:**
> (a) 🟢 **THE NINE PAGES EARN IMPRESSIONS.** Performance → PAGES went **3 rows → 5**:
>     `/52-weeks` (1 impr) and `/vs/clay` (1 impr) — the **first non-homepage impressions in the
>     site's history**. The window now reaches **Aug 16** (DAYS tab), i.e. exactly one eligible
>     day, and 2 of that day's 3 impressions came from the new pages. **The "indexed but
>     worthless" branch is ruled out.** It is still 2 impressions from 2 of 9 pages on 1 day —
>     not evidence of merit. Real read ~**08-22**.
> (b) 🔴 **The Page indexing report is NOT lagging — its data is dated `8/14/26`.** It prints
>     `Last update: 8/14/26` in the top right: five days stale, and **two days before** the 08-16
>     indexing. `Indexed 1` is an accurate picture of **August 14**, not a stale rendering of a
>     newer truth, so it never contradicted the 10-indexed finding. The predicted "catch-up on
>     08-18/19" was derived from an **assumed** 2–3 day lag the report itself contradicts.
>     **Read the report's own `Last update` date before comparing its numbers to anything.**
> (c) The control `/support` is **still unknown to Google after 72h**, still `Referring page:
>     None detected`. GSC Links still reports **1 internal link**. Request Indexing is not merely
>     the *fastest* discovery path here — **it is still the only one.**
> (d) **The Bing technical investigation is CLOSED.** See "Honest expectations" below.
>
> **2026-08-20 update — 🟢 NATURAL DISCOVERY HAS STARTED. Corollary 1 below is now RETIRED:**
> (a) **Indexed 1 → 12** in the aggregate report; `Last update` advanced **8/14 → 8/17**, three
>     days in one. The 08-19 correction was right: the report was showing genuinely pre-event
>     data, and once its window crossed 08-16 it agreed with inspection and then some.
> (b) 🟢 **Two of the twelve were NEVER REQUESTED** — `/feature-requests` and
>     `/feature-requests?lang=ja`, both explicitly skipped on 08-16 as low value. URL Inspection
>     on `/feature-requests` reports **`Referring page: https://getweft.xyz/` (+ the `?lang=ja`
>     and `http://` variants)** — the **first referring page ever reported for any URL on this
>     site.** Crawled Aug 17 02:32, fetch Successful. **The 08-16 root-absolute internal-link
>     deploy worked.** It needed ~24h, and the three runs that looked for it were inspecting a
>     page Google had not yet reached.
> (c) 🟡 **Discovery is partial, not general.** The control `/support` is still unknown to Google
>     four days on. The orphan hypothesis was checked and is **false**: `/support` and
>     `/feature-requests` are linked from the **identical seven files**, homepage included (7 vs
>     11 inbound). The difference is **Google's crawl allocation**, not the link graph — which is
>     what a low-authority domain on a small crawl budget looks like.
> (d) 🟡 **GSC → Links still reports `internal = 1`** and now **contradicts** inspection's three
>     named referring pages. Inspection is more specific and more recent. **Stop reading
>     `internal = 1` as "no internal link has registered."**
> (e) Second eligible day of impressions: **four of nine pages have now surfaced, rotating**
>     (`/52-weeks` + `/vs/clay` on Aug 16, `/vs/folk` + `/vs` on Aug 17). See "Honest expectations."
>
> **2026-08-21 update — the position slide is SOLVED, and discovery turns out not to be sustained:**
> (a) 🟢 **The three-day position slide (11.6 → 12.4 → 13.2 → 13.8) is a mix effect, confirmed by
>     measurement rather than argument.** First per-page position read in the project's history:
>     homepage **12.7**, `/vs/folk` **58.5**, `/vs` **64.0**, everything else 5.0–7.0. The two deep
>     pages carry **12.7% of the position weight on 2.9% of the impressions**, and stripping them
>     puts the site average at **12.36 — exactly the 12.4 recorded on 08-19.** The 08-22
>     investigation trigger is **discharged; do not reopen it on this evidence.**
> (b) 🟡 **Honest residual: the homepage alone drifted 11.6 → 12.7.** Real, ~+1.1, not explained by
>     mix (the rolling window covers ~0.1). Small on a 96-impression base for a brand term on a
>     five-plus same-name SERP. Note it, re-read ~08-25, act only if it keeps moving.
> (c) 🔴 **Natural discovery fired once and STALLED.** `/support` **and** `/feedback` are both
>     still `URL is unknown to Google` with `Referring page: None detected`, five days after the
>     deploy. The 08-20 finding stands — `/feature-requests` really was crawled unrequested — but
>     discovery has not reached one further page in four days. **The accurate statement is
>     narrower than 08-20's: natural discovery works but is not sustained. One page, once.**
> (d) 🔴 **Falling totals are a rolling-window artifact.** 104 → 103 impressions and **5 → 4
>     clicks** — the first click movement since 08-12 — because the window moved to *May 19 –
>     Aug 18* and mid-May days aged off the back. Decomposition exact for a third day.
>     **Do not report this as a decline.**
> (e) ⚠️ **The Page indexing report's `Last update` did not advance** (still `8/17/26`). Its
>     numbers are yesterday's, so it contained no information today. Stale ≠ flat.

> **2026-08-22 update — the first non-brand query, and position 16.3 is NOT a decline:**
> (a) 🟢 **`dex crm alternative` — the FIRST query in this site's history that is not the brand
>     name or a typo of it.** 1 impression, position **61.0**, no click. Eleven runs logged the
>     same four brand rows; this is a categorical first, not an incremental one, and it is the
>     first evidence the `/vs` pages match the *class* of query they were written for.
>     Drilled in: it matched **`/vs`, the hub — not `/vs/dex`.** Recorded, **not acted on** (n=1).
>     Reopen targeting only if a category query recurs and again prefers the hub.
> (b) 🟢 **Aug 19 logged 8 impressions — nearly triple the previous best day of 3** — at average
>     position **45.3**, i.e. from the deep new pages. Per-page deltas sum to exactly +8 with the
>     **homepage flat at 96.** Second day ever where 100% of impressions came from newly-indexed
>     pages. **One day. Aug 18 was 1. Spike, not trend — re-judge in 2–3 days.**
>     Five of nine pages have now surfaced (`/vs/notion` is new, at position 1.0).
> (c) 🔴 **109 impr / 3 clicks / 2.8% CTR / position 16.3 is a ROLLING WINDOW, not a decline.**
>     Decomposition exact for a fourth day: `103 + 8 (Aug 19 in) − 2 (May 19 out) = 109`;
>     `4 + 0 − 1 = 3`. CTR fell because one click left the numerator while 8 impressions entered
>     the denominator. **Do not report this as a decline.**
> (d) 🟢 **Position 16.3 is not the site sinking.** Per-page weight 1789.8 reconstructs the
>     headline (16.12–16.42 brackets GSC's 16.3). **Counterfactual: strip `/vs/folk` and `/vs`
>     and the site averages 12.36 — identical to 08-21's 12.36.** The baseline did not move; the
>     whole step is the two deep pages growing their impression share 2.9% → 8.1%.
> (e) 🟢 **The 08-21 "honest residual" is resolved as noise.** The homepage read 12.7 → **12.8**.
>     The drift did not continue; the 08-25 re-read condition is **discharged**.
> (f) 🔴 **Natural discovery is still one page, once — day 6.** `/support` remains
>     `URL is unknown to Google`, `Referring page: None detected`. 08-21's narrower statement
>     stands: **it works but is not sustained.**
> (g) ⚠️ **The Page indexing report's `Last update` is frozen at `8/17/26` for a THIRD day.**
>     `Indexed 12 / Not indexed 5` is a stale reading, not a flat one. It says nothing about
>     today. Do not infer a plateau. Re-judge when `Last update` passes 8/19.

> **2026-08-26 update — 🟢 THE CONTENT HOLD IS OVER, and the "frozen at 60" reading was wrong:**
> (a) 🟢 **NON-BRAND QUERIES 2 → 5.** `folk crm pricing` **recurred and improved 74.0 → 61.0**,
>     `dex crm alternative` persists for a third run, and `clay vs dex` (61.5) and `folk tool`
>     (60.0) are new. Seven of 126 impressions are now category intent. **Flip condition (a) —
>     "category queries recur across several days" — is MET.** Content resumed today at one page.
> (b) 🟢 **THE DEEP PAGES ARE CLIMBING, WITH THE LINK GRAPH COMPLETELY STATIC.** `/vs` went
>     **59.3 → 47.9** and `/vs/folk` **64.2 → 55.8** in three days. Three consecutive runs recorded
>     these two as pinned at 54–64 and called them "indexed, eligible and invisible." **That reading
>     is now falsified.** Flip condition (b) is *partially* met — `/vs` is out of the 50–60 band, but
>     page 5 is not page 2. 🔴 **Do not over-read it:** nine positions at rank ~50 is worth zero
>     clicks, on 1–15 impressions per page.
> (c) 🟢 **All nine originally-requested pages have now surfaced** (PAGES 7 → 12 rows).
>     `/about` 4.6, `/press` 3.6, `/feature-requests` 8.3, `/vs/dex` 8.0, `/blog/...` 9.0 are new.
> (d) 🟢 **The daily level genuinely stepped up.** Aug 14–23: `1, 1, 3, 3, 1, 8, 3, 8, 3, 10`.
>     08-22 called Aug 19's 8 a spike and 08-23 said it "did not hold" — **both are superseded**;
>     8 has been matched twice more. **Aug 23 is the best day on record on both axes: 10 impressions
>     at position 9.1.**
> (e) 🔴 **Zero clicks on every day from Aug 11 to Aug 23.** Thirteen-plus days. The headline
>     `126 / 1 / 0.8% / 19.2` is rolling-window ageing on the click side, not a decline — but the
>     underlying fact is that impression growth has produced no click at all. **This is the honest
>     headline of the project right now.**
> (f) ⚠️ **THE RECONSTRUCTION METHOD HAS BROKEN — retire the counterfactual.** PAGES rows now sum
>     to **157 against a stated 126 (+31)**, where the gap was +1/+2 for four runs, and the
>     position weight **fails to bracket the reported 19.2** for the first time in five runs.
>     **"Strip `/vs` and `/vs/folk` and the site averages 12.36" is no longer sound and must not be
>     quoted as if it reconciles.** Working hypothesis: GSC dedupes site-level impressions when
>     several URLs of the same site appear in one SERP, and twelve URLs now surface where seven did.
>     Test it by checking whether the gap tracks the surfacing-page count.
> (g) 🟢 **Indexed 12 → 13, and `Last update` unfroze 8/17 → 8/21** after four frozen days — it was
>     lag, not anomaly. The thirteenth page is **`/about?lang=ja`, crawled Aug 21, never requested**:
>     a **second** natural-discovery event. Amend 08-21's "one page, once" to **"twice in ten days,
>     both `?lang=ja`-adjacent"** — still not sustained, still not general. Control `/support` is
>     `URL is unknown to Google` on day 10.
> (h) 🟡 **New, unresolved:** two `?lang=ja` URLs are now *indexed* rather than excluded as
>     alternate-canonical, while the `ja` variant serves byte-identical English. Logged as a
>     duplicate-content question. **Not acted on** — do not "fix" it on one observation.

> **2026-08-28 update — discovery is now FAST and the memory had forked; nothing else moved:**
> (a) 🟢 **`/vs/dex-vs-mesh` was published 08-26, never requested, and was crawled Aug 27 07:14 and
>     indexed — about 24 hours, unaided.** Third natural-discovery event and the **first on a real
>     content page**; the previous two were `?lang=ja`-adjacent. **This retires 08-25's "roughly one
>     new page every four days" rate and its "works the `?lang=ja` tail first" hedge, and it retires
>     Request Indexing as a step for new pages on this site.** Quota deliberately not spent.
> (b) 🟡 **Discovery is fast but still not general.** Control `/support` is `URL is unknown to
>     Google` on day 12, `Referring page: None detected`. Google reaches **new** URLs
>     preferentially; it is not crawling this site breadth-first.
> (c) 🔴 **The 08-26 climb did not continue.** `/vs` 47.9 → 47.5, `/vs/folk` 55.8 → 55.8 over two
>     days. It moved once and has been flat since — 08-26's own warning against over-reading nine
>     positions was correct. **Fifteen consecutive days (Aug 11–25) at zero clicks.**
> (d) 🔴 **The `seo/` memory forked** — `origin/main` `b1f1553` and local `main` `e563c0f` were
>     divergent, so the 08-26 entry was written without sight of 08-24/08-25 and re-derives things
>     they had settled. **Merged 08-28.** Prevention is Runbook rule 0c. **Read the 08-26 entry
>     knowing it is missing two days of context.**
> (e) 🟡 **Queries are byte-identical to 08-26, but the nine rows total only 37 of 133 impressions
>     — ~72% sit below GSC's query-privacy threshold.** Flat queries are therefore **weak** evidence
>     that nothing new is matching. Stop treating the query table as a census.
> (f) ⚠️ **Page indexing `Last update` is frozen at 8/21 for a fourth read (seven days).** 08-25's
>     anomaly condition is met. Proven stale rather than flat by the 08-27 indexing above. Not a
>     site problem; re-judge 08-31.
> (g) 🔴 **The four outreach drafts are unsent on day 4, and links are unchanged for a 15th run.**

> **Two standing corollaries:**
> 1. ~~**Request Indexing is the discovery mechanism on this site.**~~ **RETIRED 2026-08-20 —
>    it was the only path, and it no longer is.** Google now follows internal links from the
>    homepage: `/feature-requests` was indexed without ever being requested, with the homepage
>    named as the referring page. Request Indexing is still the *fastest* path and is still worth
>    spending on a genuinely new or genuinely changed page, but it is no longer a prerequisite for
>    a page existing in the index. Still do not wait on, or debug, the sitemap.
> 2. **The remaining problem is authority, not discovery — but SHARPENED 2026-08-26, because the
>    strong form of this claim was wrong.** Thirteen indexed pages, **zero third-party links for a
>    thirteenth consecutive run.**
>    🟢 **On 08-26, `/vs` moved 59.3 → 47.9 and `/vs/folk` 64.2 → 55.8, four new category queries
>    appeared, five more pages surfaced and daily impressions tripled — all with the link graph
>    completely unchanged.** So links are the lever for getting from page 5 to page 1; they were
>    **not** what was holding these pages at 60. That was youth and under-evaluation, and it
>    resolved on its own with time. Stop attributing every flat reading to missing authority
>    without checking whether the page has simply not been evaluated yet. Only links move that, and none of the link
>    work is agent-executable.
>    🔴 **Sharpened 2026-08-21, and this is the number to quote from now on:** the pages that got
>    indexed rank at **position 58.5 and 64.0** — page six or seven of the results. They are
>    indexed, eligible and served, and effectively invisible. Authority is not an abstraction here;
>    it is the ~50 positions between where these pages sit and where anyone would see them.
>
> ⚠️ ~~**The Page indexing report lags URL Inspection by 2–3 days.**~~ **RETIRED 2026-08-19 —
> the "2–3 day lag" was assumed, and the report itself contradicts it.** The report prints its own
> `Last update` date in the top right and shows genuinely dated data, not a stale rendering of a
> newer truth. **Read that date before comparing its numbers to anything.** It has now been frozen
> at `8/17/26` for three consecutive days (08-20, 08-21, 08-22).
>
> **Correction notice — now three separate false premises, all found the same way.** Each was
> a blocking negative that got recorded once and copied forward without re-testing.
>
> | Believed | For how long | Actually | Disproved |
> |---|---|---|---|
> | Site not indexed / not verified in GSC | 08-10 → 08-11 | Verified all along, under `/u/1/` | 08-12 |
> | Zero referring domains | 08-10 → 08-11 | 33 links from 3 domains | 08-12 |
> | **Bing Webmaster Tools never set up** | **08-11 → 08-15 (5 runs)** | **Live property since ~Aug 5** | **08-16** |
> | **The sitemap file is broken/unreadable** | **08-12 → 08-15 (4 runs)** | **Bing parses it: 15 URLs, 0 errors** | **08-16** |
> | **The sitemap is what blocks discovery** | **08-12 → 08-16 (5 runs)** | **Irrelevant — 10 pages indexed without it** | **08-17** |
> | **Bing indexes faster than Google** | **08-10 → 08-16** | **Bing has crawled 0 pages in 12 days** | **08-17** |
> | **Bing sees "issues preventing indexation" on 3 pages** | **08-17 → 08-18** | **Bing's own Live URL test: "No SEO/GEO issues found"** | **08-18** |
> | **The Page indexing report merely *lags* by 2–3 days** | **08-17 → 08-18** | **Its data is genuinely dated 8/14 — it states so itself** | **08-19** |
> | **Natural discovery is dead; Request Indexing is the ONLY path** | **08-18 → 08-19 (2 runs)** | **`/feature-requests` indexed unrequested, homepage named as referring page** | **08-20** |
> | **The position slide needs investigating as a possible ranking problem** | **08-19 → 08-20** | **Pure mix: two pages at ~60; strip them and it is 12.4 again** | **08-21** |
>
> If you are an agent resuming this work: discard any memory of "the site is invisible to Google,"
> "Bing is not set up," or "the sitemap is malformed." **Before you build a run around a blocking
> negative, spend one minute re-testing it.** Three times now, the blocker was not real.

Measured in GSC on 2026-08-12:

1. **The domain IS verified.** Property `sc-domain:getweft.xyz` exists and is live. It sits under
   the owner's **second** Google account — the console URL is `/u/1/`, not `/u/0/`. The 08-11 run
   checked only `/u/0/` (`amitmuwal@cuon.co.jp`), found no access, and wrongly concluded the
   property had never been created. **Always check `/u/1/` before concluding anything is missing.**
2. **The site IS indexed, and ranking.** Page indexing: **1 indexed**, 4 not indexed.
   Last 90 days: **93 impressions, 5 clicks, 5.4% CTR, average position 12.1.**
3. **The sitemap had never been submitted.** Sitemaps was empty (`0 of 0`) until it was submitted
   on 2026-08-12. Google knew about **5 URLs; `sitemap.xml` lists 15.** Ten pages were never
   discovered. This is the one part of the old diagnosis that was real, and it is now fixed.
4. **Every query is brand or a typo of it.** `weft app` (16 impr), `w0yft` (7), `welft` (1).
   Zero generic category terms.
5. **NOT zero referring domains — that was the third false premise.** GSC Links, read
   2026-08-12: **33 external links from 3 domains** — `apple.com` 28 (the App Store "developer
   website" link, in several languages), **`reddit.com` 3**, `appagg.com` 2. All point at the
   homepage. **Corrected 2026-08-13: the 3 Reddit links are our own self-posts**
   (`u/Cold-Tear-968` in r/apps — 1 upvote, 0 comments — and r/sideprojects). Nobody has
   mentioned Weft on Reddit unprompted. Do not plan outreach around a warm thread that
   does not exist.
6. **Internal links: 1.** Google found exactly one internal link across the entire site. This
   independently corroborates the orphan finding and was the real constraint on crawling.
7. **0 App Store ratings** at ~2.7 months (`userRatingCount: 0`, iTunes Lookup API, 2026-08-12).

### Methodology correction — this caused the error, do not repeat it

**The `WebSearch` tool is not a reliable index check.** Three consecutive runs ran
`site:getweft.xyz`, got back generic `.xyz` TLD marketing pages, and recorded "not indexed."
Returning unrelated results for a `site:` query is the signature of a tool that **does not honour
the `site:` operator at all** — it was never evidence of anything.

**GSC is the ground truth for index state. Read it. Never report index status from `WebSearch`
alone, and never report a number that came from a tool you have not confirmed answers the
question you asked.**

**Third rule, added 2026-08-16: a blank column in a list view is not a measurement.** The GSC
Sitemaps list showed `Last read` empty for four runs and was read as "Google never fetched it."
The **drill-down page for the same sitemap** said `Last read: 8/14/26` — it had fetched and failed
to parse. **Open the detail view before concluding anything from a summary table.**

**Fourth rule, added 2026-08-16: when one engine disagrees with another about the same file,
believe the file.** Bing reads `sitemap.xml` with `Success` / 15 URLs / 0 errors. That single
external fact ended four runs of file debugging. **A second search engine is the cheapest
independent check available — use it early, not last.**

**Second rule, added 2026-08-13: never clear a crawler-access question with a spoofed
user-agent.** `getweft.xyz` sits behind **Cloudflare** in front of Vercel, and Cloudflare
classifies bots by IP and reverse DNS, not by the `User-Agent` string. `curl -A Googlebot`
from the sandbox proves nothing about what real Googlebot sees. The check that actually
settles it is **GSC → URL Inspection → TEST LIVE URL**, which fetches from Google's own
infrastructure.

### What actually follows

The problem was never "Google does not know this site exists." It is:

- **Discovery — worse than "10 of 15 undiscovered," and now measured page by page.** On
  2026-08-16 every page inspected individually returned **"URL is unknown to Google"** with
  `Last crawl: N/A`, `No referring sitemaps detected` and `Referring page: None detected` —
  `/vs`, `/vs/clay`, `/vs/dex`, `/vs/folk`, `/vs/notion`, `/blog/why-another-personal-crm`,
  `/52-weeks`, `/about`, `/press`. The failure is **total**, not partial. Two causes, both now
  addressed: the sitemap never delivered discovery on Google's side, and internal links were
  broken until the 08-16 deploy. All nine were manually pushed into the priority crawl queue.
- **A crowded brand name** — ~~position **12 for the site's own name**~~. ⚠️ **Corrected
  2026-08-22 at the query level: `weft app` reads position 7.5**, materially better than the
  site-wide average and better than the homepage's all-query figure. The "12" was a site-wide
  number read as if it were a brand-query number. The SERP is still crowded — measured on the live
  `weft app` SERP 2026-08-13, and it is worse than "contested": page one is full of **other live
  products called Weft** — `getweft.app` (a wardrobe app, **one TLD from our domain**),
  `letsweft.com` (a Scrumban task manager), Weft.ai (price tracker), Weft: Mind Maps, WEFT FM
  (community radio), Cityweft. Five-plus active same-name products.

  **So the bare term `weft app` is probably not worth fighting for** — most of its volume is not
  looking for this product, and winning it would take authority we will not have for a year.
  Target the **qualified** query instead: `weft personal CRM`, `weft journal app`. On an exact
  `"getweft.xyz"` query the site already ranks **#1** with a correct AI Overview, so the entity
  is understood; what is missing is volume on qualified terms, which is a content-and-links
  problem rather than a brand-defence one.
- **No authority** — as of 08-22, **12 indexed pages and still 0 third-party referring domains
  for an ELEVENTH consecutive run**
  (33 external links: 28 Apple, 3 our own Reddit self-posts, 2 appagg). Indexing was the
  bottleneck; it no longer is. "Crawled - currently not indexed" is Google saying it saw a page
  and did not think it worth keeping. More pages will not fix that; external signals will.

## Priority order

1. ~~Verify GSC + submit the sitemap.~~ **Done** (08-12).
2. ~~Bing Webmaster Tools.~~ **Set up all along, and now CLOSED as a technical thread (08-18).**
   Sitemap `Success` (15 URLs, 0 errors), IndexNow delivered 15/15, 10 URLs submitted 08-17, and
   Bing's **Live URL test returns "URL can be indexed by Bing / No SEO/GEO issues found"** on both
   `/` and `/vs/notion`. Everything testable is green and Bing has still **crawled 0 pages in 13
   days.** No technical fault remains and no agent lever remains — Bing's crawl scheduling is a
   trust judgment, i.e. the same authority problem. **Do not re-submit or re-investigate.**
3. ~~Ship the pending fixes.~~ **Done 08-16** — `origin/main` = `67e587c`, favicon 200, 15/15 live.
4. ~~Watch the indexed count.~~ **ANSWERED 08-17: 1 → 10.** All nine requested pages indexed;
   the unrequested control `/support` is not. Plumbing was never the constraint. **Request
   Indexing is the discovery mechanism here** — use it deliberately for genuinely new or
   genuinely changed pages.
5. **🔴 Links and distribution — now the ONLY lever left.** Work `LAUNCH-KIT.md` top-down. Every
   on-site action an agent can take has been taken. **Updated 2026-08-22: twelve indexed pages
   with zero third-party links rank at 54.5 and 62.2 on the queries they were written for** — the
   two that carry any volume sit on page six or seven and have produced **zero clicks in four
   days**. That ~50-position gap is what "no authority" means concretely. Every item is
   owner-gated; **untouched for eleven runs.**
6. **Keep existing pages factually correct.** Competitor facts decay fast in this category.
7. **🟢 CONTENT RESUMED 2026-08-26 at one page/day — the hold is over.** The 08-22 flip
   condition met limb (a) outright: category queries now recur *and* improve (`folk crm pricing`
   74.0 → 61.0 across three reads, plus three new ones). Limb (b) is moving too: `/vs` left the
   50–60 band. **The ceiling is ONE genuinely new page per day and the bar is a measured query**
   — publish only where GSC already shows demand we have no page for. `/vs/dex-vs-mesh` was
   chosen that way, off the logged `clay vs dex` query. **Do not publish a second page on the
   strength of one good day**, and do not resume batch publishing.

   *(Historical hold reasoning kept below.)*

   **Content last, and still zero. 🔴 The 08-22 reassessment RAN and resolved to HOLD — but the
   reason changed, and the change matters.**

   **08-21's reason was "the pages earn nothing worth having." That is now false.** Five of nine
   have surfaced, they rotate, and on 08-22 one matched a genuine category query
   (`dex crm alternative`, position 61) — the first non-brand query in the site's history.

   **The 08-22 reason is narrower and more useful: the constraint is RANK, not INVENTORY.** The
   two pages carrying volume sit at **54.5 and 62.2** with **zero clicks in four days**. A tenth
   page would now be indexed within a day and would land in the same 50-60 band, adding roughly
   one impression and no clicks. **Publishing cannot move a ranking constrained by zero
   third-party links.**

   🟢 **The flip condition is now SPECIFIC rather than vague** — resume content when either:
   (a) **category queries recur across several days** (08-22 produced the first instance; watch
   for a second), or (b) **any page moves out of the 50-60 band toward page 2-3**. A real
   referring domain also flips it. Absent those, the number stays zero.
   *(Historical reasoning from 08-19/08-20 kept below, since it is what the 08-22 date was set on.)*

   **Content last, and still zero — the evidence is improving but is still two days deep.**
   🟢 **08-19: two of the nine pages earned their first impressions.** 🟢 **08-20: four of nine,
   and they rotate** — `/52-weeks` + `/vs/clay` on Aug 16, `/vs/folk` + `/vs` on Aug 17, with
   both days at 3 impressions against a 0–2 baseline. "Indexed but worthless" is ruled out.
   **Also new on 08-20: a fresh page would now be discovered on its own**, so publishing no
   longer costs a manual Request Indexing filing. That lowers the future cost; it does not
   change that the evidence is 2 days and 8 impressions. **Reassess ~08-22**, when the window
   covers 5–7 post-indexing days. If several pages are still surfacing then, resume at 1/day.

---

## Hard rules

- Never publish an unverified claim about a competitor's price, platform or status. Re-verify
  anything older than ~30 days against the competitor's own page, not a third-party listicle.
- Never write a listicle where Weft wins by default. Biased ranking listicles built for AI
  ingestion have been against Google's spam policy since May 2026.
- Never buy links or citation placements. Never attempt prompt injection or "recommendation
  poisoning."
- Read a community's self-promotion rules before posting. Roughly 39% of the obvious subreddits
  ban it outright, and a ban is permanent and public.
- Never introduce client-side rendering for page content — AI crawlers don't execute JavaScript.
  The i18n layer must keep shipping English defaults inline in the HTML.
- Hard ceiling of 1-2 genuinely new pages per day. While the site is unindexed the right number
  is usually zero.
- **Ask before changing** pricing, product claims, the App Store listing, or the iOS app source
  (`Weft/`, `WeftWidget/`, `WeftTests/`, `project.yml`). The site is `marketing/`.

## Voice

Calm, plain, honest to a fault. Every comparison page says where the competitor is genuinely
better and where Weft's own approach costs you something. No superlatives, no urgency, no
"revolutionary." If a sentence would embarrass you in a year, cut it.

---

## Honest expectations

Compounding daily traffic multiplication is not achievable through SEO. Indexing alone takes
weeks, and this site is starting from zero with no links.

- **Brand search** ("Weft personal CRM") — partly working: 97 impressions in 90 days at position
  11.7. But see the crowded-name finding above: top-3 on the bare word `weft` is **not** the cheap
  win it was recorded as, because five other products carry the name. Qualified brand terms are
  the realistic target.
- **Generic high-intent terms** ("personal CRM iOS") — 6-12 months minimum against Dex and Mesh,
  who have years of links and reviews.
- **"Bing indexes far faster than Google" — measured FALSE for this site on 2026-08-17.** Google
  went 1 → 10 indexed pages in 24 hours off Request Indexing. Bing has had a cleanly parsed
  sitemap since Aug 5, received all 15 URLs via IndexNow on Aug 16, and has **crawled zero pages**
  — its own URL Inspection reads "Discovered but not crawled." The AI-surfaces thesis may still be
  right about *value*, but it is wrong about *speed*, and no run should assume Bing is the quick
  path to first traffic. `llms.txt` and the FAQ JSON-LD are in place regardless.
  🟢 **The 08-17 URL-submission experiment is CLOSED as of 08-18: it produced no crawl.** `/` is
  still "Discovered but not crawled"; `/vs/notion` was discovered 11 Aug and has never been
  fetched. The decisive check was **Bing's Live URL test** — *"URL can be indexed by Bing"* and
  *"No SEO/GEO issues found"* on both pages — which also **disproved** the "issues preventing
  indexation" message that 08-17 flagged as unexplained. Delivery, submission, parsing and
  fetching all work; only the crawl is missing. **That is authority, not plumbing. Stop working
  Bing technically.**

Report flat and down days plainly. Distinguish a one-off spike (a launch, a link) from the
underlying trend.
