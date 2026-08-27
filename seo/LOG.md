# SEO Log

Newest entries at the top. One entry per run. Be specific and be honest about flat days.

---

## 2026-08-28 — 🟢 A BRAND-NEW CONTENT PAGE WAS FOUND AND INDEXED IN 24 HOURS, UNREQUESTED. And the memory had silently forked in two.

Two runs were missed (08-27 did not run; 08-26 was the last). The first thing this run found was
not in GSC at all — it was in git.

### 🔴 FIRST: THE `seo/` MEMORY HAD FORKED, AND EACH HALF WAS MISSING TWO DAYS

`origin/main` = **`b1f1553`** (the 08-26 run) and the owner's local `main` = **`e563c0f`**
("SEO 2026-08-24..25") are **divergent** — `git merge-base --is-ancestor` returns **NO in both
directions**. Both descend from `4b4dda4`.

The mechanism is legible and it is nobody's mistake. The 08-24 and 08-25 runs deliberately wrote
`seo/` to disk **uncommitted** (the standing "no git command may write to `.git`" rule). The owner
committed them later as `e563c0f`. Meanwhile the 08-26 run cloned **GitHub**, where `main` was
still `4b4dda4`, and branched from there — so it never saw the 08-24/08-25 entries and wrote
`b1f1553` on top of the older base.

**Consequence, and it is the reason several of yesterday's conclusions read oddly:** the 08-26
entry re-derives things 08-25 had already settled. It calls `/about?lang=ja` "a **second**
natural-discovery event … amend 08-21's 'one page, once'" — but 08-25 had already established
exactly that, from the indexed-URL drilldown, and had already retired "one page, once." Likewise
08-26's `LAUNCH-KIT`/`BACKLOG` edits do not contain the four drafted outreach emails, which are
the single highest-value open item in the project.

**RESOLVED TODAY.** `seo/2026-08-28` is a true merge of both parents. `LOG.md` now carries
08-26, 08-25, 08-24, 08-23 … in order; `metrics.csv` rows are back in date order; `BACKLOG.md`
unions both blocked-on-owner lists. Nothing was dropped from either side.

**NEW STANDING RULE (Runbook 0c).** Rule 0 says "find the real head of this work, it is usually
not GitHub." That is necessary but **not sufficient** — it makes you pick a winner when the two
heads are *divergent* rather than one being *behind*. **Run the ancestor check in both directions
before branching. If neither contains the other, merge them; do not pick.**

```
git merge-base --is-ancestor <mount-main> <github-main> && echo "mount is contained"
git merge-base --is-ancestor <github-main> <mount-main> && echo "github is contained"
# neither → FORK → merge, never branch from one
```

### 🟢 THE FINDING: `/vs/dex-vs-mesh` WAS DISCOVERED, CRAWLED AND INDEXED WITHOUT BEING REQUESTED

Published **2026-08-26**. **No Request Indexing was ever filed for it** — the 08-26 entry left
that as a next-run to-do, and this run deliberately checked before spending the quota.

URL Inspection, header verified as `https://getweft.xyz/vs/dex-vs-mesh`:

| | |
|---|---|
| Verdict | **URL is on Google — Page is indexed** |
| Last crawl | **Aug 27, 2026, 7:14:25 AM**, Googlebot smartphone |
| Page fetch | Successful · Crawl allowed **Yes** · Indexing allowed **Yes** |
| User-declared canonical | `https://getweft.xyz/vs/dex-vs-mesh` (self) |
| Referring page | None detected *(with the "known from other sources" note)* |
| Breadcrumbs | 1 valid item detected |

**Roughly 24 hours from publish to indexed, on its own.** This is the **third** natural-discovery
event and **the first on a genuine content page** — the previous two (`/feature-requests` Aug 17,
`/about?lang=ja` Aug 21) were both `?lang=ja`-adjacent, which is why 08-25 hedged the finding as
"working the `?lang=ja` long tail first."

**That hedge is now retired, and so is 08-25's rate estimate.** 08-25 put natural discovery at
"roughly one new page every four days." A new page published on 08-26 was crawled on 08-27. The
correct statement is: **a genuinely new, internally-linked content page is now found and indexed
in about a day, without a filing.** Request Indexing has no remaining role for new pages on this
site. **Quota deliberately not spent.**

**Discovery is fast but still not general** — and the control proves it rather than assumes it.
`/support`, inspected this run with the header verified, is **still "URL is not indexed: URL is
unknown to Google"**, `Referring page: None detected`, `Last crawl: N/A`, on **day 12**. So Google
is not crawling this site breadth-first; it is preferentially reaching **new** URLs. A twelve-day-old
utility page linked from the same seven files stays dark while a two-day-old comparison page is
indexed overnight. Keep `/support`, `/feedback`, `/privacy`, `/terms` as the control set.

Real indexed count is therefore **14**, not the 13 the aggregate report prints (see below).

### 🔴 THE FOUR OUTREACH EMAILS ARE STILL UNSENT — DAY 4

Checked directly in Gmail, not inferred. All four drafts created 2026-08-24 22:33 UTC are still
in **Drafts**, and a search of **Sent** for all four recipients returns **nothing**.

| To | Status |
|---|---|
| `info@crm.org` | draft, unsent |
| `hello@yourpond.io` | draft, unsent |
| `hello@blablanote.com` | draft, unsent |
| `support@dextr.app` | draft, unsent |

This is the honest state of the project's only live lever. Sixteen runs have now ended with "links
are the entire story"; the four things that could change that have been one click away for four
days. **Not sent by the agent — sending mail on the owner's behalf is not agent-executable, and
that boundary is correct.**

### 🔴 LINKS UNCHANGED, 15TH RUN

Read directly off GSC → Links: **33 external / 3 domains** (apple.com 28, reddit.com 3 = **our own**
self-posts, appagg.com 2) / **1 internal**. **Zero third-party referring domains.** All 33 point at
the homepage. Fifteen consecutive runs.

### Performance: 133 / 1 / 0.8% / 20.3 — and the daily step-up is holding

Headline (90d, last update 7 hours ago): **133 impressions, 1 click, 0.8% CTR, position 20.3**
(08-26: 126 / 1 / 0.8% / 19.2).

**Decomposition exact for an 8th consecutive run.** The DAYS window advanced Aug 23 → **Aug 25**,
so two days entered: `126 + 3 (Aug 24) + 5 (Aug 25) − 1 (rolloff) = 133`. Clicks flat at 1.

Daily impressions, Aug 16 → Aug 25: **3, 3, 1, 8, 3, 8, 3, 10, 3, 5.**

- Aug 21–25 average **5.8** vs Aug 16–20 average **3.6**. The step-up 08-26 identified is real and
  it held over two more days. It is a step from ~3/day to ~6/day, not a trend line.
- 🔴 **Zero clicks on every single day from Aug 11 to Aug 25 — fifteen consecutive days.** This is
  the honest headline of the project and it has not moved. Impressions have roughly doubled while
  clicks went to zero and stayed there, which is what positions 45–60 produce.

Per-page (position metric enabled, PAGES breakdown, 12 rows):

| Page | Clicks | Impr | Position | vs 08-26 |
|---|---|---|---|---|
| `/` | 1 | 101 | **11.9** | improved from the 12.3–12.8 band |
| `/vs` | 0 | 21 | **47.5** | 47.9 → 47.5, flat |
| `/vs/folk` | 0 | 9 | **55.8** | flat |
| `/about` | 0 | 7 | 4.6 | flat |
| `/vs/clay` | 0 | 6 | 6.5 | +i |
| `/press` | 0 | 5 | 3.6 | flat |
| `/feature-requests` | 0 | 4 | 8.3 | flat |
| `/52-weeks` | 0 | 3 | 7.3 | +i |
| `/vs/dex` | 0 | 3 | 8.0 | flat |
| `/vs/notion` | 0 | 2 | 3.0 | 1.0 → 3.0 |
| `/?lang=ja` | 0 | 2 | 5.0 | flat |
| `/blog/why-another-personal-crm` | 0 | 1 | 9.0 | flat |

🟡 **The 08-26 climb did not continue.** `/vs` 47.9 → 47.5 and `/vs/folk` 55.8 → 55.8 over two
days. 08-26 recorded a nine-position move in three days and warned against over-reading it; that
warning was right. **The deep pages moved once and have since been flat.** `/vs` did keep growing
share — 21 impressions, up from ~15, now 15.8% of the window on 12.6% of the row sum.

🟢 **The reconstruction gap was predicted correctly, and the test came back positive.** 08-26
recorded PAGES rows summing **+31** over the stated total and set the test: *does the gap track the
number of surfacing pages?* Today the surfacing-page count is **unchanged at 12** and the gap is
**+31 again, exactly** (164 rows vs 133 stated). Position weight 2894.9 → **17.65** over 164 rows,
**21.77** over 133 — brackets the reported 20.3. n=2 and the count did not vary, so this is
**consistent with** the SERP-dedupe hypothesis and does not yet confirm it. Keep the test open;
it only becomes informative when the surfacing-page count changes.

### Queries: 9 rows, byte-identical to 08-26 — no new category query in two days

`weft app` 21i/6.6 · `w0yft` 7i/79.6 · `folk crm pricing` 2i/61.0 · `clay vs dex` 2i/61.5 ·
`folk tool` 1i/60.0 · `dex crm alternative` 1i/61.0 · `welft` 1i/77.0 ·
`fullcontact resolve vs bdex identity graph` 1i/92.0 (junk) · `weft` 1i/99.0.

Four real category queries, unchanged in count, impressions **and** position. Note the arithmetic:
the nine rows total **37 impressions against a stated 133**, so **~72% of impressions are below
GSC's query-privacy threshold** and invisible to us. The +7 impressions this run are entirely in
that hidden bucket. **Do not read "queries are flat" as "nothing new is matching" — most of what
matches is not reportable.** That is a limit of the instrument, recorded rather than explained away.

### ⚠️ THE PAGE INDEXING REPORT'S ANOMALY TRIGGER HAS TRIPPED

**Indexed 13 / Not indexed 5** — but `Last update: **8/21/26**`, the **fourth consecutive read at
the same date** (08-24 unfroze it 8/17 → 8/21; 08-25, 08-26 and today all print 8/21). It is now
**seven days stale**.

08-25 set the condition: *"if still 8/21 on 08-27, treat as an anomaly."* It is 08-28. **The
condition is met.** Applying the 08-19 rule this is a **stale** reading, not a flat one — and we
have independent proof it is stale, because `/vs/dex-vs-mesh` was indexed on Aug 27 and the
indexed-URL drilldown still lists the same **13** URLs it listed on 08-25, newest crawl Aug 21.

**What it is not:** it is not evidence of a problem with the site. Every page-level instrument is
green. **Do not act on this.** Record it, and if `Last update` is still 8/21 on **2026-08-31**,
that is a GSC reporting fault worth reporting to Google rather than debugging here. The
drilldown and URL Inspection remain the live instruments.

### App Store: the listing was renamed, and there are still zero ratings

iTunes Lookup, read this run: `trackName` is now **"Weft: Personal CRM Journal"** — it was
**"Weft: Stay Close"** in every prior run — and the version is **1.1.0** (was 1.0.2).

🟢 **This is a good change and it was the owner's to make.** The old name carried no category
term; the new one contains "Personal CRM," which is exactly the class of query `/vs/*` already
matches at position ~60. Not requested by any run, not changed by this one, recorded here because
every prior entry's product-name references are now stale.

🔴 **`userRatingCount` is still 0**, and `userRatingCountForCurrentVersion` is 0, at **~3.2 months**.
Unchanged since the first measurement on 08-12. No SEO action reaches this.

### Fixed: two pages were stamped four months out of date

`marketing/vs/index.html` and `marketing/vs/notion.html` still read **"Updated May 2026"** while
`/vs/clay`, `/vs/dex` and `/vs/folk` read "Updated August 2026." Both were substantively corrected
on 08-11/08-12, `/vs/notion`'s pricing was re-verified against `notion.com/pricing` on 08-23, and
`/vs` gained an in-content link on 08-26. **The May stamp was simply false**, and on a comparison
page a visible freshness date is load-bearing for both readers and answer engines.

Flagged on 08-24 and 08-25 and **correctly left alone both times** — the fix sat inside the owner's
uncommitted 103-path rewrite, and editing someone else's in-flight work is how that work gets lost.
That rewrite has since shipped (`origin/main` advanced through `4b4dda4`), so the file is no longer
contested. Changed to **August 2026** on both. All five comparison pages now agree.

### CONTENT: ZERO PAGES TODAY, and this is a deliberate no rather than a hold

The 08-26 run ended the hold and set the bar: **one page per day maximum, and only where GSC
already shows demand we have no page for.** Applied honestly, that bar is **not met today**:

- The query list is **byte-identical** to two days ago. No new category query appeared.
- Every category query we have already has a page — `folk crm pricing` → `/vs/folk`,
  `clay vs dex` → `/vs/dex-vs-mesh` (shipped 08-26 for exactly this), `dex crm alternative` → `/vs`.
- Fifteen straight days at zero clicks. A tenth comparison page would index overnight — that is
  now proven — and land at ~50, where it would earn impressions and no clicks.

**Publishing today would be publishing because it is a Friday, not because a query asked for it.**
The ceiling is one page per day; the right number today is zero. This is not a reversal of the
08-26 decision — the resumption stands, and the next measured query gets a page.

### Shipped

- `marketing/vs/index.html`, `marketing/vs/notion.html` — freshness stamp May → August 2026.
- `seo/` — the fork merge described above, plus this entry.
- **Not shipped:** no new pages, no sitemap change (page set unchanged at 16), no Request Indexing
  (deliberately — the page it was earmarked for is already indexed), no Bing submission.
- **IndexNow NOT pinged, deliberately.** The stamp fix is committed on `seo/2026-08-28` but is
  **not live** until the owner merges to `main` and Vercel deploys. Announcing an unchanged URL is
  exactly what throttles the key. **Owner: after merging, run**
  `sh marketing/scripts/indexnow.sh /vs /vs/notion` — those two paths only.

### Verified this run

16/16 sitemap URLs return **200** with no redirects (`check-live-urls.sh` PASS — the file is now
16 URLs, up from 15, correctly including `/vs/dex-vs-mesh`). `favicon.ico` 200. `/vs/dex-vs-mesh`
200. GSC read at `/u/1/` throughout; every URL Inspection verdict read off a screenshot with the
inspected URL visible in the header, one URL per round trip.

**Bing deliberately not read.** The 08-18 closure schedules it for ~08-30 and nothing has changed
on our side that Bing could respond to.

### Next run

1. **Did the owner send the four drafts?** Fourth run asking. It is still the only thing that
   changes the trajectory.
2. **Page indexing `Last update`** — if still 8/21 on 08-31, call it a GSC fault, not a plateau.
3. Watch for a **click**. Fifteen days at zero.
4. Watch `/vs` and `/vs/folk` — one move then two flat days. A second move would mean something;
   two more flat days would mean the 08-26 climb was a one-off re-evaluation.
5. The surfacing-page count is the input to the rows-sum test. **Only re-check the +31 gap on a
   run where that count has actually changed.**
6. Content: publish **only** on a new measured query. Do not publish to fill the quota.

---

## 2026-08-26 — 🟢 THE CONTENT HOLD IS OVER: five non-brand queries, and the deep pages are CLIMBING

**Read this line first: the 08-22 flip condition is met on limb (a) outright and limb (b) is moving in
the right direction, so content resumed today after eleven runs at zero.** Non-brand queries went 2 → 5 and the two pages carrying volume moved
*up* ~9 positions each, with links still at zero. Rank is no longer frozen.

**Note on the gap:** no runs on 08-24 or 08-25. This entry covers a three-day window, so every
"delta" below is measured against **08-23**, not yesterday.

### 0. 🟢 HOUSEKEEPING CLEARED — the five-branch memory backlog is gone
`origin/main` is now **4b4dda4**, and it *contains* the owner's local main (`7d4544d` = the 08-23
work). `git merge-base --is-ancestor own/main origin/main` returns YES. All five previously-unpushed
seo branches (08-19 … 08-23) are pushed. The 08-21..08-23 RED flag is **discharged**; today branches
from `origin/main`, which is genuinely newest. No stale git locks present.

The owner also shipped **ten commits of site work** on top (`ee280de`..`4b4dda4`, 33 files): an
agent-readiness package (`agents.md`, `llms-full.txt`, `.well-known/agent-skills/`, `homepage.md`,
`pricing.md`, `404.md`), markdown content negotiation, `index.html` → `home.html` with vercel
routing, and a "Correct website claims and product entitlements" pass.
**Verified live, because a homepage rename is exactly the change that silently breaks a site:**
15/15 sitemap URLs 200 with no redirects, favicon 200, `/` returns 200 with `<title>`, canonical
`https://getweft.xyz/`, one `<h1>`, JSON-LD present, no `noindex`. `/home.html` correctly 308s.
All six new agent files return 200. A default `Accept: */*` request returns **HTML, not markdown** —
the content-negotiation risk is not live. **Nothing is broken.**

### 1. 🟢 INDEXED 12 → 13, and the report finally unfroze
`Last update` advanced **8/17 → 8/21** after four consecutive frozen days. Indexed **13**,
Not indexed 5 (3 reasons). The 08-23 "if still frozen 08-25 treat as anomaly" trigger is
**discharged — it was lag, not anomaly.**

The thirteenth page is **`https://getweft.xyz/about?lang=ja`, crawled Aug 21, never requested.**
That is a **second natural-discovery event**, four days after the first (`/feature-requests`,
Aug 17). Full indexed set (13): `/about?lang=ja`, `/feature-requests?lang=ja`, `/`, `/about`,
`/feature-requests`, `/press`, `/vs/folk`, `/vs/notion`, `/vs/dex`, `/52-weeks`,
`/blog/why-another-personal-crm`, `/vs`, `/vs/clay`.

🟡 **Amend 08-21's "one page, once" to "twice in ten days, both `?lang=ja`-adjacent."** Still not
sustained, and still not general: control `/support` inspected directly today reads
**`URL is unknown to Google`, `Referring page: None detected`, `Last crawl: N/A`** — day 10.
Header verified before recording. `/support` + `/feedback` + `/privacy` + `/terms` held as control.

🟡 **New and unresolved:** `/about?lang=ja` is indexed as its own page while the `ja` variant serves
byte-identical English (the 08-14 finding). Two `?lang=ja` URLs are now *indexed* rather than
excluded as alternate-canonical. Not acted on — logged as a duplicate-content question for a later
run. Do not "fix" it on one observation.

### 2. 🟢 THE HEADLINE: five non-brand queries, up from two
QUERIES went 6 rows → **9**. Non-brand impressions **2 → 7 of 126**:

| Query | Impr | Position | Status |
|---|---|---|---|
| `folk crm pricing` | 2 | **61.0** | recurs, and moved up from 74.0 |
| `clay vs dex` | 2 | 61.5 | **NEW** |
| `folk tool` | 1 | 60.0 | **NEW** |
| `dex crm alternative` | 1 | 61.0 | persists, 3rd run |
| `fullcontact resolve vs bdex identity graph` | 1 | 92.0 | NEW, irrelevant B2B — noise |

Brand: `weft app` 21 impr @ **6.6** (was 15 @ 7.5 — more impressions *and* better position),
`w0yft` 7 @ 79.6, `welft` 1 @ 77.0, `weft` 1 @ 99.0.

**This is a class, not an instance.** 08-22 had one category query and 08-23 had two; today there
are four real ones, one of which recurred across three reads and improved 13 positions. The
playbook's flip condition (a) — "category queries recur across several days" — is **met**.

### 3. 🟢 THE FINDING THAT MATTERS MOST: the deep pages are CLIMBING, with links still at zero
PAGES went 7 rows → **12**, and **all nine originally-requested pages have now surfaced** — the
last three (`/about` 4.6, `/press` 3.6, `/feature-requests` 8.3, `/vs/dex` 8.0,
`/blog/why-another-personal-crm` 9.0) appearing today.

| Page | Impr | Position | vs 08-23 |
|---|---|---|---|
| `/` | 101 (1 click) | 12.0 | 12.8 → **12.0** |
| `/vs` | 15 | **47.9** | 59.3 → **47.9** (−11.4) |
| `/vs/folk` | 9 | **55.8** | 64.2 → **55.8** (−8.4) |
| `/about` | 7 | 4.6 | NEW |
| `/press` | 5 | 3.6 | NEW |
| `/vs/clay` | 5 | 6.4 | 7.0 |
| `/feature-requests` | 4 | 8.3 | NEW |
| `/52-weeks` | 3 | 7.3 | 7.0 |
| `/vs/dex` | 3 | 8.0 | NEW |
| `/vs/notion` | 2 | 3.0 | 1.0 |
| `/?lang=ja` | 2 | 5.0 | 5.0 |
| `/blog/why-another-personal-crm` | 1 | 9.0 | NEW |

**Three straight runs recorded `/vs` and `/vs/folk` pinned at 54–64 and called that "indexed,
eligible and invisible." Both have now moved up roughly nine positions in three days without a
single new referring domain.** `/vs` is out of the 50–60 band. Flip condition (b) — "any page moving
out of the 50–60 band toward page 2–3" — is **partially met**: the direction is right and consistent
across both pages, but page 5 is not page 2.

🔴 **Do not over-read this.** Nine positions at rank ~50 is worth nothing in clicks, the sample is
1–15 impressions per page, and new-page position readings on a small site are volatile. The claim
supported by the data is *"the pages are not frozen,"* not *"the pages are winning."*

### 4. 🔴 THE HEADLINE NUMBERS LOOK WORSE AND THE DECOMPOSITION NO LONGER RECONCILES
**126 impr / 1 click / 0.8% CTR / position 19.2** (was 112 / 3 / 2.7% / 17.8).

Clicks 3 → 1 is **window ageing, not a decline**: DAYS shows **zero clicks on every day from
Aug 11 to Aug 23**, so the two lost clicks are late-May days rolling off the back of the 90-day
window (which now starts 5/24). *There has been no new click in 13+ days* — that is the real
negative, and it is the same negative as yesterday, not a new one.

Impressions: `112 + 8 (Aug 21) + 3 (Aug 22) + 10 (Aug 23) − 7 (rolled off) = 126`.

⚠️ **METHODOLOGY — the reconstruction technique used for the last four runs has broken.** PAGES rows
now sum to **157 impressions against a stated 126 (+31)**; the gap was +1 on 08-20/21 and +2 on
08-22/23. Position-weight 2619 divides to 16.68 (over rows) or 20.79 (over stated) and **does not
bracket the reported 19.2** — the first time in five runs it has failed. Most likely cause: GSC
dedupes site-level impressions when several URLs of the same site appear in one SERP, and the site
now has twelve URLs surfacing instead of seven. **That is a hypothesis, not a finding.**
**Practical rule: the counterfactual ("strip the deep pages and the mean returns to 12.36") is no
longer sound and must not be quoted as if it still reconciles.** Test next run by checking whether
the gap tracks the number of surfacing pages.

Position 19.2 is still mix — `/vs` and `/vs/folk` grew to 19% of impressions while each *improved* —
but say so from the per-page table, not from the arithmetic.

### 5. 🟢 DAILY IMPRESSIONS HAVE GENUINELY STEPPED UP — Aug 19 was not a spike
Aug 14 → 23: **1, 1, 3, 3, 1, 8, 3, 8, 3, 10.**
08-22 called Aug 19's 8 a spike and 08-23 confirmed it "did not hold." **Both readings are now
superseded: 8 has been matched twice more (Aug 21 = 8, Aug 23 = 10).** The last five days average
**6.4** against a 1–3 baseline. This is a level shift, not a spike.

**Aug 23 is the best day on record on both axes: 10 impressions at average position 9.1** — the
first double-digit day and by far the shallowest multi-impression day (Aug 20 was 70.7).

### 6. LINKS UNCHANGED, 13TH RUN — and that is now the interesting part
33 external / 3 domains (apple 28, reddit 3 = ours, appagg 2) / **1 internal**. Zero third-party.
Read directly off the Links report, not inherited.

**This sharpens the standing "authority is the only lever" corollary rather than confirming it.**
Everything that improved this run — 9 positions on two pages, four new category queries, five new
pages surfacing, a 3× step in daily impressions — happened with the link graph **completely static**.
The honest revision: *some* of what was attributed to missing authority was actually pages being
young and under-evaluated, and it resolved on its own with time. Links remain the lever for getting
from page 5 to page 1; they were not the thing holding these pages at 60.

### 7. BING: unchanged, and a NEW instrument read for the first time
Scheduled state-only read (per the 08-18 closure) — 0 clicks / 0 impressions, flat Aug 9–23.
Nothing submitted, nothing investigated. Next ~08-30.

🆕 **First-ever read of Bing's `AI Performance` (BETA) panel** — "Citation sources: Microsoft
Copilots and Partners": **0 total citations, 0 avg. cited pages** over 3 months. This is the natural
instrument for the owner's agent-readiness package and for the AI-surfaces thesis generally.
**Baseline recorded as zero**, which is expected given Bing has crawled 0 pages. Re-read when Bing
crawls anything; it cannot move before then.

### 8. COMPETITOR FACTS RE-VERIFIED against each vendor's own pricing page (2026-08-26)
- **Dex** (`getdex.com/pricing`) — **UNCHANGED, page accurate.** Premium $12/mo, Professional $20/mo,
  7-day free trial, no free plan. New detail not previously logged: plans are tiered by LinkedIn
  connection cap (2,500 / 9,000), research credits (10 / 20 per month), and an Enterprise tier.
- **Mesh** (`me.sh/pricing`) — **matches the page; the owner's 08-24 correction pass was right.**
  Personal free up to 1,000 contacts (credit card required), Pro $10/mo, Team $40/seat/mo,
  14-day Pro trial. Footer reads **"© 2026 Automattic Inc."**, independently corroborating the
  acquisition claim on `/vs/clay`.
- **Folk** (`folk.app/pricing`) — `/vs/folk`'s **"$288/year per member (Standard)" is CORRECT.**
  Standard $24/member/mo billed yearly = $288/yr (or $30 monthly); Premium $48 ($576/yr);
  Enterprise from $80. This matters more than usual: `folk crm pricing` is the query this page
  actually ranks for.
  ⚠️ **Logged, not acted on: folk has no free plan any more.** The plan cards show only Standard /
  Premium / Enterprise plus a 14-day no-card trial, while folk's own meta-description still says
  "Free, Standard or Premium." We make no free-tier claim about folk, so nothing needed fixing.
- 🔴 **One real error found and fixed:** `/vs/clay`'s comparison table still said data lives in
  **"Clay's cloud"** — the stale name, on the page whose entire premise is the rename.

### 9. SHIPPED — content resumes at exactly one page
**`/vs/dex-vs-mesh` — "Dex vs Mesh (formerly Clay): An Outside Comparison."**
Chosen from measurement, not intuition: `clay vs dex` is a real logged query (2 impr, pos 61.5) and
we had no page answering it, and the owner's standing instruction is to reach users of the
established apps. Every figure came from the two vendors' own pricing pages today.

Against the hard rules, deliberately:
- **Not a listicle where Weft wins.** Weft is not one of the two answers. The verdict is four lines
  that pick Dex or Mesh on LinkedIn-depth / free tier / macOS / Android, and Weft appears only in a
  section headed *"this part is about our own app"* which opens by telling the reader to skip it.
- **Conflict of interest disclosed in the first callout**, above the fold.
- **Every price dated in the body** and a closing note telling the reader to re-check the sources.
- **Two honest costs stated** — no LinkedIn import, no enrichment, no web app, no Android — and an
  explicit "the two products above are better than ours" for the breadth case.
- Ambiguity preserved rather than resolved: both vendors show a monthly/annual toggle with a
  discount badge and neither states an annual total, **so no annual figure was computed.**

Also shipped: the `Clay's cloud` → `Mesh's cloud` fix; in-content link from the `/vs` hub; footer
`Compare` link from all seven pages that carry that block; sitemap 15 → 16 URLs with the
`xhtml:link` alternates intact elsewhere; `llms.txt` updated — new page listed, "Clay" → "Mesh
(formerly Clay)", Automattic ownership noted, and **an unverified derived claim removed**
(`Dex ~$144/yr`, which was $12 × 12 while Dex advertises 40% off annual → replaced with the two
figures Dex actually publishes).

Verified before commit: all JSON-LD parses across every HTML file; `sitemap.xml` and `feed.xml`
parse as XML; the new table's 10 rows all have 3 cells; one `<h1>`; no client-side content
rendering.

### 10. What the next run should do
1. **Check whether the PAGES-sum gap (+31) tracks the number of surfacing pages.** If it does, the
   dedupe hypothesis holds and the counterfactual method can be formally retired.
2. **Watch `/vs` and `/vs/folk`.** Two consecutive improvements would make the climb a trend. A
   reversal would mean today's reading was volatility.
3. **A click.** Thirteen days at zero is the honest headline, and no amount of impression growth
   substitutes for it.
4. **`/vs/dex-vs-mesh` is genuinely new, so spend one Request Indexing on it** — filing is still the
   fastest path even though natural discovery now works.
5. Do **not** publish a second page on the strength of one good day.
## 2026-08-25 — 🟢 GSC DOES EXPOSE THE INDEXED-URL LIST. Natural discovery has fired TWICE, not once. And the first outreach is drafted.

Two standing beliefs corrected today, both by looking rather than inferring. And for the first
time in fifteen runs there is outreach sitting somewhere a human can send it.

### 🟢 CORRECTION 1: the indexed-URL list exists, and it answers yesterday's open question

Yesterday's entry recorded *"13th URL identity NOT ESTABLISHED (GSC exposes no indexed-URL list
for a domain property)"*. **That is wrong.** Page indexing → **"View data about indexed pages"**
→ `/index/drilldown?resource_id=…&pages=ALL_URLS` returns an **Examples** table of every indexed
URL with its last-crawled date, and it paginates to the full 13. It works fine on a domain
property. **Eighth inherited blocking-negative to dissolve on re-test** — and the third caused by
not clicking something rather than by anything being broken.

The full indexed set, read directly, sorted by last crawl:

| URL | Last crawled |
|---|---|
| `/about?lang=ja` | **Aug 21** |
| `/feature-requests?lang=ja` | Aug 17 |
| `/` | Aug 17 |
| `/about` | Aug 17 |
| `/feature-requests` | Aug 17 |
| `/press` | Aug 17 |
| `/vs/folk` | Aug 17 |
| `/vs/notion` | Aug 16 |
| `/vs/dex` | Aug 16 |
| `/52-weeks` | Aug 16 |
| `/blog/why-another-personal-crm` | Aug 16 |
| `/vs` | Aug 16 |
| `/vs/clay` | Aug 16 |

= the 9 requested on 08-16, plus `/`, plus `/feature-requests`, `/feature-requests?lang=ja` and
`/about?lang=ja`. **The 13th URL is `/about?lang=ja`.** Open item closed by observation.

### 🟢 CORRECTION 2: natural discovery has fired TWICE. "One page, once" is no longer true.

Four consecutive runs (08-21 → 08-24) carried the finding *"natural discovery works but is not
sustained — one page, once."* The indexed list disproves it. `/about?lang=ja` was **never
requested** and was crawled **Aug 21**, four days after the Aug 17 `/feature-requests` event.

So the correct statement is now: **natural discovery is running at roughly one new page every
four days, and it is working the `?lang=ja` long tail first.** That is slow, but it is a rate,
not a one-off. Practical consequence: a new page will get found without manual filing — the
08-20 read was right and the three runs that narrowed it were over-correcting on the controls.

The controls stay dark and stay useful: `/support`, `/feedback`, `/privacy`, `/terms` appear in
**neither** the 13 indexed **nor** the 5 not-indexed. They are unknown to Google entirely, 9 days
after the internal-link deploy. Known total is 18.

**Also established:** the single **"Crawled – currently not indexed"** page is
`https://getweft.xyz/?lang=ja`, last crawled **May 26 2026**. Not a control page, not a content
page — a homepage language variant. All 5 not-indexed URLs are variants/redirects. Nothing in
that bucket needs fixing.

### 🔴 CLICKS 3 → 1. It is window ageing. Do not report it as a decline.

Headline: **116 impressions / 1 click / 0.9% CTR / position 20.1** (was 119 / 3 / 2.5% / 18.4).

Decomposition, exact for the **7th straight day**, and this time the per-page table proves it
rather than arithmetic alone:

- Window advanced **May 22–Aug 21 → May 23–Aug 22**. Aug 22 entered with **3 impressions, 0
  clicks, position 50.3**. Last update 6h ago.
- Per-page deltas: **homepage −5 impressions and −2 clicks**; `/vs` **+2**; `/about` **+1**.
  Net −2 on the row sum (124 → 122), and the two lost clicks are **entirely on the homepage**,
  on old brand queries, from a day that aged out of the window. Nothing new broke.
- **Every day from Aug 11 to Aug 22 logged zero clicks.** There has not been a new click in
  12 days. That is the real, unflattering statement — not "clicks fell."
- Derived, **not directly observed**: the day that aged off (May 22) carried 6 impressions and
  2 clicks. GSC ignored `start_date`/`end_date` URL params, so the custom range was not read.
  Recorded as derived. May 22 is day 2 after the App Store release, so a small launch bump is
  the plausible source.

**Aug 22 is the third day on record where 100% of impressions came from non-homepage pages**
(after Aug 18 and Aug 19). `/vs` took 2 of the 3.

### Per-page, with position

| Page | Clicks | Impr | Position | vs 08-24 |
|---|---|---|---|---|
| `/` | 1 | 92 | 12.8 | −2c, −5i, 12.3 → 12.8 |
| `/vs` | 0 | 11 | 57.6 | +2i, 54.1 → 57.6 |
| `/vs/folk` | 0 | 8 | 61.6 | flat |
| `/vs/clay` | 0 | 2 | 4.5 | flat |
| `/?lang=ja` | 0 | 2 | 5.0 | flat |
| `/52-weeks` | 0 | 2 | 7.0 | flat |
| `/about` | 0 | 2 | 7.0 | +1i, 3.0 → 7.0 |
| `/vs/notion` | 0 | 1 | 1.0 | flat |
| `/press` | 0 | 1 | 5.0 | flat |
| `/vs/dex` | 0 | 1 | 8.0 | flat |

Position weight 2365.0 over 122 rows = **19.39**; over the stated 116 = **20.39**; GSC reports
**20.1** — bracketed, same as every prior run. Rows-sum gap now **+6** (was +5, +2, +1) —
growing steadily, worth naming but not chasing.

**Counterfactual moved slightly the wrong way.** Strip `/vs` and `/vs/folk` and the site reads
**12.02** (was 11.62 yesterday, 12.36 for the three days before). Cause is legible: homepage
12.3 → 12.8 and `/about` 3.0 → 7.0. The homepage has now printed 12.7, 12.8, 12.8, 12.3, 12.8
across five runs — **it is oscillating in a 12.3–12.8 band, not drifting.** The 18.4 → 20.1
headline step is still the two deep pages: 19 of 122 impressions (15.6%) carrying 47.6% of the
position weight.

### Queries: 8 → 9 rows, but the new one is junk

New: **`fullcontact resolve vs bdex identity graph`** — 1 impression. FullContact Resolve and
BDEX are B2B identity-graph vendors. This is not a personal-CRM query; it is the `X vs Y` pattern
catching an unrelated B2B comparison, almost certainly on `/vs`. **Not filtered to PAGES this
run — the hub match is assumed from the cross-product rule, not verified.** Recorded as
assumption.

So the honest count is **four real category queries, not five**: `dex crm alternative` (4th
consecutive day), `folk crm pricing` (2 impr), `clay vs dex`, `folk tool`. Plus brand: `weft app`
16 → 17, `w0yft` 7, `welft` 1, `weft` 1. Still zero clicks from any of them.

### 🔴 LINKS UNCHANGED, 14TH RUN

33 external / 3 domains (apple 28, reddit 3 = **our own** self-posts, appagg 2) / 1 internal.
**Zero third-party links.** Read directly. Fourteen runs. This is still the entire story and
every other number in this file is downstream of it.

### Page indexing report: FROZEN AGAIN at 8/21

Indexed 13, not indexed 5, composition identical. **Last update 8/21/26 — same as yesterday.**
Applying the 08-19 rule: this is a **stale** reading, not a flat one, and contains no information
about today. It unfroze once (8/17 → 8/21) and has stopped again. If still 8/21 on 08-27, treat
as an anomaly.

### 🟢 THE ACTUAL WORK: four outreach emails drafted, none sent

Fifteen runs of "LAUNCH-KIT is owner-gated" produced zero outreach. The gate is real — creating
accounts, sending mail and posting publicly are all the owner's to do — but *drafting* is not
gated. Four emails now sit in the owner's Gmail **Drafts**, one click from sending:

| To | Subject |
|---|---|
| `info@crm.org` | Correction for your personal CRM roundup — Clay is now Mesh |
| `hello@yourpond.io` | Weft (iOS) for your personal CRM roundup |
| `hello@blablanote.com` | Weft (iOS) for your personal CRM roundup |
| `support@dextr.app` | Weft (iOS) for your "Best Personal CRM Apps in 2026" list |

**Nothing was sent.** Each states where Weft is worse — iOS 26 only, iPhone only, no import, no
reviews — before it states anything good.

The crm.org correction was verified first-hand this run by fetching
`crm.org/crmland/personal-crm`: last updated 19 Jan 2026, **still leads with "Clay" and still
links to `clay.earth`**, comparison chart still says $10/month. So the correction is true and
current, which is the only reason to send it.

### 🔴 The §3b target list was 50% wrong. Fixed.

- **`getdex.com/blog/personal-crm-list/` is DEAD — HTTP 404.** It has been a LAUNCH-KIT target
  since 08-17. Removed.
- **`igeeksblog.com/best-iphone-crm-apps/` is a SALES-CRM roundup**, not a personal-CRM one —
  the list is Zendesk Sell, Zoho, Nimble, Salesmate, Dynamics, Insightly, OnePageCRM, Capsule.
  Dex, Clay/Mesh and Monica are not on it. Category mismatch; re-scoped to a review request.
- Confirmed live and correct: yourpond.io, blablanote.com, intriq.app, dextr.app, crm.org.
- **Five of the seven live roundups are published by direct competitors.** crm.org is the only
  independent one that actually covers this category. That is the shape of the niche and it
  explains why inclusion has been slow: there is almost no neutral press here.

### 🟢 Reddit rules read first-hand for the first time — and r/PersonalCRM is dead

Ten obvious subs ban self-promotion outright, read from each `/about/rules.json`:
r/productivity, r/ADHD, r/Journaling, r/digitalminimalism, r/NoteTaking, r/privacy,
r/simpleliving, r/Anticonsumption, r/selfimprovement, r/Productivitycafe. Several name *app*
promotion specifically and call it a permanent ban. r/NoteTaking bans freemium apps, which
excludes Weft by definition. r/selfhosted is the wrong audience, not just closed: mobile apps are
allowed only as companions to a self-hosted backend, and Weft has none.

**`r/PersonalCRM` — the obvious target — has 9 subscribers and is `restricted` with
`restrict_posting: true`.** Build nothing on it.

**Three subs return zero rules:** `r/CRMSoftware` (12,592), `r/CRM` (56,574),
`r/SideProject` (817,732). And `r/iosapps` is reachable with 10 points of local karma — notably
it **bans AI-wrapped apps**, which makes Weft's no-AI-on-notes stance an asset there.

Two live threads in r/CRMSoftware are worth an honest, disclosed reply; a paste-ready comment is
in LAUNCH-KIT §5. The 2026-07-26 thread contains the clearest switching signal found anywhere: a
user who tried Dex, liked it, will not pay $144/year, and is still looking.

### Competitor intelligence — the switching moment does not exist yet

Checked against primary sources this run:

- **Mesh shipped Android on 2026-08-12** (`library.me.sh/2026/08/12/introducing-mesh-for-android/`,
  corroborated by TechCrunch same day). Nexus AI in early access; ~70% of Mesh customers use it
  for business. **Mesh is moving toward AI and business networking, away from the calm personal
  use case.** That is Weft's opening, but it is positioning drift, not a user-hostile trigger.
- **Mesh pricing unchanged** — Personal free *with credit card* up to 1,000 contacts, Pro
  $10/mo, Team $40/seat/mo. Wayback snapshots at 2026-03-20, 06-06 and 08-18 all match.
- **Mesh privacy policy unchanged** — a diff of the 2026-06-26 and 2026-08-20 snapshots of
  `library.me.sh/knowledge-base/security-and-privacy/` shows **zero text difference**.
- **Dex pricing unchanged** — Premium $12/mo, Professional $20/mo, 7-day trial.
- **Dex's public changelog is 25 months stale** (newest entry July 2024) while it ships monthly
  App Store builds. Anyone checking "is this maintained?" sees 2024.
- **Dex's own team opened an "Opt out of AI Features" request on 2026-08-04**, still Open.
- Dex's public Featurebase board has an **"end-to-end, client-side encryption"** request open
  **13 months** with 11 upvotes, plus open requests for **offline access** and sync-failure
  alerts. All three are things Weft does structurally.

**Stated plainly: there is no price hike, no sunsetting, no forced-AI rollout and no policy
change at either vendor in the last 60 days. Do not manufacture a switching moment.** The
durable angles are the ones that have been true for years — Mesh's card-on-file free tier is its
single most-repeated App Store complaint, and both vendors have review threads about support
non-response.

**No competitor facts were due for re-verification today** (Dex/Mesh 08-12 = 13 days, Folk
08-24, Notion 08-23; the rule is ~30 days). Nothing on the site was changed on the basis of the
above.

### 🟡 Handover: a pricing discrepancy the owner should resolve

The live site advertises a **$2.99/month** option alongside $18.99/year and $39.99 lifetime.
LAUNCH-KIT copy and every prior log entry say only "$18.99/year or $39.99 once". Not changed —
pricing is owner-gated — but the drafted emails deliberately omit the monthly price rather than
state a number that may be stale. **Owner: confirm which tiers are current.**

Also still open from 08-24: `/vs/index.html` and `/vs/notion.html` still stamp *"Updated May
2026"* while clay/dex/folk say August 2026, and both were substantively corrected on 08-11/08-12.

### Crawl Stats — the 08-25 recheck came due, and the arithmetic finally says something

Two dated conditions fell due today. Both handled.

**(a) The internal-link fix recheck (set 08-17, due 08-25).** Read directly:

| | 08-14 | 08-15 | 08-17 | **08-25** |
|---|---|---|---|---|
| Total crawl requests (90d) | 495 | 454 | 486 | **551** |
| 200 / 404 / 301 | 56/19/20 | — | 55/20/20 | **56 / 21 / 19** |
| Discovery | 2% | 2% | 3% | **3%** |
| Avg response | — | 259 ms | 251 ms | **242 ms** |

Crawl requests are up **13% since 08-17** and response time is the best recorded. The 301 share
moved **20% → 19%**.

**That one point is not a shrug — it is what the arithmetic predicts, and it is worth writing the
prediction down properly instead of re-checking blind.** Crawl Stats is a trailing 90-day window
and the root-absolute link deploy is 9 days old. If the fix works perfectly, post-deploy days
contribute zero 301s, so the expected share today is 20% × (81/90) ≈ **18%**. If the fix did
nothing, it stays at **20%**. Observed **19%** sits between and resolves neither — exactly as the
08-17 note warned.

**Set a date the instrument can actually answer.** At 30 days post-deploy (≈ **2026-09-15**) the
predictions separate cleanly: **~13% if working, ~20% if not.** Recheck then, not weekly. The
window does not fully clear the pre-deploy period until ~2026-11-14.

**(b) The page-indexing freeze condition (set 08-23, due 08-25): DISCHARGED, not tripped.** The
condition was "if `Last update` has still not moved on 2026-08-25, treat the freeze itself as the
anomaly." It **did** move — 8/17 → 8/21 on 08-24. The current freeze at 8/21 is only two days old
and is a fresh, unremarkable one. Do not carry the old anomaly trigger forward; the new one is
08-27.

**Also confirmed:** `www.getweft.xyz` shows as a separate host with **4 crawl requests** and
status "No problems", which is the source of the "DNS error <1%" line. Google is trying `www`
because this is a `sc-domain` property, and there is still no `www` DNS record. Impact remains
small; a CNAME to the apex would silence it. Owner's to change. AdsBot is still 34% of crawl —
closed on 08-15, still irrelevant at this volume.

### Nothing shipped to the site

No page changes, no IndexNow ping, no sitemap touch, no re-requests, no content. Controls
preserved. Bing deliberately not read — the 08-18 closure schedules it for ~08-26.

### 🟡 Git: seo/ is uncommitted on disk, by design

`origin/main` has advanced to **4b4dda4** ("Correct website claims and product entitlements") —
the owner shipped the positioning rewrite that 08-24 flagged as undeployed. Local `main` is at
7d4544d and the checkout is on `codex/is-agentic-100` with 85 modified paths.

Per the 08-24 standing rule, **no git command that writes to `.git` was run** — the container
cannot delete files under the mount, so a stranded lock costs the owner a manual `rm`. Yesterday's
and today's `seo/` changes are on disk, uncommitted. Owner:

```
git add seo/ && git commit -m "SEO 2026-08-24..25"
```

Stale files the container cannot remove, still present and still the owner's to delete:
`.git/.wtest`, `.git/objects/maintenance.lock`, `.scratch/w`, `seo/.w`.

### CONTENT: HOLD, ZERO PAGES — and the revised flip condition is still unmet

Both clauses checked. **Clause A (a page reaching position ~11–30 on a non-brand query): NO** —
`/vs` is 57.6 and `/vs/folk` is 61.6, both page 6. **Clause B (first third-party link): NO** —
14th run at zero. Hold stands.

Today does lower the future cost of publishing: natural discovery is confirmed as a *rate*, so a
new page gets found on its own. But finding is not ranking, and a tenth page would land at ~60
next to the others. The four category queries produced zero clicks because positions 54–62
produce zero clicks. **Nothing on this site's to-do list beats one real inbound link, and the
four drafts are the closest anything has come to producing one.**

### Next run

1. Index status from GSC, not WebSearch — the tool ignores `site:` and quoted phrases and its
   negatives are weak evidence only (established 08-12 and 08-17, re-confirmed today).
2. **Did the owner send any of the four drafts?** If yes, that is the lead finding.
3. Bing scheduled re-read (~08-26 per the 08-18 closure).
4. Watch whether natural discovery fires a third time — the rate hypothesis predicts a new
   unrequested URL in the indexed list around Aug 25–26. **The indexed-URL drilldown is now the
   instrument for this.**
5. Page indexing report: if Last update is still 8/21, treat as an anomaly rather than a plateau.

---

## 2026-08-24 — 🟢 TWO MORE CATEGORY QUERIES, THREE MORE PAGES SURFACE, AND THE FIVE-BRANCH BACKLOG IS CLEARED

Three things moved today and one of them had been red for five straight runs.

### 🟢 GREEN, first: every unpushed branch has landed

`origin/main` = `cd1b456`. Every `seo/` branch from 08-12 through 08-23 reports **0 commits ahead
of `origin/main`**, and `origin/seo/2026-08-23` (7d4544d) exists on GitHub. The 08-19 → 08-23
memory — five days that four consecutive runs flagged as at-risk — **is shipped.** Closing that
item loudly because it was opened loudly.

### 🟢 Non-brand queries: 1 → 2 → **4**, and one of them recurred

QUERIES, 90 days, **eight rows** (was six). Window May 22 – Aug 21, 2026; Last update 6h ago.

| Query | Clicks | Impr | Position | |
|---|---|---|---|---|
| weft app | 0 | 16 | 7.4 | brand |
| w0yft | 0 | 7 | 79.6 | brand typo |
| **folk crm pricing** | 0 | **2** | **61.0** | ← was 1 impr @ 74.0 — **recurred and improved** |
| **clay vs dex** | 0 | 1 | 58.0 | ← **NEW** |
| **folk tool** | 0 | 1 | 60.0 | ← **NEW** |
| dex crm alternative | 0 | 1 | 61.0 | persists, 3rd day |
| welft | 0 | 1 | 77.0 | brand typo |
| weft | 0 | 1 | 99.0 | brand |

Four distinct category queries, five impressions, 4.2% of the window. On 08-22 there was one; on
08-23, two. `folk crm pricing` is the first non-brand query to **recur**, and its average position
went 74.0 → 61.0, meaning the second impression landed around ~48.

Note also `weft app` reads **7.4** at query level — the brand term is not the problem.

### 🟢 The 08-22 hub-targeting condition TRIPPED — and the answer is still "no defect"

08-22 set the reopening condition: *"reopen targeting only if a category query recurs and again
prefers the hub."* `clay vs dex` is the second hub-preferring query, so the condition is
technically met. Both new queries were filtered to PAGES individually:

- `clay vs dex` → **`https://getweft.xyz/vs`** (the hub), 1 impr, 58.0
- `folk tool` → **`https://getweft.xyz/vs/folk`** (the specific page), 1 impr, 60.0

With four data points the rule is now legible, and it is a sensible one:

| Query shape | Example | Matched |
|---|---|---|
| Cross-product ("X vs Y", "X alternative") | `clay vs dex`, `dex crm alternative` | `/vs` hub |
| Single-product ("X pricing", "X tool") | `folk crm pricing`, `folk tool` | that product's page |

**Google is matching correctly.** The hub is not cannibalising the specific pages; it is winning
the queries a hub should win. Thread **closed with a reason**, not merely deferred. Do not reopen
on hub-matching alone — reopen only if a *single-product* query starts matching the hub.

### 🟢 PAGES: 7 rows → 10. Three new pages surfaced.

| Page | Clicks | Impr | Position | Δ vs 08-23 |
|---|---|---|---|---|
| `/` | 3 | 97 | 12.3 | 96 impr @ 12.8 — **position improved** |
| `/vs` | 0 | 9 | 54.1 | 6 @ 59.3 |
| `/vs/folk` | 0 | 8 | 61.6 | 6 @ 64.2 |
| `/vs/clay` | 0 | 2 | 4.5 | 1 @ 7.0 |
| `/?lang=ja` | 0 | 2 | 5.0 | — |
| `/52-weeks` | 0 | 2 | 7.0 | — |
| `/vs/notion` | 0 | 1 | 1.0 | — |
| **`/about`** | 0 | 1 | 3.0 | **NEW** |
| **`/press`** | 0 | 1 | 5.0 | **NEW** |
| **`/vs/dex`** | 0 | 1 | 8.0 | **NEW** |

**Eight of the nine pages requested on 08-16 have now earned impressions.** Only
`/blog/why-another-personal-crm` has not. On 08-19 it was two of nine.

Arithmetic, per the standing method: rows sum **124** vs stated total **119** — the systematic gap
is now **+5** (was +2 on 08-23, +1 before). Growing; still not worth chasing, but record it.

Position weight = 2222.8. Over 124 rows = 17.93; over the stated 119 = 18.68. GSC reports **18.4**
— bracketed, as every run since 08-21.

**The counterfactual moved for the first time in four days.** Stripping `/vs` + `/vs/folk` gives
**11.62**, where 08-21, 08-22 and 08-23 all gave exactly 12.36. Two causes, both real: the
homepage improved 12.8 → 12.3, and three new pages entered at 3.0 / 5.0 / 8.0. So the headline
17.8 → 18.4 is still the two deep pages — they now carry **14.3% of impressions but 44.1% of
position weight** — while the underlying baseline **improved slightly for the first time**.

### 🟢 Aug 21 ties the best day on record, at a much better position

DAYS, window advanced Aug 20 → Aug 21:

| Day | Impr | Position |
|---|---|---|
| **Aug 21** | **8** | **31.1** |
| Aug 20 | 3 | 70.7 |
| Aug 19 | 8 | 45.2 |
| Aug 18 | 1 | 64.0 |
| Aug 17 | 3 | 41.0 |
| Aug 16 | 3 | 37.0 |
| Aug 15 | 1 | 2.0 |
| Aug 14 | 1 | 7.0 |
| Aug 13 | 0 | — |
| Aug 12 | 2 | 1.0 |

Aug 21 ties Aug 19's record of 8 impressions **and does it at position 31.1 versus 45.2** — the
best position of any multi-impression post-index day. The six post-index days run
3, 3, 1, 8, 3, 8 = **mean 4.3/day against a pre-index baseline of about 1/day.** That is now
enough days to call it a level shift rather than two spikes.

Headline decomposition, exact for the **sixth** straight day:
119 = 112 + 8 (Aug 21 enters) − 1 (May 20–21 age off). Clicks 3 = 3 + 0 − 0.
CTR 2.5% is the same three clicks over a larger denominator. **Not a decline.**

### 🟢 The Page indexing report unfroze: Indexed 12 → 13

**Last update advanced 8/17/26 → 8/21/26** after four consecutive frozen days. Applying the 08-19
rule (read the date caption before comparing numbers): this is genuinely new data.

- **Indexed 13** (was 12)
- Not indexed **5**, unchanged, identical composition: Page-with-redirect 2, Alternate-canonical 2,
  Crawled-not-indexed 1
- Known total 17 → **18**

**Which URL is the 13th is NOT established.** GSC exposes no indexed-URL list for a domain
property. What *is* established, by individual inspection today, is that it is **none of the
control pages**:

| URL | Verdict today |
|---|---|
| `/support` | URL is unknown to Google · no referring sitemap · Referring page **None detected** · Last crawl N/A |
| `/feedback` | identical |
| `/privacy` | identical |

Each was inspected one-per-round-trip with the header verified, per the 08-17 methodology note.
Recorded as **unknown**, not guessed.

### Natural discovery: day 8, still dark

Both controls remain unknown to Google eight days after the root-absolute internal-link deploy.
The 08-20 finding — `/feature-requests` was genuinely crawled unrequested on Aug 17, with the
homepage named as referrer — still stands, and still has not extended to one further page in five
days. The accurate statement remains the narrow one from 08-21: **natural discovery works but is
not sustained. One page, once.**

### 🔴 LINKS: unchanged for the THIRTEENTH run

Read directly, not inherited: **33 external / 3 domains / 1 internal.**
apple.com 28 · reddit.com 3 (**our own self-posts**) · appagg.com 2. **Zero third-party links.**

Thirteen runs. This is still the entire story, and everything above is what a site does when its
content is right and its authority is zero.

WebSearch for the domain returns nothing for a 12th run — recorded as a **weak** negative only,
since 08-12 and 08-17 established this tool ignores both `site:` and quoted phrases. GSC is the
authoritative instrument and it says indexed.

### Competitor facts — Folk re-verified first-hand (out of turn, deliberately)

Folk was last checked 08-12, so it was not due under the ~30-day rule. Checked anyway because
`/vs/folk` is now the site's **#2 page by impressions** and catches **two** of the four category
queries — a wrong price there is the highest-cost error currently available.

`folk.app/pricing`, read today:

- Standard **$24/member/month billed yearly**, shown on the page as **$288 billed yearly**; or
  **$30/member/month** billed monthly.
- Live `/vs/folk` says *"$288/year per member (Standard)"* — **correct. No change needed.** ✅
- New facts not currently used anywhere: Premium $48/mo yearly ($576 billed yearly), Enterprise
  from $80/mo yearly ($960 billed yearly), trial is **14 days** with **no credit card required**.
- **Ambiguity logged, not asserted:** the pricing page shows no Free plan card, yet the page title
  and a FAQ answer both reference a free plan. Do not claim either way without a better source.

Live-site staleness sweep across `/`, `/vs`, `/vs/clay`, `/vs/dex`, `/vs/folk`, `/vs/notion`:
no `Mac-first`, no `$216`, no `$144/year`, no `Limited trial`. The single `clay.earth` occurrence
is the deliberate mention on `/vs/clay`, still not an href. **Clean.**

15/15 sitemap URLs return 200 with no redirects. App Store `userRatingCount` **still 0** —
v1.0.2, released 2026-05-21 (3.1 months), current version 2026-08-04, min iOS 26.0, free,
`trackName` "Weft: Personal CRM Journal". Confirmed via iTunes Lookup, not carried forward.

### 🔴 NEW: a large uncommitted marketing rewrite is sitting in the working tree, undeployed

The checkout is on branch `codex/is-agentic-100` with **103 modified paths**, including a
positioning rewrite across all five `/vs` pages, `home.html`, `llms.txt`, `llms-full.txt`,
`feed.xml`, `about.html`, `press.html` and both i18n files. The direction is consistent —
"caps at 25 people" → "designed around a small circle", "on-device" → "local by default",
"no account" → "no Weft account", plus explicit CloudKit-sync wording.

**None of it is deployed.** Verified against the live site: `/vs` still serves "caps at 25
people" while the working copy reads "designed around a small circle".

Also untracked, created today ~04:00: `GROWTH-PLAN.md`, `CAROUSEL-PACK.md`, `VIDEO-PACK.md`,
`ASO-KEYWORDS.md`, plus edits to `seo/LAUNCH-KIT.md` (v1.1 release notes; AlternativeTo and
Show HN copy rewritten to the new positioning).

**This run deliberately did not touch `marketing/`.** One real fix was found and is being handed
over rather than made, because editing files in the middle of someone else's uncommitted rewrite
is how you lose their work: `/vs/index.html` and `/vs/notion.html` still stamp
**"Updated May 2026"** while `/vs/clay`, `/vs/dex` and `/vs/folk` correctly say August 2026. The
May stamp is wrong — those pages were substantively corrected on 08-11/08-12 — and a stale
freshness date on a comparison page costs both readers and answer engines. Logged in BACKLOG as a
one-line fix to fold into the rewrite already in flight.

### ⚠️ Git: this container can create files under the repo but cannot delete them

`rm` returns `Operation not permitted` everywhere under the mount, including `.git/`. That is the
direct cause of the stale-lock incidents that ran from 08-12 to 08-19: any git command needing to
release a lock strands it. **No git operations were run after this was established, and nothing
was committed.** `seo/` changes are written to disk and left uncommitted alongside the owner's
other work.

**Three files need deleting by hand on the Mac** (two pre-existing, one mine):

```
.git/index.lock
.git/objects/maintenance.lock
.git/.wtest          ← created by this run's writability probe. My fault; sorry.
.scratch/w           ← same probe
seo/.w               ← same probe
```

**Standing rule for future runs: do not probe writability by creating files under the mount, and
do not run git commands that write to `.git`.** Write the memory files, report, and let the owner
commit.

### Content: HOLD, zero pages — and the flip condition tripped, which must be recorded

The 08-22 condition was: *"category queries recurring across several days, or any page moving
from the 50-60 band toward page 2-3."*

- **Clause one is satisfied.** Four category queries, one recurring across days and improving
  74.0 → 61.0.
- **Clause two is not.** `/vs` 54.1 and `/vs/folk` 61.6 are page 6. Better than 59.3 and 64.2, but
  the same band.

Holding anyway, and the reason is unchanged and better evidenced than yesterday: **inventory is
demonstrably right and rank is the constraint.** Five category queries produced zero clicks
because positions 54–62 produce zero clicks. A tenth page would index within a day and land in
the same band. Rank at this point is bought with external links, of which there are still zero
after thirteen runs.

Revised flip condition, narrower and more useful: **publish when any existing page reaches page
2–3 (position ~11–30) on a non-brand query, or when the first third-party link lands.** Query
recurrence alone is now proven insufficient — it has been satisfied and it changed nothing.

### Nothing shipped to the site

No page changes, therefore no IndexNow ping, no sitemap touch, no re-indexing requests. Only
`seo/` memory changed. Controls preserved — `/support` and `/feedback` deliberately not requested.

**Bing: not read.** The 08-18 closure scheduled the next read for ~08-26 and nothing changed on
our side; reading today would produce a number, not a decision.

**LAUNCH-KIT: still owner-gated, 13th run.** AlternativeTo, Show HN, Product Hunt and the crm.org
email are all publishing actions taken in the owner's name. A scheduled run with nobody present is
not the place to take them. The copy is written and now matches the new positioning.

### Next run

1. Index check; read the **Last update** caption on the Page indexing report before comparing it.
2. Watch whether the Aug 21 level (8 impr @ 31.1) holds — two days at ~8 is a level, one is not.
3. Non-brand query count: 4 today. Track the count and the best non-brand position, not the total.
4. Bing scheduled read (~08-26).
5. Competitor facts due next: Mesh and Dex (~09-11, both verified 08-12).
6. Links: still the only thing that matters.

---

## 2026-08-23 — 🟢 THE SECOND NON-BRAND QUERY ARRIVED, and it matched the right page

The 08-22 run set one condition for its own reversal: *"One is an anecdote; two on different days
is the signal."* Two arrived. And the follow-up question that run left open — whether the `/vs`
hub systematically steals traffic from the specific comparison pages — came back **no**, cleanly.

### 🟢 `folk crm pricing` — second non-brand query, and it matched `/vs/folk`, not the hub

QUERIES, 90 days, six rows (was five):

| Query | Clicks | Impr | Position |
|---|---|---|---|
| weft app | 0 | 15 | 7.5 |
| w0yft | 0 | 7 | 79.6 |
| dex crm alternative | 0 | 1 | 61.0 |
| **`folk crm pricing`** | **0** | **1** | **74.0** |
| welft | 0 | 1 | 77.0 |
| weft | 0 | 1 | 99.0 |

`dex crm alternative` persists in the window and **`folk crm pricing` is new**. That is two
distinct category queries with commercial intent, surfacing on different days, after eleven
consecutive runs of nothing but the brand name and typos of it.

**🟢 The hub-targeting question from 08-22 is ANSWERED and CLOSED.** Query filter → PAGES returns
exactly one row: **`https://getweft.xyz/vs/folk`, 1 impression, position 74.0.** The specific
page, not the hub.

The 08-22 reopening condition was *"if a category query recurs and again prefers the hub,
investigate targeting."* It did not. The two cases differ in a way that makes sense:

- `dex crm alternative` → `/vs` (the hub). An "alternatives" query wants a *list*.
- `folk crm pricing` → `/vs/folk` (the specific page). A "pricing" query wants *one product*.

**Google is matching these sensibly.** There is no targeting defect. Do not reopen this thread
without a genuinely mismatched query.

### 🔴 Aug 19's spike did NOT hold — it was a spike, as suspected

DAYS, window now ends **Aug 20** (advanced one day):

| Day | Clicks | Impr | Position |
|---|---|---|---|
| **Aug 20** | 0 | **3** | 70.7 |
| Aug 19 | 0 | 8 | 45.3 |
| Aug 18 | 0 | 1 | 64.0 |
| Aug 17 | 0 | 3 | 41.0 |
| Aug 16 | 0 | 3 | 37.0 |
| Aug 15 | 0 | 1 | 2.0 |
| Aug 14 | 0 | 1 | 7.0 |
| Aug 13 | 0 | 0 | — |
| Aug 12 | 0 | 2 | 1.0 |
| Aug 11 | 0 | 0 | — |

08-22 asked: *"Re-judge with 2-3 more days."* One day is in, and it is **3, not 8**. Aug 19 was a
one-day spike, in line with Aug 16 and Aug 17. **The underlying daily level is 1-3 impressions.**
Report it that way; do not carry Aug 19 forward as a new baseline. Aug 21 lands next run and
settles it.

Aug 20's position of **70.7** does say the 3 came from the deep pages, not the homepage — so the
newly-indexed pages are producing steadily, just at a very small size.

### 🟡 Headline 112 / 3 / 2.7% / 17.8 — decomposed exactly, for the fifth consecutive day

Window moved May 20–Aug 19 → **May 21–Aug 20**:

```
impressions: 109 + 3 (Aug 20 enters) - 0 (May 20 ages off) = 112  ✓
clicks:        3 + 0                 - 0                   =   3  ✓
CTR:         3/112 = 2.68% ≈ 2.7%                                 ✓
```

Per-page read:

| Page | Clicks | Impr | Position |
|---|---|---|---|
| `/` | 3 | 96 | **12.8** |
| `/vs` | 0 | 6 | 59.3 |
| `/vs/folk` | 0 | 6 | 64.2 |
| `/?lang=ja` | 0 | 2 | 5.0 |
| `/52-weeks` | 0 | 2 | 7.0 |
| `/vs/notion` | 0 | 1 | 1.0 |
| `/vs/clay` | 0 | 1 | 7.0 |

Reconstruction: position-weight **2001.8** over 114 rows = **17.56**, over the stated 112 =
**17.87**. GSC reports **17.8** — bracketed, as on 08-21 and 08-22. (Rows-sum-exceeds-total gap
is +2, unchanged.)

**Counterfactual: strip `/vs` and `/vs/folk` and the site averages 12.36 — identical to 08-21 and
08-22, three days running.** The homepage reads **12.8**, same as yesterday. The site's own
baseline has not moved at all; the 16.3 → 17.8 step is entirely the two deep pages growing their
share (now **10.5% of impressions carrying 37.0% of position weight**, was 8.1% / 29.6%).

**Clicks 5 → 4 → 3 is also the window, not a decline** — those are old clicks ageing off the back.
Stated plainly: **every day from Aug 11 to Aug 20 logged zero clicks.** The site has not earned a
new click in at least ten days. That is the honest headline, and today's good news does not
change it.

### 🟡 Page indexing: `Indexed 12 / Not indexed 5`, `Last update` STILL 8/17/26 — fourth day frozen

Applying the 08-19 rule (read the date before comparing the numbers): **this is a stale reading and
contains no information about today.** Do not infer a plateau. It has now been frozen four
consecutive days, which is itself worth watching — if it has not moved by 08-25, treat that as an
anomaly to investigate rather than a data point to read.

### 🔴 Natural discovery: still one page, once — day 7

Control `/support`, one URL per round trip, header verified against the screenshot:

| Field | Value |
|---|---|
| Verdict | **URL is not on Google** — "URL is unknown to Google" |
| Referring sitemaps | None detected |
| Referring page | **None detected** |
| Last crawl | N/A |

Seven days after the root-absolute internal-link deploy, and three days after `/feature-requests`
was discovered naturally with the homepage named as its referrer, `/support` is still not known to
Google at all. **The 08-21 verdict holds: natural discovery fired once and stalled.** Keep
`/support` unrequested — it is the only instrument measuring this.

### 🔴 Links: 33 external / 3 domains / 1 internal — TWELFTH consecutive run unchanged

apple.com 28, reddit.com 3 (our own self-posts), appagg.com 2. **Zero third-party referring
domains, twelve runs running.** A ninth WebSearch for the domain and the full product name returns
nothing that mentions it; the search again surfaced *Weft Studio* (`id6759333048`, the wardrobe
app), corroborating the crowded-brand finding.

### Competitor facts — the `/vs/notion` flag is cleared

08-22 shipped corrections but left `/vs/notion` explicitly un-re-verified. Checked today against
`notion.com/pricing`:

- Page claims **"$0 (Free plan) / $10 mo Plus"**.
- Notion's own pricing page: **Free $0 per member/month**; **Plus $10 per member/month**, stated
  identically in the plan card and in the full comparison table.

**The claim is accurate as written — no change needed.** One residual, recorded rather than
guessed at: the page carries a "Save up to 20% with yearly" toggle, and the fetched HTML does not
disambiguate whether $10 is the annual-billed or the monthly-billed rate. Our page matches
Notion's own headline figure, which is the defensible position. Same ambiguity class as the Dex
price that 08-22 handled the same way. Logged in BACKLOG, not resolved by invention.

**Live site re-checked directly**, because corrections are worthless if they sit unpushed:
`/vs/clay` and `/vs/folk` both return 200, both serve **Mesh**, `/vs/folk` serves **$288/year**,
and no `Mac-first` remains. The only `clay.earth` string on the live page is inside the sentence
explaining the rename — a mention, not a hyperlink; `me.sh` is the outbound link. **Production is
factually correct and the 08-22 corrections are genuinely deployed.**

### Methodology note — a stale scratch file nearly corrupted this log

Writing this entry via `/tmp/entry.md` failed with `Permission denied`: **a file of that name was
left behind by the 08-22 run, owned by a different uid.** The shell redirect failed, but the
Python step that followed read the path anyway and inserted **yesterday's entry a second time**.
Caught by diffing the result (`grep -c '^## 2026-08-22'` returned 2), reverted with
`git checkout --`, and redone under `.scratch/` inside the clone.

**Rule for future runs: never write scratch files to bare `/tmp`; the sandbox reuses it across
runs with a different uid. Use a path inside your own clone, and check the exit status of the
write before consuming the file.**

### Shipped

**Nothing to the site.** No page changes, therefore no IndexNow ping, no sitemap touch, no
re-requests. `/support` deliberately left unrequested. Only `seo/` memory changed.

### 🔴 The content hold stays — but its reason has now inverted, and this is the run's real finding

For eleven runs the honest position was *"we do not know whether the `/vs` pages have merit."*
**That question is now answered: they work.** Two category queries, two correct page matches, five
of nine pages surfacing, `/vs/notion` matching at position 1.0. The pages are indexed, served,
correctly targeted and factually accurate.

**And they have produced zero clicks in ten days**, because the two that carry any volume sit at
**59.3 and 64.2** — page six or seven.

So the hold is no longer *"the inventory might be wrong."* It is *"the inventory is demonstrably
right and still invisible."* A tenth page would be indexed within a day, would match its query
correctly, would land at 60-75, and would add roughly one impression and no clicks. **Publishing
cannot fix a rank constrained by zero referring domains.** This is a stronger argument for the
launch queue than any previous run has been able to make, because it is no longer a prediction —
it is a measurement.

### Next run

1. **Check Aug 21 in DAYS.** A second reading at 1-3 confirms Aug 19 was noise; anything near 8
   reopens it.
2. **Check QUERIES for a third non-brand query.** Two is a pattern; three, with any of them above
   position 40, would be the first sign rank is moving.
3. **Check whether `Last update` on Page indexing finally moves off 8/17/26** (frozen four days).
4. `/support` stays the control. Do not request it.
5. Crawl Stats recheck for the internal-link fix is due **08-25**. Bing next occasional read
   ~**08-26**. Competitor re-verification due **2026-09-10**.
6. **Five branches now unpushed** — see below. This is the standing risk to the project's memory.

---

## 2026-08-22 — 🟢 FIRST NON-BRAND QUERY IN THE SITE'S HISTORY, and the best day ever recorded

Eleven runs of "100% brand terms and typos, zero generic" ended today. Two genuine firsts, both
small in absolute size and both categorical rather than incremental.

### 🟢 FIRST: a category query with commercial intent — `dex crm alternative`

Performance → QUERIES, 90 days, five rows:

| Query | Clicks | Impressions | Position |
|---|---|---|---|
| weft app | 0 | 15 | 7.5 |
| w0yft | 0 | 7 | 79.6 |
| **`dex crm alternative`** | **0** | **1** | **61.0** |
| welft | 0 | 1 | 77.0 |
| weft | 0 | 1 | 99.0 |

**`dex crm alternative` is the first query in this site's recorded history that is not the brand
name or a typo of it.** Every prior run — eleven of them — logged the same four brand rows. This
one is a category term with buying intent, which is precisely the class of query the `/vs` pages
were written for.

It is **one impression at position 61 with no click.** That is the honest size of it. What makes
it worth writing down is not the magnitude but the *kind*: it is the first evidence that the
comparison pages match something other than the brand. Until today, "do these pages have merit"
had no evidence either way that wasn't a brand query.

**Drilled in (query filter → PAGES): it matched `https://getweft.xyz/vs` — the hub — at 61.0,
not `/vs/dex`, the page actually about Dex.** Recorded as an observation, **not acted on.**
One impression is not a mandate to re-target a page, and this project's own methodology says
so. **Reopening condition: if a category query recurs and again matches `/vs` over the specific
`/vs/<competitor>` page, investigate targeting then.**

### 🟢 SECOND: Aug 19 logged 8 impressions — nearly triple the previous best day

DAYS tab, window now ends **Aug 19** (was Aug 18):

| Day | Clicks | Impr | Position |
|---|---|---|---|
| **Aug 19** | 0 | **8** | 45.3 |
| Aug 18 | 0 | 1 | 64.0 |
| Aug 17 | 0 | 3 | 41.0 |
| Aug 16 | 0 | 3 | 37.0 |
| Aug 15 | 0 | 1 | 2.0 |
| Aug 14 | 0 | 1 | 7.0 |
| Aug 13 | 0 | 0 | — |
| Aug 12 | 0 | 2 | 1.0 |

The best day on record before this was 3. **Aug 19's average position of 45.3 tells you where the
8 came from**: the newly-indexed deep-ranking pages, not the homepage. Per-page deltas confirm it
— `/vs/folk` +3, `/vs` +3, `/52-weeks` +1, `/vs/notion` +1 = **+8, with the homepage flat at 96.**
For the second time (after Aug 18) a day's impressions came entirely from pages that did not exist
in the index a week ago.

**One day. Aug 18 was 1 and Aug 17 was 3, so this is a spike, not a trend** — the 08-21 run
recorded a burst that did not hold, and this could be the same. Re-judge with 2-3 more days.

**A fifth of nine pages surfaced:** `/vs/notion` appears for the first time (1 impression,
position **1.0** — a very specific long-tail match). Surfaced so far: `/vs/folk`, `/vs`,
`/52-weeks`, `/vs/clay`, `/vs/notion`. Still nothing from `/vs/dex`, `/about`, `/press`,
`/blog/why-another-personal-crm`.

### 🟢 Position 16.3 is NOT the site sinking — the baseline is byte-identical to yesterday

Headline: **109 impressions / 3 clicks / 2.8% CTR / position 16.3** (103 / 4 / 3.9% / 13.8
yesterday). Read naively that is a third straight day of decline on every axis. It is not.

**Decomposition, exact for the fourth consecutive day.** The window moved May 19–Aug 18 →
**May 20–Aug 19**:

```
impressions: 103 + 8 (Aug 19 enters) - 2 (May 19 ages off) = 109  ✓
clicks:        4 + 0                 - 1 (May 19 ages off) =   3  ✓
```

CTR fell 3.9% → 2.8% because one click left the numerator while 8 impressions entered the
denominator. **That is a rolling window, not a decline. Do not report it as one.**

**Per-page position read** (the instrument 08-21 introduced):

| Page | Clicks | Impr | Position |
|---|---|---|---|
| `/` | 3 | 96 | **12.8** |
| `/vs/folk` | 0 | 5 | 62.2 |
| `/vs` | 0 | 4 | 54.5 |
| `/?lang=ja` | 0 | 2 | 5.0 |
| `/52-weeks` | 0 | 2 | 7.0 |
| `/vs/notion` | 0 | 1 | 1.0 |
| `/vs/clay` | 0 | 1 | 7.0 |

Reconstruction: position-weight **1789.8** over 111 rows = **16.12**, over the stated 109 =
**16.42**. GSC reports **16.3** — bracketed, same as 08-21. (`http://getweft.xyz/` aged out of
the table; the systematic rows-sum-exceeds-stated-total gap is now +2, was +1.)

**Counterfactual, and it is decisive: strip `/vs/folk` and `/vs` and the site averages 12.36 —
identical to the 12.36 computed on 08-21.** The site's own baseline did not move at all. The
entire 13.8 → 16.3 step is the two deep pages growing their impression share from 2.9% to 8.1%;
they now carry **29.6% of all position weight on 8.1% of impressions**.

**The 08-21 "honest residual" is resolved as noise.** The homepage read 12.7 yesterday and
**12.8 today** — the drift did not continue, so the "re-read ~08-25, act only if it keeps moving"
condition is discharged. Nothing to investigate.

**And a stale claim in PLAYBOOK is now wrong at the query level.** The playbook says "position 12
for the site's own name." At the query level `weft app` reads **7.5**, materially better than
either the site-wide figure or the homepage's all-query average. Corrected below.

### 🟡 Page indexing report: `Indexed 12 / Not indexed 5`, and its `Last update` is STILL 8/17/26

Third consecutive day frozen at **8/17/26** (08-20 advanced it 8/14 → 8/17; 08-21 and today have
not moved). Applying the 08-19 rule — read the date on the report before comparing its numbers —
**this is a stale reading, not a flat one, and it contains no information about today.** Do not
compare 12 to anything or infer that indexing has plateaued. Re-judge when `Last update` passes
8/19.

### 🔴 Natural discovery: still one page, once — day 6

URL Inspection on the control, one URL, header verified against the screenshot:

| URL | Verdict |
|---|---|
| `/support` (control, never requested) | **URL is not on Google — URL is unknown to Google** |

`Sitemaps: No referring sitemaps detected` · `Referring page: None detected` · `Last crawl: N/A`.
**Six days after the root-absolute internal-link deploy.** The 08-20 finding stands unchanged —
`/feature-requests` was genuinely crawled unrequested on Aug 17 with the homepage named as
referrer — but discovery has **not extended to a single further page in the five days since.**
The 08-21 statement remains the correct one: **natural discovery works but is not sustained.**
`/support` was deliberately **not** requested; it is still the only instrument measuring this.

### Links: unchanged for the ELEVENTH run

External **33** — apple.com 28, reddit.com 3 (our own self-posts), appagg.com 2. Internal **1**.
**Zero third-party referring domains.** Read directly today, not inherited.

An eleventh web search for the domain and the app's full name returns **no page anywhere that
mentions this site**. The only hits are competitor roundups already logged as inclusion targets
(`intriq.app`, `getdex.com`) plus the unrelated Weft Studio wardrobe app — which keeps
corroborating the crowded-brand finding.

### Bing: scheduled re-read, no change, nothing done

Per the 08-18 closure this was a state read, not an investigation. Search Performance
**0 clicks / 0 impressions** (08 Aug–18 Aug). Site Explorer → Indexed URLs: **"No data
available."** **Bing has now crawled 0 pages in 17 days** with every testable signal green.
Closure holds. Next occasional read ~08-26. Nothing submitted, nothing re-investigated.

### Verified this run, not carried forward

- `check-live-urls.sh`: **15/15 return 200**, no redirects. `favicon.ico` 200.
- iTunes Lookup: `trackName` **`Weft: Personal CRM Journal`** unchanged, **`userRatingCount: 0`**,
  `averageUserRating: 0`, v1.0.2, released 2026-05-21, current version 2026-08-04,
  `minimumOsVersion: 26.0`, Free. **Three months, still zero ratings.**

### The 08-22 content decision: HOLD — but the reason has changed

Today was the scheduled reassessment date. **Verdict: still zero new pages.** The reason is no
longer the 08-21 reason and that matters.

**08-21's reason was "the pages earn nothing worth having."** That is now false — five of nine
have surfaced, they rotate, and one has matched a genuine category query.

**Today's reason is narrower and more useful:** the constraint the data points at is **rank, not
inventory.** The two pages carrying real volume sit at **54.5 and 62.2** — page six or seven of
results — and have produced **zero clicks in four days.** A tenth page would now be indexed within
a day (discovery is cheap since 08-20) and would land in the same 50-60 band, adding roughly one
impression and no clicks. Publishing cannot move a ranking constrained by **zero third-party
links**, which is unchanged for eleven runs.

**The evidence that would flip this** is now specific rather than vague: category queries
recurring across several days, or any page moving from the 50-60 band toward page 2-3. Today
produced one instance of the former. **Watch for a second.**

### Shipped

**Nothing to the site.** No page changes, so no IndexNow ping, no sitemap touch, no re-requests,
and `/support` deliberately left unrequested. Only `seo/` memory changed.

### 🔴 FOUR branches now unpushed

`seo/2026-08-19` (9591970), `seo/2026-08-20` (8102301), `seo/2026-08-21` (6faeb5c) and today's all
exist **only in the owner's local checkout**. GitHub `main` is still **716d524** — the 08-18 work.
All four touch `seo/` only, so **production is current and nothing site-facing is at risk**; what
is at risk is **four days of memory**, including two of the three most informative findings this
project has produced (natural discovery firing, and today's first non-brand query).

🟢 **Housekeeping cleared:** both stale locks are gone — no `.git/index.lock` and no stranded
`refs/heads/seo/*.lock`. Reported for seven straight runs before the owner cleared them.

### Next run

1. **Read QUERIES first, before anything else.** The one live question is whether a **second**
   non-brand query appears. One is an anecdote; two on different days is the signal that flips
   the content hold.
2. **Do not read headline position as a verdict.** Enable Average position and read the PAGES
   breakdown; recompute the counterfactual without `/vs/folk` and `/vs`. It has been 12.36 two
   days running.
3. **Check whether Aug 19's 8 impressions held.** If the next two days are back at 1–3, it was a
   spike. If they hold near 8, the newly-indexed pages are compounding and that is real news.
4. Check whether the Page indexing report's `Last update` has finally moved off `8/17/26`.
5. `/support` stays the control. Do not request it.
6. Crawl Stats recheck for the internal-link fix is due **08-25** (90-day window needs time).
   Competitor re-verification due **2026-09-10**. Bing next occasional read ~**08-26**.

---

## 2026-08-21 — The position slide is SOLVED, a day early: it is two pages ranking at ~60, not the site sinking

Three eligible days of impressions now, and the first per-page position read in this project's
history. It answers the question 08-20 scheduled for 08-22 and it answers it cleanly.

### 🟢 THE FINDING: per-page position, measured for the first time. The mix hypothesis is confirmed.

Prior runs recorded a three-day slide — **11.6 → 12.4 → 13.2 → 13.8** — and attributed it to
"mix" (new pages entering the mean at deep positions) while flagging that this was a *hypothesis*
with an 08-22 trigger to investigate properly. The decisive instrument was never run: **enable the
Average position metric, then read the PAGES breakdown.** Done today.

| Page | Clicks | Impressions | **Position** |
|---|---|---|---|
| `https://getweft.xyz/` | 4 | 96 | **12.7** |
| `https://getweft.xyz/?lang=ja` | 0 | 2 | 5.0 |
| **`https://getweft.xyz/vs/folk`** | 0 | 2 | **58.5** |
| `https://getweft.xyz/52-weeks` | 0 | 1 | 5.0 |
| `http://getweft.xyz/` | 0 | 1 | 7.0 |
| `https://getweft.xyz/vs/clay` | 0 | 1 | 7.0 |
| **`https://getweft.xyz/vs`** | 0 | 1 | **64.0** |

The weighted mean reconstructs the headline exactly: position-weight **1429.2** over **104**
row-impressions = **13.74**, over the stated 103 = **13.88**. GSC reports **13.8**. Consistent.

**The two deep pages carry 12.7% of the position weight on 2.9% of the impressions.**
`/vs/folk` (58.5) and `/vs` (64.0) contribute 181 of 1429 position-points from 3 impressions.

**The counterfactual is the clincher.** Strip those two rows and the site average is **12.36** —
which is, to one decimal, **exactly the 12.4 recorded on 08-19**. The entire slide from 12.4 to
13.8 is two pages appearing at position ~60. Nothing is sinking.

🟢 **The 08-22 investigation trigger is discharged. Do not open it again on this evidence.**

### 🟡 The honest residual: the homepage itself drifted 11.6 → 12.7

Not everything is mix. On 08-18 the site was essentially homepage-only and averaged **11.6**;
the homepage alone today reads **12.7**. That is a real **+1.1** move that the mix effect does not
explain, and the rolling window only accounts for ~0.1 of it (two mid-May impressions at position
~5 aged off a 98-impression base).

Stated plainly so it is not oversold in either direction: **+1.1 on a ~96-impression base for a
brand term on a SERP with five-plus same-name products is small and well inside normal churn.**
It is not evidence of a penalty and it is not worth a run of its own. Note it, re-read it on
~08-25, and only act if it keeps moving one way.

### 🟡 Day three of impressions: 1, down from 3 and 3. Four pages still, one of them twice.

DAYS window now ends **Aug 18, 2026** (Aug 17 yesterday), so there are **three eligible
post-indexing days**:

```
Aug 18: 1    Aug 17: 3    Aug 16: 3    Aug 15: 1    Aug 14: 1    Aug 13: 0    Aug 12: 2
```

**Aug 18 fell back to 1.** The two-day burst at 3 did not hold. But the composition is the
interesting part: PAGES shows `/vs/folk` went **1 → 2**, and that +1 *is* Aug 18's only
impression. **On Aug 18, 100% of the site's search impressions came from a newly-indexed page and
none came from the homepage** — a first, on a very small number.

Still **four of nine** pages surfaced; no new page joined today. `/vs/folk` is the first to
surface twice.

### 🔴 Totals went DOWN — and it is the rolling window, not a decline

**103 impressions / 4 clicks / 3.9% CTR / position 13.8**, against 104 / 5 / 4.8% / 13.2.

**Clicks falling 5 → 4 is the first click movement since 08-12 and it is not a loss of traffic.**
The 90-day window moved from *May 16 – Aug 17* to *May 19 – Aug 18* (chart caption now starts
`5/19/26`). Mid-May days carrying 1 click and 2 impressions aged off the back.

Decomposition, exact for a third consecutive day:

```
104 impressions  + Aug 18 (+1, /vs/folk)  − mid-May roll-off (−2)   = 103  ✓
  5 clicks       + 0                       − mid-May roll-off (−1)  =   4  ✓
```

Per-page it is homepage −1 click / −1 impression, `http://` −1 impression, `/vs/folk` +1.
**Do not report this as a decline in the next run.** CTR 4.8% → 3.9% is the arithmetic of one
click leaving the numerator, not a behavioural change.

*(The PAGES rows sum to 104 against a stated 103 — the same systematic +1 as the last two runs.)*

### 🟡 Page indexing report: `Indexed 12 / Not indexed 5` — and its data is dated 8/17, SAME as yesterday

`Last update: 8/17/26`, **unchanged from the 08-20 read.** Applying the rule the 08-19 run wrote:
read the report's own date before comparing its numbers. The report did not refresh in 24 hours,
so **it contains no new information today.** This is a stale reading, not a flat one — a
distinction that has burned three earlier runs in the other direction.

Not-indexed 5 across 3 reasons: Page with redirect 2, Alternate page with proper canonical 2,
Crawled – currently not indexed 1. Unchanged.

### 🔴 Natural discovery fired once and has STALLED — two controls, both still dark

Both remaining control pages inspected this run, one URL per round trip, header verified on the
screenshot:

| URL | Verdict | Referring page | Last crawl |
|---|---|---|---|
| `/support` | **URL is unknown to Google** | None detected | N/A |
| `/feedback` | **URL is unknown to Google** | None detected | N/A |

**Five days after the root-absolute internal-link deploy.** The 08-20 finding stands — natural
discovery is real, `/feature-requests` was genuinely crawled unrequested on Aug 17 with the
homepage named as referrer — but it has **not extended to a single further page in the four days
since.** One page, once.

So the correct current statement is narrower than 08-20's: **natural discovery works but is not
sustained.** Google reached one page off the homepage and stopped. That is what a low-authority
domain on a minimal crawl budget looks like, and it is the same authority constraint reappearing
as a crawl-allocation symptom rather than a technical one.

`/support` and `/feedback` stay the control set. Do not spend Request Indexing on them.

### Links: unchanged for a 10th consecutive run

External **33 / 3 domains** (apple.com 28, reddit.com 3 = our own self-posts, appagg.com 2),
internal **1**. **Zero third-party referring domains.** Read directly, not inherited.

### Queries: 4 rows, still 100% brand, 11th run

`weft app` 16 (17 yesterday — window roll-off, not a decline), `w0yft` 7, `welft` 1, `weft` 1.
Zero generic category terms.

### Re-verified this run, first-hand

- `check-live-urls.sh` — **15/15 return 200**, zero redirects.
- `favicon.ico` → 200; deploy is live; `origin/main` = `716d524`.
- App Store (iTunes Lookup): `Weft: Personal CRM Journal` · v1.0.2 · **`userRatingCount: 0`** ·
  free · min iOS 26.0 · released 2026-05-21. **Zero ratings at three months.**
- Web search for the domain and the full app name — **no page anywhere mentions this site**,
  10th consecutive run. Only competitor roundups.

Competitor facts not re-verified — next due **2026-09-11**, per schedule.
Bing not read, per the 08-18 closure. Nothing changed on our side.

### 🟢 Two new inclusion targets found

Surfaced by today's search: **`intriq.app/blog/best-personal-crm-apps-for-iphone/`** and
**`dextr.app/articles/best-personal-crm-apps-in-2026/`** — both live "best personal CRM for
iPhone" roundups that Weft plausibly belongs in. Added to `BACKLOG.md` alongside the Dex 60+ list,
yourpond and blablanote. Owner-gated like the rest: each needs a mail sent as the owner.

### 🔴 TWO runs of memory are still unpushed — this is the loudest thing in this file

`seo/2026-08-19` (`9591970`) and `seo/2026-08-20` (`8102301`) exist **only in the owner's local
checkout.** GitHub `main` is still `716d524`, the 08-18 work. The 08-20 run reported this for one
branch; it is now two, and today's makes three.

**Nothing site-facing is at risk** — all three branches touch `seo/` only, so production is
current. What is at risk is the memory: three days of findings, including the natural-discovery
result and today's position resolution, sitting on unpushed local branches.

### Content: still zero, and today is the strongest argument yet for holding

The 08-22 reassessment lands tomorrow. Today's data speaks to it directly and it argues **hold**:

**The newly-indexed pages rank at position 58.5 and 64.0.** They are indexed, they are eligible,
they are served — and they sit on page six or seven of the results. Four of nine have surfaced at
all, for eight impressions total across three days.

That reframes the content question. The bottleneck is not "do we have enough pages" — a tenth
page would be indexed within a day now, and would rank at ~60 alongside the others. **Publishing
cannot fix a ranking problem caused by having no external signals.** The evidence points at
`LAUNCH-KIT.md`, harder than it did yesterday.

### Nothing shipped to the site

No page changed, so **no IndexNow ping**, no re-requests, no sitemap touch. Only `seo/` memory.

---

## 2026-08-20 — 🟢 NATURAL DISCOVERY IS RUNNING. A page nobody requested got indexed, and Google names the referring page.

Two of the three standing beliefs this run was set to re-check turned out to be wrong in the same
direction: things are working better than the log said. Indexed pages **1 → 12** in the aggregate
report, and **two of those twelve were never requested.**

### 🟢 The Page indexing report caught up — and overshot. `Indexed 12 / Not indexed 5`.

`Last update: 8/17/26`, advanced **three days in one** (it read `8/14/26` yesterday). The 08-19
correction was right that the report was showing genuinely pre-event data rather than lagging a
newer truth — and now that its window has crossed the 08-16 indexing event, it agrees with URL
Inspection and then some.

Not-indexed is **5** across 3 reasons: Page with redirect 2 (was 1), Alternate page with proper
canonical 2, Crawled - currently not indexed 1.

### 🟢 THE FINDING: `/feature-requests` was never requested, and it is indexed.

The full indexed list, read from the drill-down (`1-12 of 12`), with last-crawl dates:

| URL | Last crawled | Requested on 08-16? |
|---|---|---|
| `/` | Aug 17 | — (already indexed) |
| `/about` | Aug 17 | yes |
| `/press` | Aug 17 | yes |
| `/vs/folk` | Aug 17 | yes |
| **`/feature-requests`** | **Aug 17** | **NO** |
| **`/feature-requests?lang=ja`** | **Aug 17** | **NO** |
| `/vs` | Aug 16 | yes |
| `/vs/clay` | Aug 16 | yes |
| `/vs/dex` | Aug 16 | yes |
| `/vs/notion` | Aug 16 | yes |
| `/52-weeks` | Aug 16 | yes |
| `/blog/why-another-personal-crm` | Aug 16 | yes |

`/feature-requests` was **explicitly skipped** on 08-16 as low value, alongside `/support`,
`/feedback`, `/privacy` and `/terms`. It is now indexed anyway.

**URL Inspection on it, header verified against the screenshot:**

```
URL is on Google — Page is indexed
Sitemaps:        No referring sitemaps detected
Referring page:  https://getweft.xyz/feature-requests?lang=ja
                 https://getweft.xyz/
                 http://getweft.xyz/
Last crawl:      Aug 17, 2026, 2:32:27 AM · Googlebot smartphone
Page fetch:      Successful      Indexing allowed: Yes
Google-selected canonical: Inspected URL
```

**That is the first time in this project's recorded history that GSC has reported a referring
page for any URL on this site.** Every previous inspection, on every page, returned
`Referring page: None detected`. Google followed an internal link from the homepage, crawled the
page, and indexed it — without being asked.

**This retires the standing corollary that "Request Indexing is the only discovery path here."**
That claim was recorded on 08-18, hardened on 08-19, and written into `PLAYBOOK.md` as a standing
rule. It was true when written and it is false now. The 08-16 root-absolute internal-link deploy
did work; it needed about 24 hours, and the three runs that checked for it were checking a page
that had not yet been reached.

**Seventh inherited blocking-negative to dissolve on re-test.** The pattern is now so consistent
it should be the default suspicion, not a footnote.

### 🟡 But discovery is partial and selective — the control is still dark, and that is not a link-structure bug

`/support`, held deliberately as the unrequested control, inspected this run:

```
URL is not on Google — URL is unknown to Google
Sitemaps:        No referring sitemaps detected
Referring page:  None detected
Last crawl:      N/A
```

Four days after the deploy. **The obvious hypothesis — that `/support` is orphaned while
`/feature-requests` is linked — was checked and is false.** Both are linked from the *identical*
seven files, homepage included:

```
/support          → about, feature-requests, feedback, index, privacy, support, terms   (7 inbound)
/feature-requests → about, feature-requests, feedback, index, privacy, support, terms   (11 inbound)
```

Same pages, different link counts (11 vs 7, because `/feature-requests` also appears in body copy).
So the difference is **Google's crawl allocation, not the site's link graph.** Natural discovery is
running, but it is running slowly and picking a couple of URLs at a time — which is exactly what a
low-authority domain on a small crawl budget looks like.

**`/support` stays the control.** It is now measuring something more interesting than "does
discovery work at all": it measures **how far down the site discovery reaches.** `/feedback`,
`/privacy` and `/terms` are also unrequested and unindexed — treat all four as the control set and
do not spend Request Indexing on any of them.

### 🟡 GSC → Links still says `internal = 1`, and it is now demonstrably behind

External **33 / 3 domains** (apple.com 28, reddit.com 3 — our own self-posts, appagg.com 2),
**internal 1**. Unchanged for a **ninth** run.

That directly contradicts URL Inspection naming three referring pages for `/feature-requests`.
Inspection is the more specific and more recent instrument, and it names exact URLs; the Links
report is the laggier aggregate. **Stop reading `internal = 1` as evidence that no internal link
has registered** — that inference was made on 08-18 and 08-19 and it no longer holds.

### 🟢 Impressions: second eligible day, and it is four distinct pages now, rotating

Performance → PAGES went **5 rows → 7**:

| Page | Clicks | Impressions | |
|---|---|---|---|
| `https://getweft.xyz/` | 5 | 97 | +1 |
| `https://getweft.xyz/?lang=ja` | 0 | 2 | |
| `http://getweft.xyz/` | 0 | 2 | |
| `https://getweft.xyz/52-weeks` | 0 | 1 | |
| `https://getweft.xyz/vs/clay` | 0 | 1 | |
| **`https://getweft.xyz/vs/folk`** | **0** | **1** | **← new** |
| **`https://getweft.xyz/vs`** | **0** | **1** | **← new** |

**DAYS confirms the window now ends Aug 17, 2026** (it ended Aug 16 yesterday), so there are now
**two eligible post-indexing days**, and both are the strongest days in the recent stretch:

```
Aug 17: 3    Aug 16: 3    Aug 15: 1    Aug 14: 1    Aug 13: 0    Aug 12: 2    Aug 11: 0
```

The decomposition is exact again, which is what makes it trustworthy: totals went **101 → 104
(+3)**, and the three new impressions are homepage +1, `/vs/folk` +1, `/vs` +1 — i.e. **Aug 17's
three impressions were 1 homepage + 2 newly-indexed pages**, the same 1:2 split as Aug 16.

**Four of the nine pages have now surfaced, and they are different pages on different days**
(`/52-weeks` + `/vs/clay` on the 16th, `/vs/folk` + `/vs` on the 17th). Yesterday's read could
have been two lucky pages; a rotating set across two days is a weaker-but-broader signal that these
pages are genuinely eligible for queries.

*Bookkeeping honesty:* the PAGES rows sum to 105 against a stated total of 104. Yesterday the same
sum was 102 against 101. The +1 discrepancy is systematic and unchanged, not a new anomaly.

### 🟡 Position got worse for a second consecutive day — now on watch

**104 impressions / 5 clicks / 4.8% CTR / position 13.2**, against 101 / 5 / 5% / **12.4**
yesterday and 11.6 on 08-18.

**That is 11.6 → 12.4 → 13.2, two straight declines and the largest cumulative move recorded.**
Yesterday's mechanical explanation still fits — the average is computed over ~104 impressions, and
four pages have now entered it at deep positions where before there were two. But it was offered
as a hypothesis on the condition that it would be investigated if the slide continued, and it has
continued. **If position is still falling on 08-22 with the same page set, stop attributing it to
mix and look at it properly.**

Clicks have been flat at 5 since 08-12. CTR 5.2% → 5.1% → 5% → 4.8% is the arithmetic of a fixed
click count against a rising impression count, not a behavioural change.

### Queries: `weft app` 16 → 17, still 100% brand

Four rows: `weft app` 17, `w0yft` 7, `welft` 1, `weft` 1. Zero generic category terms, tenth run.

### Re-verified this run

- `check-live-urls.sh` — **15/15 return 200, zero redirects.**
- `favicon.ico` → 200; the deploy is live.
- App Store (iTunes Lookup): `Weft: Personal CRM Journal` · v1.0.2 · **`userRatingCount: 0`** ·
  free · min iOS 26.0 · released 2026-05-21, current version 2026-08-04. **Zero ratings at 3
  months.**
- `www.getweft.xyz` — still no DNS record. Owner/DNS item, unchanged.
- Web search for the domain and full app name — **no page anywhere mentions this site**, 9th run.
  Results are all competitor roundups (Dex's 60+ list, yourpond, blablanote), which are the
  inclusion targets already logged in BACKLOG.

Competitor facts not re-verified — next due **2026-09-11**, per schedule.

Bing not read, per the 08-18 closure. Nothing on our side changed; next state read ~08-22.

### 🔴 The 08-19 run's work was never pushed

`seo/2026-08-19` (`9591970`) exists **only in the owner's local checkout**. GitHub `main` is still
`716d524`, the 08-18 work. Today's branch is based on `seo/2026-08-19`, so nothing is lost — but
two days of memory now sit on one unpushed local branch. Push commands are in the report.

### Content

**None.** The 08-22 reassessment date stands. Today strengthens the case for resuming *later*
rather than now: four of nine pages surface, and — new today — a fresh page would now be
discovered on its own rather than needing a manual filing. That lowers the cost of publishing.
It does not change the fact that the evidence is still two days and eight impressions.

### Nothing was shipped to the site

No page changed, so **no IndexNow ping** and **no re-request**. Only `seo/` memory changed. The one
genuinely new fact — internal links now work as a discovery path — is an argument about future
publishing, not a reason to touch the site today.

### 🔴 Still blocked on the owner — tenth run

**Distribution.** `LAUNCH-KIT.md` is written, fact-checked and ready. Twelve indexed pages, four of
them earning impressions, natural discovery now working — and **zero third-party referring
domains**, unchanged for nine runs. Every remaining lever is an account to create, a mail to send,
or a post to make as the owner.

---

## 2026-08-19 — THE MEASUREMENT LANDED: the new pages earn impressions. Small, real, and not what a dead page looks like.

The question two runs have been waiting on is answered, and the answer is **yes — marginally, on
one day of data.** Separately, the Page indexing report turned out not to be "lagging" at all;
it is showing genuinely pre-event data, which is a different thing and changes how to read it.

### 🟢 THE ANSWER: two of the nine pages earned their first impressions

Performance → PAGES, 90 days. **The table went from 3 rows to 5.**

| Page | Clicks | Impressions |
|---|---|---|
| `https://getweft.xyz/` | 5 | 96 |
| `https://getweft.xyz/?lang=ja` | 0 | 2 |
| `http://getweft.xyz/` | 0 | 2 |
| **`https://getweft.xyz/52-weeks`** | **0** | **1** ← new |
| **`https://getweft.xyz/vs/clay`** | **0** | **1** ← new |

**These are the first non-homepage impressions in the site's recorded history.**

The window check that mattered on 08-18 now passes: **DAYS confirms data through Aug 16, 2026**
(top row, sorted descending). The nine pages were indexed on 08-16, so the window contains
**exactly one eligible day** — and on that day the site logged **3 impressions total**, of which
**two came from the newly indexed pages.** The arithmetic is consistent: 1 homepage + 1
`/52-weeks` + 1 `/vs/clay` = 3.

**And it cross-checks against yesterday's read, which is what makes it trustworthy rather than a
coincidence.** Site totals went **98 → 101 (+3)**; the homepage row went **95 → 96 (+1)**; the two
new rows contribute **+1 each**. The +3 decomposes exactly, from two independently-read reports.
Neither new page could have earned an impression before 08-16, because neither was indexed.

**What this does and does not establish.** It rules out the bad branch. The 08-18 backlog framed
the decision as *impressions ⇒ the pages have merit; a genuine zero over a real window ⇒ indexed
but worthless.* A genuine zero did **not** happen. These pages are being served to real queries,
not sitting inert in an index.

**It is still two impressions on one day, from two of nine pages.** That is not evidence of
merit, traffic, or ranking. Seven of the nine earned nothing. Do not read it as a green light to
resume writing — read it as the removal of a reason to stop. The real read comes when the window
covers 5–7 post-indexing days, i.e. **~08-22 onward.**

### 🔴 CORRECTED: the Page indexing report is not "lagging." Its data is dated 8/14/26.

Six runs have recorded `Indexed 1 / Not indexed 4` and explained it as a 2–3 day display lag
behind URL Inspection, with a predicted catch-up on 08-18/19. **Today the report carries its own
data date in the top-right: `Last update: 8/14/26`.**

That is **five days stale**, and — the part that matters — it is **two days before the 08-16
indexing event.** The report is not showing a stale rendering of a newer truth. It is showing an
accurate picture of **August 14**, a date on which exactly one page *was* indexed. There is no
contradiction between "Indexed 1" and "10 indexed" and there never was; they describe different
days.

So the 08-17 prediction ("expect it to jump ~08-18/19") was built on an **assumed** 2–3 day lag
that the report itself contradicts. **The catch-up cannot happen until the report's `Last update`
advances past 8/16, and that has not happened in five days.**

**New standing rule — same family as the Performance-window rule added 08-18.** Both errors are
"a report that cannot yet contain the answer is not evidence about the answer," and both are
solved by reading the date the report prints on itself:

> **Read the `Last update` date on the Page indexing report before comparing its numbers to
> anything. Do not predict a catch-up date from an assumed lag — the report states its own data
> date, so use that.**

This is the sixth time an inherited belief on this project dissolved on a second look, and the
second time in three runs that the culprit was a date caption nobody had read.

### 🟡 Totals moved, and position got worse — honestly, that is probably fine

**101 impressions / 5 clicks / 5% CTR / position 12.4** (98 / 5 / 5.1% / 11.6 on 08-18).

Impressions +3, clicks flat, **average position 11.6 → 12.4, i.e. worse.** Worth stating plainly
rather than burying: this is the largest single-day position move recorded. The mechanical
explanation is that two pages entered the average at deep positions for the first time, which
drags a mean computed over very few impressions. That is a hypothesis, not a finding — if
position keeps sliding once the new pages have several days in the window, it needs a real look.

### 🟢 The query table moved for the first time in eight runs

Four rows now, up from three: `weft app` 16, `w0yft` 7, `welft` 1, **`weft` 1 (new)**.

Still **100% brand and typos of it, zero generic category terms.** A bare-brand row is not
progress toward the category. But the table had been byte-identical for seven consecutive runs,
so any movement is worth marking.

### 🔴 Natural discovery: still dead, third consecutive day

`/support` (the deliberately unrequested control), inspected one-URL-per-round-trip with the
header verified against the screenshot:

```
URL is not on Google — URL is unknown to Google
Sitemaps:       No referring sitemaps detected
Referring page: None detected
Last crawl:     N/A
```

**72 hours after the deploy that made all 298 internal hrefs root-absolute**, Google has still
registered no internal link to this page. GSC → Links agrees: **internal links = 1**, unchanged.
The control holds and the conclusion hardens: **Request Indexing remains the only working
discovery path on this site.** Any genuinely new or changed page must be filed manually.

### 🔴 Links: unchanged for an eighth run — this is still the entire story

**33 external / 3 domains / 1 internal.** apple.com 28, reddit.com 3 (our own self-posts),
appagg.com 2. **Zero third-party referring domains.**

Ten indexed pages, two of which now surface in search, and not one external site links here.
Everything in `LAUNCH-KIT.md` is written and owner-gated, untouched for **eight** runs.

### 🟢 Housekeeping cleared by the owner

- **Both stale git locks are gone.** `index.lock` (ours, from 08-12, reported for seven straight
  runs) and `refs/heads/seo/2026-08-17.lock` are both absent. Nothing to report this run.
- **The 08-18 work is merged.** GitHub `main` = `716d524`, and the owner's local `main` matches —
  no repeat of the 08-16 stale-local-ref problem. The push pipeline is working.

### Re-verified this run

- `check-live-urls.sh` — **15/15 return 200, zero redirects.**
- `favicon.ico` → 200; the deploy is live.
- App Store (iTunes Lookup): `Weft: Personal CRM Journal` · v1.0.2 · **`userRatingCount: 0`** ·
  free · min iOS 26.0. Current-version release date **2026-08-04**. **Still zero ratings at ~3
  months.**
- `www.getweft.xyz` — **still no DNS record.** Owner/DNS item, low impact, unchanged.

Competitor facts not re-verified — next due **2026-09-11**, per schedule.

### Bing: deliberately not read

The technical thread was closed 08-18 with every testable check green and zero pages crawled in
13 days. Nothing on our side has changed since, so re-reading it today would produce a number to
write down rather than a decision. **Skipped on purpose**, per the closure. Next state read
~08-22, or immediately if anything about Bing changes.

### Content

**None, and the measurement is now the reason rather than a placeholder.** Two impressions across
one day from two of nine pages does not justify a tenth page. The honest position: the pages are
alive, seven of nine have yet to surface, and a fifth `/vs` page would be guessing again. Reassess
~08-22 when the window holds several post-indexing days.

### Nothing was shipped to the site

No page changes, so **no IndexNow ping** (pinging unchanged URLs is the documented throttle risk)
and **no re-request** of pages inspection already shows as indexed. Only `seo/` memory changed.

### 🔴 Still blocked on the owner — unchanged, ninth run

**Distribution.** `LAUNCH-KIT.md` is written, fact-checked and ready: AlternativeTo, the crm.org
correction email, SaaSHub, Indie Hackers, the three directory/roundup inclusion targets found on
08-17, indie iOS press. Every item needs an account created, mail sent, or a post made **as the
owner**. No agent run can clear it. Ten indexed pages with zero third-party links still rank ~12
on the site's own name, and that number will not move until this list does.

---

## 2026-08-18 — Bing's technical investigation CLOSES; the impressions question is not yet answerable (and nearly became a false negative)

No traffic change, and none was possible. Two of the three questions this run was set to answer
came back "not yet"; the third came back clean and closed a five-run thread.

### 🟡 Page indexing report: still `Indexed 1 / Not indexed 4`. Not a failure — not yet.

Byte-identical to the last six runs, same three exclusion reasons (2 alternate-canonical, 1
redirect, 1 crawled-not-indexed). The 08-17 prediction was that it would catch up to ~10 on
**08-18/19**. It is 08-18 and it has not. **That is inside the predicted window, not outside it.**
Re-judge 08-19/20. Do not re-request pages that inspection already shows as indexed.

### 🟢 The indexing held, and the control is still clean 48h on

Spot-checked by inspection, one URL per round trip, header verified against the screenshot
(`get_page_text` again returned the *previous* page's body under the new URL — the 08-17 artifact
is reproducible, and **screenshots are the reliable read on this SPA**):

| URL | Verdict |
|---|---|
| `/vs/clay` | **URL is on Google — Page is indexed** |
| `/support` (control, never requested) | **URL is not on Google — URL is unknown to Google** |

So the 08-17 causal finding survives a second day: everything requested is in, the one thing not
requested is out.

**New, and it matters more than the confirmation.** `/support` still reports:

```
Sitemaps:      No referring sitemaps detected
Referring page: None detected
Last crawl:    N/A
```

**Two days after the deploy that made all 298 internal hrefs root-absolute, Google has registered
no internal link to this page at all.** GSC → Links agrees: **internal links = 1**, unchanged for
a seventh run. Natural discovery on this site is not merely slow, it is still not running.
Request Indexing is not just *the fastest* path here — as of today it is the *only* path.

### 🔴 "Do the nine pages earn impressions?" — CANNOT BE ANSWERED YET. I nearly logged a false negative.

Performance → PAGES, 90 days, returns three rows and all three are the homepage:

| Page | Clicks | Impressions |
|---|---|---|
| `https://getweft.xyz/` | 5 | 95 |
| `https://getweft.xyz/?lang=ja` | 0 | 2 |
| `http://getweft.xyz/` | 0 | 2 |

Zero rows for any of the nine. The obvious reading — "they were indexed and earned nothing" — is
**wrong**, and it is the reading this run was set up to produce.

**The data window ends 2026-08-15.** Chart caption *"from May 16, 2026 to August 15, 2026"*, read
identically on three separate page loads; "Last update: 5.5 hours ago". **The nine pages were
indexed on 08-16.** The window therefore contains **zero days** in which any of them could have
earned an impression. There is no data, which is not the same as data showing zero.

**Earliest answerable date: ~2026-08-19/20**, when the window reaches 08-16. Written down
explicitly so the next run does not read an empty PAGES table as a verdict on page quality.
Same error class as `site:`, `curl -A Googlebot` and the blank `Last read` column: **a report that
cannot yet contain the answer is not evidence about the answer.**

Totals moved as expected by drift only: **98 impressions / 5 clicks / 5.1% CTR / position 11.6**
(97/5/5.2%/11.7 yesterday). Queries byte-identical for a seventh run — `weft app` 16, `w0yft` 7,
`welft` 1. Zero generic terms.

### 🟢 Bing: the 08-17 submissions produced nothing — and the technical investigation is now CLOSED

The 08-17 run asked: did submitting 10 URLs cause a crawl? **No.**

- `/` — still **"Discovered but not crawled — URL cannot appear on Bing."** `Discovered on
  01 Jan 2006` (null placeholder) unchanged, 24h+ after submission.
- `/vs/notion` — **"Discovered but not crawled,"** discovered **11 Aug 2026**. Seven days,
  never fetched.

**The decisive new check — Bing's own Live URL test, which no prior run had run.** It is the exact
analogue of GSC's TEST LIVE URL that settled the server-side question for Google. Run on both
pages today at 07:10 and 07:11:

> ✅ **URL can be indexed by Bing** — "It can appear on Bing Search results given it passes quality
> checks and gets indexed by Bing"
> ✅ **No SEO/GEO issues found**
> ℹ️ 2 markup types found

**This disproves the "issues preventing indexation" message.** On 08-17, `/vs/notion`, `/vs/folk`
and `/blog/why-another-personal-crm` reported *"known to Bing but has some issues which are
preventing indexation,"* and that was logged as unexplained and worth watching. Bing's own live
fetch of `/vs/notion` reports **zero** issues. **The message is generic boilerplate, not a
page-level defect.** Stop watching it.

**That is the fifth inherited blocking-negative in this project to evaporate on re-test** — after
GSC `/u/0/`, "zero referring domains", "Bing not set up", and "the sitemap is broken". The
standing lesson holds and is now overwhelming.

**Everything testable on Bing is green, and Bing has crawled 0 pages in 13 days:**

| Check | State |
|---|---|
| Sitemap | Success — 15 URLs, 0 errors |
| IndexNow delivery | 15/15 received 08-16 07:29, source Self |
| URL Submission | 10 rows logged 08-17, no duplicates |
| Live fetch | **URL can be indexed by Bing** |
| SEO/GEO issues | **None found** |
| **Pages crawled** | **0** |

**Conclusion: there is no technical fault left to find on Bing, and no agent-executable lever
left to pull.** Delivery works, submission works, the file parses, the page fetches clean. Bing
simply has not scheduled a crawl, and crawl scheduling for an unknown domain is a **trust
judgment** — the same authority problem Google has, arriving through a different door.
**Closing the Bing technical thread the way the sitemap thread was closed.** Re-check state
occasionally; do not investigate further, and do not re-submit the same URLs expecting a
different result.

### Deliberate decision: `/support` stays the control

It was tempting to request indexing on it now that it has served its purpose twice. **Held.**
It is the only instrument measuring whether natural discovery ever starts working on this site,
that question is live and unanswered, and spending it would buy the indexing of a support page.
Cheap to keep, expensive to replace. Revisit once natural discovery shows any sign of life.

### Re-verified this run

- `check-live-urls.sh` — **15/15 return 200, zero redirects.**
- App Store (iTunes Lookup): `Weft: Personal CRM Journal` · v1.0.2 · released 2026-05-21 ·
  **`userRatingCount: 0`** · min iOS 26.0 · Free. **Still zero ratings at just under 3 months.**
- `favicon.ico` → 200, so the deploy is still live.
- Links: **33 external / 3 domains / 1 internal**, unchanged for a seventh run. Still zero
  third-party.
- Web search for the domain and full app name: **no page anywhere mentions this site** (8th run).
  The search did surface **Weft Studio** (App Store `id6759333048`), the wardrobe app — further
  corroboration of the crowded-brand finding, and a reminder to always write the full name
  "Weft: Personal CRM Journal" in any listing.

Competitor facts not re-verified — next due **2026-09-11**, per schedule.

### Content

**None.** The reason is sharper than previous runs: the measurement that would justify a tenth
page is one to two days away. Writing now would be guessing with the answer in sight.

### Nothing was shipped to the site

No sitemap change, no IndexNow ping (nothing changed — pinging unchanged URLs is the documented
throttle risk), no re-request of already-indexed pages, no new pages. Only `seo/` memory changed.
On a run where every lever is either spent or owner-gated, **not acting is the correct output.**

### 🔴 Still blocked on the owner — unchanged, and it is the whole story now

**1. Distribution. Eighth run untouched.** Ten indexed pages, zero third-party links, position
~12 on the site's own name. `LAUNCH-KIT.md` is written, fact-checked and ready; every item needs
an account created, mail sent, or a public post made **as the owner**. No agent run can clear it,
and none should.

**2. Two stale locks** (from our own runs — apologies):
```
rm -f ~/Developer/weft/.git/index.lock
rm -f ~/Developer/weft/.git/refs/heads/seo/2026-08-17.lock
git -C ~/Developer/weft branch -D seo/2026-08-17     # superseded by -final, after the lock is gone
```
`index.lock` is now ~143h old. Housekeeping, not a blocker.

**3. The owner's local `main` is still stale** at `469be0b`; GitHub is at `715f41d`. Today's
branch is based on GitHub's `main`.

### Next run (2026-08-19)

1. **Page indexing report — caught up to ~10 yet?** If still 1 on 08-19, that is now outside the
   predicted window and worth a proper look.
2. **Performance → PAGES, once the window reaches 08-16.** This is the first real read on whether
   the nine indexed pages are worth anything. Check PAGES, not just QUERIES.
3. Do **not** touch the sitemap, re-submit to Bing, ping IndexNow, or publish content.
4. If PAGES shows impressions, that is the signal to resume content. If it shows a genuine zero
   over a real window, the pages are indexed but worthless without links — which points at
   LAUNCH-KIT even harder.

---

## 2026-08-17 — 🟢 IT WORKED. Indexed pages: 1 → 10. Request Indexing is the discovery path; the sitemap is not.

The single most important result in eight runs, and it is causal rather than suggestive.

### 🟢 All nine pages requested on 08-16 are indexed. The control page is not.

Checked one at a time in URL Inspection, each with the inspected URL visible in the page header
(see the methodology note below — the first attempt produced garbage and was discarded):

| URL | 08-16 | 08-17 |
|---|---|---|
| `/vs/clay` | unknown to Google | **URL is on Google — indexed** |
| `/vs` | unknown to Google | **indexed** |
| `/vs/dex` | unknown to Google | **indexed** |
| `/vs/notion` | unknown to Google | **indexed** |
| `/vs/folk` | unknown to Google | **indexed** |
| `/blog/why-another-personal-crm` | unknown to Google | **indexed** |
| `/52-weeks` | unknown to Google | **indexed** |
| `/about` | unknown to Google | **indexed** |
| `/press` | unknown to Google | **indexed** |
| `/` | indexed | indexed |
| **`/support` — NOT requested (control)** | — | **"URL is not on Google"** |

**The control is what makes this a finding rather than a coincidence.** `/support` sits in the same
sitemap, on the same domain, with the same internal links and the same deploy, and it is the one
page nobody requested. It is still invisible. Everything requested is in; the one thing not
requested is out. **Request Indexing did this — not the sitemap, not the deploy, not IndexNow.**

Last crawl timestamps confirm the mechanism: Aug 16, 07:16–07:18, Googlebot smartphone, page fetch
successful — minutes after the requests were filed.

### 🟡 The Page indexing report still says "Indexed 1". Do not be fooled by it.

`Indexed 1 / Not indexed 4`, byte-identical to the last five runs, with the same three exclusion
reasons. **That report lags URL Inspection by 2–3 days.** URL Inspection is live; the aggregate
report is batch. **Next run: expect Indexed to jump toward 10 around 2026-08-18/19. If it does
not, re-check by inspection before concluding anything went wrong.**

### 🔴 The sitemap verdict arrived a day early, and it is a "no"

The drill-down (not the list column — that lesson holds) now reads **`Last read: 8/16/26`**, up
from `8/14/26`, with the same error: **"Sitemap could not be read."**

So Google *did* fetch the freshly re-added record, on the day it was added, and failed to parse it
again. The 08-15 trigger has now fired and been answered. **The delete-and-re-add lever is spent.
Do not pull it a third time.**

One genuinely new check before closing this out — not a repeat of the BOM/parse/content-type
checks, which were already redundant. The hypothesis was that Google's stricter sitemap parser
might reject an `xhtml:link` namespace that Bing tolerates. It does not apply: the root element
declares both `xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"` and
`xmlns:xhtml="http://www.w3.org/1999/xhtml"`, and the only tags in the file are `urlset`, `url`,
`loc`, `lastmod`, `changefreq`, `priority`, `xhtml:link` — all legal. **The file is correct.
Closing the sitemap investigation permanently.**

**And it no longer matters.** That is the real conclusion. Ten pages are indexed with a sitemap
Google has never successfully read. The sitemap was treated as a blocker for five runs; it was
never on the critical path. Discovery here is Request Indexing plus internal links.

### 🟢 Acted on Bing — and found it is in worse shape than recorded

Yesterday's entry said Bing "discovered all 15 and indexed 0." The truth is worse. URL Inspection
on the homepage: **"Discovered but not crawled — URL cannot appear on Bing."** Bing has never
fetched the page at all. (`Discovered on 01 Jan 2006` is a null placeholder, not a real date.)

The IndexNow panel confirms delivery is not the problem: **all 15 URLs received yesterday at
07:29, source "Self."** So IndexNow worked, and produced zero crawls. Bing's own remediation text
on that same screen points at the **Request indexing** button, which is a different mechanism.

**Submitted the same 10 priority URLs through Bing URL Submission.** Verified in the submission
log afterwards: **10 rows, no duplicates, quota 90/100 remaining**, resets in 22h.

`/`, `/vs`, `/vs/clay`, `/vs/dex`, `/vs/notion`, `/vs/folk`, `/blog/why-another-personal-crm`,
`/52-weeks`, `/about`, `/press`

Deliberately **not** re-pinged via IndexNow: those URLs were already submitted yesterday and
nothing on the site changed today. Re-pinging unchanged URLs is the throttle risk the runbook
warns about, and the Bing panel proves the message was received.

Also noted: Bing reports different states per page. `/` is "discovered but not crawled"; but
`/vs/notion`, `/vs/folk` and `/blog/why-another-personal-crm` say **"known to Bing but has some
issues which are preventing indexation,"** discovered 11 Aug 2026. Bing does not say what the
issues are. Worth watching, not worth guessing at.

### 🔴 Methodology: a tool artifact that nearly went into this log as fact

The first pass inspected four URLs in one batch with 7-second waits and read the results with
`get_page_text`. **Every result was the previous URL's data** — `/vs` came back carrying
`/vs/clay`'s canonical. The SPA swaps the header before the detail panel, so a fast read captures
a stale body under a fresh URL.

Caught because `/vs` reported a user-declared canonical of `/vs/clay`, which is impossible. Had
the batch been one URL longer, or the pages more similar, it would have been recorded as a real
canonical bug and "fixed."

**Rule, added to RUNBOOK: inspect one URL per round trip, wait ≥15s, and confirm the URL printed
in the page header matches what you asked for before recording the verdict.** Every row in today's
table was re-checked that way.

Same class of error as the `curl -A Googlebot` and `site:` lessons: a tool that answers
confidently without answering the question asked.

### ❌ Attempted independent cross-check of the indexing claim — inconclusive, and discarded

"Indexed in GSC" and "findable on Google" are different claims, so the headline deserved a check
from outside GSC. Ran an exact-phrase search for `/vs/clay`'s title, `"Weft vs Mesh (formerly
Clay)"`. **getweft.xyz did not appear.**

**This is not evidence against the finding, because the tool did not run the query asked.** Among
the results was *"Woven Wire Mesh vs. Welded Wire Mesh"* — a page that cannot contain the quoted
phrase. **`WebSearch` ignores quoted exact-phrase operators, the same way it ignores `site:`.**
A check that cannot distinguish the hypothesis from the tooling is not evidence, so it is
discarded — the same discipline applied to `curl -A Googlebot` and to port 80.

**RUNBOOK updated: `WebSearch` honours neither `site:` nor quoted phrases.** It is usable for
discovering that external pages exist on a topic, and for nothing that requires operator
precision.

**What this does mean, stated carefully:** today's evidence supports *indexed*, which is what URL
Inspection reports and what the `/support` control isolates. It does **not** establish that the
pages rank or are discoverable for any query. Those are the next questions, and Performance →
PAGES is where they get answered — not a search box.

### GSC numbers — flat, as expected, and not the story today

| | 08-13 | 08-14 | 08-15 | 08-16 | 08-17 |
|---|---|---|---|---|---|
| Indexed (report) | 1 | 1 | 1 | 1 | **1** (lagging) |
| Not indexed | 4 | 4 | 4 | 4 | **4** |
| Impressions (90d) | 94 | 94 | 96 | 96 | **97** |
| Clicks (90d) | 5 | 5 | 5 | 5 | **5** |
| Avg position | 12.0 | 12.0 | 11.8 | 11.8 | **11.7** |
| External links | 33 | 33 | 33 | 33 | **33** |
| Internal links | 1 | 1 | 1 | 1 | **1** |

97 impressions and position 11.7 are **rolling-window drift**, same as every prior run — the
window slid a day. Queries byte-identical for a sixth run: `weft app` 16 · `w0yft` 7 · `welft` 1.
Zero generic terms, zero clicks on any of them.

### 🟢 Crawl stats: the 08-14 prediction is trending right, but is not yet testable

Total requests **454 (08-15) → 486 (08-17)**, +7%, reversing the 8% decline that 08-15 flagged.
**Discovery 2% → 3%**, Refresh 97%. Hosts "No problems", 251 ms.

Response mix is **unchanged at 200=55% / 404=20% / 301=20%**. That is *not* evidence the
internal-link fix failed: this is a trailing **90-day** window and the fix has been live for one
day. One clean day cannot move a 90-day average. **Re-check around 2026-08-25**, when there is
enough post-deploy history to read. Stated so a future run does not call the fix a failure early.

### Links: still zero third-party, sixth run running

33 external from 3 domains (apple.com 28, reddit.com 3 — **our own self-posts**, appagg.com 2),
1 internal. A web search for `"getweft.xyz"` and the app's full name returns **nothing** — no page
anywhere mentions this site. Independent of GSC, and it agrees.

Search did surface the shape of the opportunity: Dex's "Personal CRMs in 2026: The Complete List
(60+ Apps Compared)", plus roundups at `yourpond.io` and `blablanote.com`. These are inclusion
targets, not competitors to outrank — added to BACKLOG.

### Re-verified, unchanged

App Store (iTunes Lookup): `Weft: Personal CRM Journal` · v1.0.2 · released 2026-05-21 ·
**`userRatingCount: 0`** · min iOS 26.0 · Free · Lifestyle. **Still zero ratings at ~3 months.**
`weft-stay-close` still 301s to `weft-personal-crm-journal`; site links already use the canonical.

`check-live-urls.sh`: **15/15 return 200, zero redirects.**

Competitor facts not re-verified — next due **2026-09-11**. Nothing published today.

### Content

None. Correct number, and for a better reason than previous runs: nine pages were indexed within
24 hours and none has been evaluated on merit yet. Adding a page now would add an unindexed URL to
a site whose freshly-indexed pages have not yet earned a single impression. Wait for the data.

### 🔴 Still blocked on the owner — unchanged, and now the only thing left

**1. The stale lock, now ~119 hours.** Sixth consecutive run reporting it. Housekeeping, not a
blocker (the 08-16 push proved that), but it is still sitting in their repo.
```
rm -f ~/Developer/weft/.git/index.lock
```

**2. Distribution. Seventh run untouched, and now it is the entire remaining story.** The site has
ten indexed pages and **zero third-party links**. Every technical lever an agent can pull has now
been pulled. AlternativeTo, SaaSHub and Indie Hackers need an account created; the crm.org
correction needs mail sent as the owner; Reddit, Show HN and Product Hunt need posting publicly as
the owner. The copy has been written and fact-checked for six runs.

Indexed pages with no authority rank at position 12 for their own brand name. **Links are the only
input that changes that, and none of them are agent-executable.**

### ⚠️ Operational note — I left a second stale lock. Sorry; here is the exact fix.

Landing today's branch, an amended commit needed a force-update of the ref. `git update-ref -d`
from the sandbox failed silently and left a **zero-byte ref lock**, which the mount then refused
to let me delete — same cross-user unlink restriction as the 08-12 `index.lock`.

**Net effect: today's work is on `seo/2026-08-17-final`, NOT `seo/2026-08-17`.**
`seo/2026-08-17` points at a superseded commit (`b80869a`) that is missing the discarded-cross-check
section. **Use `-final`.**

Owner cleanup — both files, both one command:
```
rm -f ~/Developer/weft/.git/index.lock
rm -f ~/Developer/weft/.git/refs/heads/seo/2026-08-17.lock
git -C ~/Developer/weft branch -D seo/2026-08-17     # superseded, after the lock is gone
```

**Rule for future runs: never `git update-ref -d` or force-fetch inside the mounted checkout.**
If a commit needs amending, land it under a **new branch name** instead. Added to RUNBOOK.

### Next run (2026-08-18)

1. **Does the Page indexing report catch up to 10?** Expected 08-18/19. If it lags, re-verify by
   inspection — do not re-request pages that inspection already shows as indexed.
2. **First impressions on a non-homepage URL?** Check Performance → PAGES, not just QUERIES. Nine
   pages became eligible yesterday; this is the first run where a non-brand query could appear.
3. **Bing: did the 10 URL submissions cause a crawl?** Re-inspect `/` — "discovered but not
   crawled" should become crawled. If 24h of Request Indexing does nothing on Bing when it worked
   overnight on Google, that is a real asymmetry worth recording.
4. Do not touch the sitemap. Do not publish content. Do not re-ping IndexNow.


## 2026-08-16 — 🟢 THE PUSH LANDED. Bing was set up all along and reads the sitemap fine.

First non-flat run in six. Two premises that shaped the last four runs were **both wrong**, and
both were disproved by direct measurement today.

### 🟢 Four days of work is live

`origin/main` on GitHub is now **`67e587c`** — the tip of `seo/2026-08-15`. All five SEO commits
(`55045ae`, `f33d66d`, `6b6a5aa`, `4214ae7`, `67e587c`) are shipped and Vercel has deployed them.

Confirmed by measurement, not assumption: **`https://getweft.xyz/favicon.ico` returns 200.** That
is the rewrite committed on 08-14; it was 404 on every run from 08-14 through 08-15. The runbook's
one-second deploy check flipped. `check-live-urls.sh`: **15/15 return 200, zero redirects.**

*Note for the next run:* the **owner's local `main` is stale** (469be0b). Their checkout has not
been fetched since the push. Today's branch was therefore based on **GitHub's** `main`, not the
local one. Check both before branching — `git log origin/main` inside the mounted checkout reads
their stale local ref.

### 🔴🟢 Correction: Bing Webmaster Tools has been set up the whole time

Five consecutive runs recorded "Bing not set up — still the #2 priority." **That was wrong.**
Opened it today: `getweft.xyz` is a live property, and it has been since at least August 5.

This is the **same class of error as the GSC `/u/0/` vs `/u/1/` mistake**: the 08-11 run loaded
Bing once, landed on a signed-out marketing page, wrote "not signed in," and four later runs
copied that forward without rechecking. **A signed-out landing page is evidence about the browser
session, not about whether the property exists.** Re-check adverse findings before inheriting them.

### 🟢 The single most useful measurement today: Bing reads the same sitemap perfectly

Bing → Sitemaps, `https://getweft.xyz/sitemap.xml`:

| | |
|---|---|
| Status | **Success** |
| URLs discovered | **15** |
| Last submit | 8/5/2026 |
| Last crawl | 8/7/2026 |
| Sitemaps with errors | **0** |
| Sitemaps with warnings | **0** |

**This kills the "the sitemap file is broken" hypothesis outright.** A second independent search
engine fetches the identical file, parses it, and finds all 15 URLs with zero errors. Four days
of runs have been chasing a file defect that does not exist.

Sandbox checks agree and are now redundant: no BOM (first bytes are `<?xml`), strict
`ElementTree` parse OK, 15 `<loc>`, zero illegal control bytes, zero non-ASCII, `content-type:
application/xml`, correct `br`/identity encoding negotiation, `robots.txt` names the sitemap.

**Conclusion: Google's "Sitemap could not be read" is a Google-side condition, not a site defect.
Stop debugging the file.**

### 🟡 The GSC sitemap `Last read` column is blank but the drill-down is not

Worth writing down because it caused a real misdiagnosis. The **Sitemaps list view** shows
`Last read` as **empty**. Clicking through to the sitemap's own page shows **`Last read: 8/14/26`**
with the error **"Sitemap could not be read."**

Prior runs read the blank list column and concluded "Google never fetched it → server-side
problem." Google *did* fetch it. **Always open the drill-down.**

Also ran **URL Inspection → TEST LIVE URL on the sitemap URL itself** (new this run — prior runs
only live-tested the homepage). Result: **"URL is available to Google," tested Aug 16 07:09.**
Google's own infrastructure fetches the sitemap cleanly *right now*. So: file valid, Bing parses
it, Google's live fetcher reaches it — and the Sitemaps report still says it cannot be read. That
combination points at a stuck GSC record rather than anything reachable from our side.

### 🟢 Executed the 08-16 delete-and-re-add trigger

The trigger set by 08-15 fired (`Last read` still absent from the list view). Done today:

- **Removed** the sitemap (the `⋮` menu on the **drill-down page** has "Remove sitemap"; the
  kebab on the **list row** does **not** — its only two entries are greyed-out indexing links).
- **Re-added** immediately: *"Sitemap submitted successfully."* Submitted date now **Aug 16, 2026**.
- Status still displayed **Couldn't fetch** seconds after the fresh submit, with `Last read` blank.
  Recording that plainly rather than reading it as failure — it is too early to mean anything.

**This lever is now spent.** If the fresh record still reads "Couldn't fetch" with no `Last read`
in ~48h (**check 2026-08-18**), the remaining options are external, not on-site: leave the
sitemap alone and rely on internal links + `robots.txt` discovery, which is what Bing already
does successfully. Do not delete-and-re-add a second time; it produced no new information.

### 🟢 The real work today: 9 pages pushed into Google's priority crawl queue

With sitemap discovery dead for four days and only 1 of 15 pages indexed, **URL Inspection →
Request Indexing bypasses the sitemap entirely.** Newly justified this run because the pages
genuinely changed for the first time since 08-12.

Inspected each page first. **Every single one returned "URL is unknown to Google"** — with
`Last crawl: N/A`, `Sitemaps: No referring sitemaps detected`, and `Referring page: None detected`.
That is page-by-page confirmation that the discovery failure is **total**, not partial: Google has
never seen these URLs at all.

All nine returned *"Indexing requested — URL was added to a priority crawl queue"*:

1. `/vs/clay` — most time-sensitive (the Clay→Mesh rebrand intent competitors are already ranking for)
2. `/vs` — the hub; crawling it hands Google the internal links to the other four
3. `/vs/dex`
4. `/vs/notion`
5. `/vs/folk`
6. `/blog/why-another-personal-crm`
7. `/52-weeks`
8. `/about`
9. `/press`

Not requested (low value, quota): `/support`, `/feedback`, `/feature-requests`, `/privacy`,
`/terms`. `/` is already the one indexed page.

**This is the first run that has done something Google must respond to.** Next run's most
important number: does *Indexed* move off 1?

*Operational note for whoever automates this next:* the GSC inspection box is a controlled React
input. `form_input` sets the DOM value but React ignores it, and a plain click after dismissing a
modal does not focus it. What works reliably: **`triple_click` the box, then `type` the URL with a
trailing newline.** And the "Indexing requested" dialog is **modal** — `Escape` does not close it;
you must click **Dismiss** before touching the search box, or the next click lands on
`REQUEST AGAIN` and burns quota re-submitting the page you just did. That happened twice today.

### 🟢 IndexNow: first submission with something real to announce

`sh marketing/scripts/indexnow.sh --all` → all 15 URLs pre-checked 200, POST returned **HTTP 200**.

`--all` is the right call exactly once here and the reasoning should not be reused casually: this
deploy rewrote internal links on **every** page (44 `index.html` hrefs + 42 schemeless hrefs) plus
17 App Store links. That is a genuine site-wide change, which is the documented condition for
`--all`. Bing participates in IndexNow; Google does not.

### GSC numbers — flat, and flat is the honest word

| | 08-12 | 08-13 | 08-14 | 08-15 | 08-16 |
|---|---|---|---|---|---|
| Indexed | 1 | 1 | 1 | 1 | **1** |
| Not indexed | 4 | 4 | 4 | 4 | **4** |
| Impressions (90d) | 93 | 94 | 94 | 96 | **96** |
| Clicks (90d) | 5 | 5 | 5 | 5 | **5** |
| Avg position | 12.1 | 12.0 | 12.0 | 11.8 | **11.8** |
| External links | 33 | 33 | 33 | 33 | **33** |
| Internal links | 1 | 1 | 1 | 1 | **1** |

**Byte-identical to 08-15** — not even rolling-window drift this time. Queries unchanged for a
fifth run: `weft app` 16 · `w0yft` 7 · `welft` 1. Exclusions unchanged: 2 "Alternate page with
proper canonical", 1 "Page with redirect", 1 "Crawled - currently not indexed".

**None of today's work can appear in these numbers yet.** The deploy, the nine indexing requests
and the IndexNow ping all happened today; GSC reports on a 2-3 day lag. Judging them before
2026-08-19 would be reading noise.

Links: 33 external from 3 domains — apple.com 28, reddit.com 3 (**still our own self-posts**),
appagg.com 2. 1 internal. Identical for five runs. **There is still no third-party link.**

**Bing performance: 0 clicks, 0 impressions.** Site Explorer → Indexed URLs: **"No data available."**
So Bing has discovered all 15 URLs and indexed none of them. The discovery path works there; the
authority problem is identical. Bing being clean is not the same as Bing being useful yet.

### 🟡 New, small, real: `www.getweft.xyz` has no DNS record

`dig +short www.getweft.xyz` returns nothing; `curl` fails with "Could not resolve host". DNS
resolution works fine in the sandbox generally, so this is a real absence, not a tooling artifact.

It plausibly explains the **"DNS error <1%"** line in the 08-14 Crawl Stats read: for a `sc-domain`
property Google tries `www` too, and there is nothing to resolve. Impact is small and it is
**not** a cause of the indexing problem. Adding a `www` CNAME to the apex would silence it. DNS is
the owner's to change — logged, not actioned.

### ❌ A test that proved nothing — recorded so nobody repeats it

`curl http://getweft.xyz/` (port 80) returned "Connection refused," which looks alarming. It is
**not a finding**: `curl http://example.com` fails the same way from this sandbox, so **outbound
port 80 is blocked in the VM**. Discarded. Same discipline as the `curl -A Googlebot` lesson —
a check that cannot distinguish the hypothesis from the tooling is not evidence.

### Re-verified, unchanged

App Store (iTunes Lookup): `Weft: Personal CRM Journal` · v1.0.2 · released 2026-05-21 · current
version 2026-08-04 · **`userRatingCount: 0`** · `averageUserRating: 0` · min iOS 26.0.
**Still zero ratings at ~3 months.**

Competitor facts not re-verified — next due **2026-09-11**, per schedule. Nothing published today,
so nothing new could be wrong.

### Content

None. Correct number: the site now has nine pages sitting in a crawl queue and one indexed page.
Adding a tenth page would dilute the very signal we just asked Google to look at.

### 🔴 Still blocked on the owner — now down to one item

The push happened, which clears the biggest blocker. What remains:

**1. Our stale lock, now ~96 hours old.** Fifth consecutive run reporting it. 0 bytes,
`Aug 12 11:48`. The sandbox still cannot unlink it (the mount refuses cross-user delete).

```
rm -f ~/Developer/weft/.git/index.lock
```

**2. Distribution is still entirely owner-gated and still untouched after six runs.**
AlternativeTo, SaaSHub and Indie Hackers need an account created; the crm.org correction needs
mail sent as the owner; Reddit, Show HN and Product Hunt need posting publicly as the owner. An
automated run may not do any of those and should not. The copy in `LAUNCH-KIT.md` is written and
fact-checked and has been for five runs.

With the technical work now genuinely shipped and nine pages queued, **the link problem is the
whole remaining story.** 33 external links, 3 domains, zero of them third-party.

### Next run (2026-08-17)

1. **Indexed count — off 1 or not?** That is the headline. Also check whether the nine requested
   URLs have moved from "unknown to Google" to crawled.
2. Sitemap: fresh record's `Last read` — **check the drill-down, not the list column.** Real
   verdict due 2026-08-18; do not delete-and-re-add again.
3. Bing: has Site Explorer moved off "No data available" after the IndexNow ping?
4. Do not publish content. Do not re-diagnose the sitemap file — Bing parses it, it is fine.


## 2026-08-15 — flat for a fifth run; the blocker is unchanged and it is not technical

Nothing has reached production since 2026-08-12. Every measurable number is inside noise. The
honest summary of today is: **the site is fine, the work is done, and none of it is live.**

### 🔴 Unchanged blockers — both are owner actions, both are one command

**1. Our stale lock, now ~75 hours old.** Fourth consecutive run reporting it.

```
rm -f ~/Developer/weft/.git/index.lock
```

0 bytes, `Aug 12 11:48`. Attempted removal again from the sandbox today:
`rm: cannot remove ... Operation not permitted`. The mount refuses the cross-user unlink even
though our uid owns the file. This cannot be fixed from here.

**2. Four commits still only on the Mac.** `origin/main` is `64e0047`; `seo/2026-08-15` is
`+4` on top of it. Lock-proof form, needs no index and cannot be blocked:

```
git push origin seo/2026-08-15:main
```

**Confirmed undeployed by direct measurement, not assumed:** `https://getweft.xyz/favicon.ico`
still returns **404**. That is the rewrite committed on 08-14. If the push had landed, it would
be a 200.

### GSC, read today via `/u/1/`

| | 08-12 | 08-13 | 08-14 | 08-15 |
|---|---|---|---|---|
| Indexed | 1 | 1 | 1 | **1** |
| Not indexed | 4 | 4 | 4 | **4** |
| Impressions (90d) | 93 | 94 | 94 | **96** |
| Clicks (90d) | 5 | 5 | 5 | **5** |
| Avg position | 12.1 | 12.0 | 12.0 | **11.8** |
| External links | 33 | 33 | 33 | **33** |
| Internal links | 1 | 1 | 1 | **1** |
| Sitemap | Couldn't fetch | Couldn't fetch | Couldn't fetch | **Couldn't fetch** |

**Do not read the position move as progress.** 12.0 → 11.8 and 94 → 96 impressions come from a
*rolling* 90-day window: the window slid forward two days, dropping two old days and adding two
new ones. A two-impression change on a base of 94 is arithmetic, not a trend. Queries are byte
identical to the last three runs: `weft app` 16 · `w0yft` 7 · `welft` 1. Still zero generic terms,
still zero clicks on any of them.

Exclusion reasons unchanged: 2 "Alternate page with proper canonical", 1 "Page with redirect",
1 "Crawled - currently not indexed".

**Sitemap: still `Couldn't fetch`, `Type: Unknown`, `Last read` empty, 0 discovered pages** —
72h after the first submission and 24h after the 08-14 re-submission. Server side re-confirmed
clean today and I will not chase it further: `HTTP/2 200`, `content-type: application/xml`,
4,053 bytes, 15 `<loc>` entries, valid XML, `robots.txt` allows all and names the sitemap.

Per the 08-14 trigger the remaining lever is **delete the sitemap entry and re-add it**. I did
**not** pull it today. The re-submission was only 24 hours ago, and deleting now would destroy the
only evidence of whether that re-submission works. **Trigger stands for 2026-08-16: if `Last read`
is still empty tomorrow, delete and re-add.**

### 🟡 A number that did move, in the wrong direction

Crawl stats total requests over the trailing 90 days: **495 (08-14) → 454 (08-15)**. Same window
length, ~8% fewer requests. Google is crawling this site slightly *less* than it was. With
Discovery still at **2%** and Refresh at 98%, the picture is consistent and unflattering: Google
re-reads the homepage, finds nothing new, and gradually loses interest. Both hosts still report
"No problems" (getweft.xyz 450, www 4) and average response is 259 ms, so this is not a health
signal — it is an interest signal, and it is the thing the four unpushed commits were built to fix.

### First read of "By Googlebot type" — and the app-ads.txt decline is now settled for good

AdsBot **34%** · Page resource load 30% · Smartphone 20% · Image 11% · Desktop 5%.

So a third of all crawl traffic is AdsBot hitting `/app-ads.txt` daily and getting a 404 — which
is where the 20% 404 share comes from. **08-14 declined to fix this and that decision stands.**
Checked properly rather than re-litigated: crawl budget is only a constraint on large sites, and
at ~5 requests/day this site is nowhere near any budget. The 404s are cosmetic, Google states a
missing app-ads.txt does not affect Search, and publishing one for a product that sells no ads
would be a file asserting nothing. **Closed. Future runs: stop rediscovering this.**

### 🟢 Shipped: `indexnow.sh` was broken in exactly the way the runbook warns about

Opened the script to close the outstanding key-verification item and found a real defect.

**The script took no arguments.** Both the task procedure and `RUNBOOK.md` document it as
`sh marketing/scripts/indexnow.sh /changed/path` — it silently ignored anything passed to it and
POSTed a **hardcoded list of 10 URLs on every run**. That is precisely the "pinging unchanged URLs
gets the key throttled" failure both documents warn against, sitting inside the tool meant to
prevent it. The hardcoded list had also drifted out of date: it missed 5 of the site's 15 URLs
(`/vs`, `/vs/notion`, `/52-weeks`, `/press`, `/support`).

Rewritten. It now takes paths as arguments, rejects anything not starting with `/`, and — the part
that actually matters — **verifies each path returns 200 before submitting**, refusing the whole
batch otherwise. A 404 or a redirect inside an IndexNow payload is worse than no ping at all.
`--all` still exists for genuine site-wide changes, reading the live sitemap rather than a stale
literal. All three guard paths tested: no args → exit 2, `vs/clay` → exit 2, `/does-not-exist-xyz`
→ exit 1 with no POST.

**IndexNow key verified — closing BACKLOG 0c.** `https://getweft.xyz/0325d2ef1f3c51e28992f5b343647609.txt`
returns 200 and its body is exactly the key the script sends. The mechanism is sound; it just has
nothing to announce until a deploy happens.

### 🟢 Shipped: `marketing/scripts/check-live-urls.sh`

The 15/15 sitemap check has been run by hand three times and has caught two real bugs. It is now a
script, with the false-positive gotcha baked in (fresh `mktemp -d`, never a fixed `/tmp` path) and
deliberately no `curl -L`, so a redirect reports as a redirect instead of being followed to a
misleading 200. **Run today: 15/15 return 200, zero redirects.**

### Re-verified, unchanged

App Store (iTunes Lookup): `Weft: Personal CRM Journal` · v1.0.2 · released 2026-05-21 ·
**`userRatingCount: 0`** · minimum iOS 26.0. Still zero ratings at ~2.9 months. Name unchanged
since the 08-13 slug correction.

Links report: 33 external from 3 domains — apple.com 28, reddit.com 3 (**our own self-posts**),
appagg.com 2. 1 internal. Identical for four runs. There is still no third-party link to this site.

Competitor facts not re-verified: next due **2026-09-11**, per schedule.

### Competitive watch — the Clay→Mesh window is getting more crowded

`trywend.io` still holds three ranking pages on the rebrand intent. New since 08-12: **`use-apify.com`**
now ranks two more ("Clay (Mesh) Alternatives", "Clay Personal CRM Review 2026 — Now Called Mesh"),
alongside Dex's `/blog/mesh-review/` and a OnePageCRM roundup.

**This does not argue for writing pages.** Weft has one indexed page and no links; adding a sixth
comparison page to an unindexed site is the exact reflex the playbook forbids. It argues that the
distribution queue is time-sensitive, and that queue is entirely owner-gated.

### Nothing from LAUNCH-KIT was submitted, and nothing could be

AlternativeTo, SaaSHub and Indie Hackers require **creating an account**. The crm.org correction
requires **sending mail as the owner**. Reddit, Show HN and Product Hunt require **posting publicly
as the owner**. An automated run is not permitted to do any of those, and should not be. The copy
is written and fact-checked. Fifth consecutive run where this section reads the same.

### Recommendation: this task should pause, not repeat

Five runs, five flat entries. The site has no unfixed technical fault that an agent can find —
the last four runs each found and fixed one, and all four fixes are sitting unpushed. Continuing
to run this daily generates log entries, not traffic.

**The whole project is gated on roughly 20 minutes of owner time**, in this order:

1. `rm -f ~/Developer/weft/.git/index.lock`
2. `git push origin seo/2026-08-15:main` — ships four days of fixes
3. Sign in to Bing Webmaster Tools, import the property from GSC, submit the sitemap
4. Create the AlternativeTo listing (copy is ready in LAUNCH-KIT §1)

Suggest pausing the daily run, or dropping it to weekly, until at least 1 and 2 are done. Resume
daily once there is something new to measure.


## 2026-08-14 — 🔴 THREE days unpushed; found the redirect leak; first read of Crawl Stats

Flat again, and flat is honest — nothing has reached production since 2026-08-12. The lock we
left is still there, and it is now the whole story.

### 🔴 Read this first: our own stale lock has blocked the repo for ~50 hours

`/Users/amuwal_1/Developer/weft/.git/index.lock` — 0 bytes, timestamped **Aug 12 11:48**, still
present. Third consecutive run reporting it. The sandbox cannot delete it (`rm` → "Operation not
permitted"; the mount refuses the unlink even though our uid owns the file).

**Owner action, before anything else:**
```
rm -f ~/Developer/weft/.git/index.lock
```

Because of it, **three branches of finished work now exist only on the owner's Mac**:

| Branch | Commits ahead of `origin/main` | Status |
|---|---|---|
| `seo/2026-08-12` (local) | `55045ae`, `f33d66d` | not on GitHub |
| `seo/2026-08-13` | + `6b6a5aa` | not on GitHub |
| `seo/2026-08-14` (today) | + today's commit | landed locally, not on GitHub |

`origin/main` is still `64e0047`. Everything below from 08-13 and today is written, verified, and
invisible to the public site.

### 🟡 Process failure worth fixing: this run nearly redid a whole day of work

The run began by cloning **GitHub**, where 08-13's commits do not exist. So it independently
re-derived the bogus `SearchAction` and the schemeless-href findings that 08-13 had already made
and fixed. The duplication was caught only when the owner's checkout was inspected directly.

**New rule, added to RUNBOOK:** before any analysis, list `seo/*` branches in the owner's
connected checkout and diff them against `origin/main`. The connected checkout — not GitHub — is
the real head of this work while pushes are blocked.

### GSC, read today via `/u/1/` — flat on every axis

| | 08-12 | 08-13 | 08-14 |
|---|---|---|---|
| Indexed | 1 | 1 | **1** |
| Not indexed | 4 | 4 | **4** |
| Impressions (90d) | 93 | 94 | **94** |
| Clicks (90d) | 5 | 5 | **5** |
| Avg position | 12.1 | 12 | **12** |
| External links | 33 | 33 | **33** |
| Internal links | 1 | 1 | **1** |
| Sitemap | Couldn't fetch | Couldn't fetch | **Couldn't fetch** |

Queries unchanged: `weft app` 16 · `w0yft` 7 · `welft` 1. Exclusions unchanged: 2 "Alternate page
with proper canonical", 1 "Page with redirect", 1 "Crawled - currently not indexed".

**Sitemap re-submitted today**, per 08-13's 48h trigger. GSC returned "Sitemap submitted
successfully" and the Submitted date moved to Aug 14; status still reads "Couldn't fetch" and
`Last read` is still empty. Re-submitted rather than deleted-and-re-added — additive, reversible.
Next run: if still not fetched, the delete-and-re-add is the remaining lever.

### 🟢 First-ever read of Crawl Stats — and it found a real leak

Nobody had opened Settings → Crawl stats before. 495 requests over 90 days, avg 254 ms.

- **Host status: "No problems"** for both `getweft.xyz` (491) and `www.getweft.xyz` (4). This is
  independent confirmation of 08-13's live-test result: there is no server-side fetch problem.
- **By response: 200 = 56% · 301 = 20% · 404 = 19% · 304 = 4% · DNS error <1%.**
- **By purpose: Refresh 98%, Discovery 2%.** Google is re-reading the homepage and finding
  almost nothing new. That is the number that matches "1 indexed of 15".

**The 20% redirect share had a single cause, and it was ours.** Six pages linked the homepage as
`href="index.html"` — 44 links in all (`index.html`, `#feel`, `#pricing`, `#faq`, `#not`, plus one
`vs/dex`). Under `cleanUrls: true` + `trailingSlash: false`, `/index.html` **308s to `/`**.
Verified live: `curl /index.html` → `308 → /`. So a fifth of Google's crawl budget was being
spent re-discovering a redirect we pointed it at.

This is the same class of bug as the `/vs/` trailing-slash canonical found on 08-12 — a
self-reference naming a URL that redirects. **Fixed: all 44 now root-absolute.** Combined with
08-13's 42 schemeless hrefs, every internal `<a href>` on the site (298 of them) is now
root-absolute and resolves to a real page.

**The 404s are only two URLs**, both harmless-looking and now understood:
- `/app-ads.txt` — AdsBot, once daily since May, 85 of the ~93 404s. **Deliberately not fixed.**
  Weft sells no ads; publishing an app-ads.txt to silence a crawler would be a file that asserts
  nothing. Google states a missing app-ads.txt does not affect Search. Recorded as declined, not
  as an open item, so future runs stop re-finding it.
- `/favicon.ico` — real, small, and ours. The HTML points at `/assets/favicon.ico`, but browsers
  and crawlers request `/favicon.ico` at the root by convention, and that 404s. **Fixed** with a
  Vercel rewrite (no redirect).

### 🟡 The `ja` hreflang promises a page that does not exist — documented, NOT changed

Seven pages declare `hreflang="ja"` pointing at `?lang=ja`. Fetched
`https://getweft.xyz/?lang=ja` as Googlebot: **byte-identical to the English page** (67,046 bytes
both), **zero CJK characters**, `<html lang="en">`, canonical back to `/`. The i18n layer is
client-side, so a crawler never sees Japanese.

This is a **third** candidate for the 2 "Alternate page with proper canonical tag" exclusions.
08-13 already attributed them to the AppAgg referral URL and `?q={search_term_string}`; both of
those are real, and the `SearchAction` is now removed. So this is an additional duplicate source,
not a replacement diagnosis, and there are now more candidate URLs than there are exclusions —
which means at most some of them are actually counted. Whichever it is, Google is handling the
duplicate *correctly*: this is not a fault and is not blocking any real page.

**Not changed, on purpose.** Removing the `ja` annotations would be honest, but the owner is a
Tokyo developer with a `ja.json` in the tree, and whether Japanese gets server-rendered is a
product decision, not an SEO one. Two options for the owner in BACKLOG.

### Also fixed

`vs/notion.html` declared `hreflang="en"` with no `x-default`, alone among the five `/vs` pages.
Added.

### App Store — re-checked, unchanged

iTunes Lookup API: `Weft: Personal CRM Journal` · v1.0.2 (2026-08-04) · first released 2026-05-21
· iOS 26.0+ · Free · Lifestyle/Productivity · **`userRatingCount: 0`**. Still zero at ~2.8 months.
Canonical slug remains `weft-personal-crm-journal`; the old `weft-stay-close` slug still 301s, and
**the live site still serves the old one** — 08-13's fix for that is in the unpushed branch.

### Launch kit: nothing moved, and the reason is structural

AlternativeTo, SaaSHub and Indie Hackers all require **creating an account**; the crm.org
correction requires **sending mail as the owner**; Reddit and Show HN require **posting publicly**.
A scheduled run is not permitted to do any of those autonomously, and should not be. They have sat
at TODO for four runs because no agent run can clear them — only the owner can.

Stated plainly so it stops reading like neglect: **the link-building queue is owner-gated, and it
is now the binding constraint on the whole project.** The copy is written and waiting in
LAUNCH-KIT §1 and §3.

### Next run

1. `rm -f ~/Developer/weft/.git/index.lock`, then push. Nothing else matters until `origin/main`
   moves off `64e0047`.
2. Check the owner's checkout for unpushed `seo/*` branches **before** analysing anything.
3. Did the sitemap flip to Success after the 08-14 re-submit? If not, delete and re-add.
4. After deploy, re-check whether the 301 share falls from 20% and whether Discovery rises off 2%.
   That is the measurable prediction from today's fix.
5. Bing Webmaster is still not set up. Owner-gated.

---

## 2026-08-13 — flat numbers; two commits still unshipped; the brand name is crowded

Sitemap fetch failure definitively cleared as a server-side problem. Two strategic corrections:
the brand SERP is harder than recorded, and the Reddit "unprompted mentions" were our own posts.

### 🔴 First and loudest: two days on, two commits are still not pushed

`origin/main` is at `64e0047`. The owner's local `seo/2026-08-12` carries **two further commits
that exist nowhere else**:

- `55045ae` — orphan-page fix (`/vs`, `/press`, `/52-weeks` had zero internal links), 42 schemeless
  relative hrefs made absolute, 8 over-length titles, 9 over-length meta descriptions.
- `f33d66d` — removes the bogus `SearchAction` schema; records the real backlink data.

Verified against the live site rather than assumed. Today `https://getweft.xyz/` still serves
`search_term_string` twice, still says `vs Clay` in the footer, still emits `href="about"`,
`href="support"`, `href="vs/dex"` schemeless; `/vs/clay` still carries the 85-character title.
None of it is live.

This matters more than usual because of what GSC says: **internal links = 1.** `55045ae` is the
direct fix for the single most damning number in this log, and it has been sitting in a local
branch for a day. This is the same failure as 08-12 — work lands in the checkout and never
reaches production.

### 🔎 …and we probably caused it. A stale lock has been blocking the repo for 26 hours

`/Users/amuwal_1/Developer/weft/.git/index.lock` exists, 0 bytes, owned by the sandbox user,
timestamped **Aug 12 11:48** — the exact minute `f33d66d` was committed. Our own 08-12 run left
it behind, and a stale `index.lock` blocks `git checkout`, `git merge` and `git add` for the
owner. That is a plausible mechanical explanation for why those two commits were never pushed:
**it may not have been an oversight, it may have been us locking their repo.**

This is the *second* time. The 08-11 run left one that sat ~18h and blocked a checkout on 08-12;
RUNBOOK gained a cleanup check because of it, and the check was performed this run — but the
lock is created by the fetch itself, so checking afterwards catches it without preventing it.
The sandbox **cannot** delete it (`rm` → "Operation not permitted"; the mount refuses the unlink
even though the file is owned by our uid), so it must go in the report every single time.

**Owner action, first thing:**
```
rm -f ~/Developer/weft/.git/index.lock
```

Standing fix worth making: the push instructions already prefer
`git push origin <branch>:main`, which needs no index and cannot be lock-blocked. Keep using that
form, and lead the report with the `rm` rather than burying it.

### GSC, read today via `/u/1/` — flat

| | 2026-08-12 | 2026-08-13 |
|---|---|---|
| Indexed | 1 | **1** |
| Not indexed | 4 | **4** |
| Impressions (90d) | 93 | **94** |
| Clicks (90d) | 5 | **5** |
| Avg position | 12.1 | **12** |
| External links | 33 | **33** |
| Internal links | 1 | **1** |
| Sitemap | Couldn't fetch | **Couldn't fetch** |

Queries unchanged: `weft app` 16 · `w0yft` 7 · `welft` 1. Flat, and flat is the honest reading —
nothing shipped since yesterday, so nothing should have moved.

### 🟢 Sitemap "Couldn't fetch": server side is definitively clear

Used **URL Inspection → TEST LIVE URL** on `https://getweft.xyz/sitemap.xml`. Result:
**"URL is available to Google."** That is a real-time fetch from Google's own infrastructure, so
it is proof rather than inference.

**And it retired a bad check.** The 08-12 run cleared the server side with `curl -A Googlebot` →
200. That was never valid evidence: **getweft.xyz sits behind Cloudflare** (nameservers
`erin/denver.ns.cloudflare.com`, `server: cloudflare`) in front of Vercel, and Cloudflare
classifies bots by IP and reverse DNS, not by user-agent string. A UA-spoofed curl from a random
datacentre IP tells you nothing about what real Googlebot sees. The live test is the only check
that settles it. **Rule: never clear a crawler-access question with a spoofed user-agent.**

Also recorded: inspection reports `sitemap.xml` itself as "URL is unknown to Google", last crawl
`N/A`. Google has genuinely never fetched it — consistent with a queue delay, not a rejection.

So: nothing to fix. If the status has not flipped by **2026-08-14** (48h), remove the sitemap in
GSC and re-submit. Do not go chasing the server.

### 🔴 Correction: the brand SERP is much more crowded than the playbook says

PLAYBOOK described the brand fight as contested by `weft.io` (logistics) and "weft" the textile
term. Ran the actual `weft app` SERP (`hl=en&gl=us`). Page one is dominated by **other live
products named Weft**:

| Product | Where | Verified |
|---|---|---|
| **Weft — Your Wardrobe, Elevated** | **getweft.app** | title fetched, live |
| Weft — Weave work that ships (Scrumban) | letsweft.com | title fetched, live |
| Weft.ai — price tracker | App Store, 5.0 (2) | SERP |
| Weft: Mind Maps | App Store, listed 4 days ago | SERP |
| WEFT FM — community radio 90.1 | weft.org, Play 4.9 (9) | SERP |
| Cityweft | app.cityweft.com | SERP |

`getweft.app` is **one TLD away from getweft.xyz** and is a different product. That is a standing
confusion risk, not just a ranking problem.

**What this changes.** "Get the brand query to top-3" was recorded as the cheapest near-term win.
Against five active same-name products it is not cheap, and the bare term `weft app` may not be
worth fighting for at all — much of its volume is not looking for this product. The winnable
query is the **qualified** one: `weft personal CRM`, `weft journal app`. Retarget accordingly.

### 🟢 Google's AI Overview already describes Weft correctly

On a `"getweft.xyz"` query, getweft.xyz returns **first**, with the intended title and
description, and the AI Overview summarises the product accurately — on-device, no cloud sync, no
AI or streaks, gentle nudges, free on the App Store. The AI-surface groundwork (`llms.txt`, FAQ
JSON-LD, server-rendered copy, no client-side rendering) is doing its job. Narrow, but real, and
it is the first evidence that any of it works.

### 🔴 Correction: the 3 Reddit links are our own posts

08-12 read them as unprompted third-party discussion and called them "a warmer starting point."
They are not. Both traceable posts are self-posts by `u/Cold-Tear-968`:

- r/apps — "[iOS] I made Weft — a calm personal CRM…" · **1 upvote, 0 comments**
- r/sideprojects — same post

No third-party thread exists. LAUNCH-KIT §5 is a cold start, and the 1-upvote/0-comment result on
r/apps is itself a data point about that copy.

### 🟡 Undocumented channel: there is an active Instagram presence

Searching `"getweft.xyz"` surfaced an official account **`weft.stay.close`** plus a steady stream
of creator posts ending "Free on the App Store — getweft.xyz": `itsalexalexander` (180+ likes, 1
week), `heartfelt_writing_journey` (400+ likes), `friendshipforadults`, `after5co`,
`journalbyalina`, `thetinywisdom`, `linesbyiman`, `sea.scary.in`, `dr.hiacynta`.

**This log has never mentioned it.** Instagram links are `nofollow` and will not move GSC's
referring-domain count, so it does not contradict any measurement here — but it means acquisition
is not idle while SEO is flat, and an SEO agent reasoning about "no distribution" has been working
from an incomplete picture.

**Question for the owner:** is this paid UGC, a creator programme, or organic? It changes what
"0 App Store ratings after 2.7 months" means — if these posts are driving installs and still
producing no ratings, the problem is the in-app ask, not reach.

### Shipped: App Store links now point at Apple's canonical slug

Apple has changed the listing slug. Measured today:
`…/weft-stay-close/id6770074864` → **301** → `…/weft-personal-crm-journal/id6770074864`.

All **17** links across 9 pages updated, removing a redirect hop from every download CTA on the
site. LAUNCH-KIT said "the slug is still `weft-stay-close` and should not be corrected" — that was
true on 08-12 and is false now; corrected there.

`trackName` re-checked and unchanged: `Weft: Personal CRM Journal`, v1.0.2, first released
2026-05-21, requires iOS 26.0, free, Lifestyle/Productivity, **`userRatingCount: 0`**.

### Post-deploy audit: clean

All **15** sitemap URLs fetched — **15/15 return 200**, zero redirects. The `/vs/` trailing-slash
bug fixed on 08-12 is confirmed live and gone. Backlog item satisfied for this deploy.

*(Method note: an earlier pass in this run appeared to show `/vs/` still 308ing. That was a stale
`/tmp/urls.txt` left by a previous run which a failed write did not overwrite — the shell reported
`Permission denied` and the loop silently read the old file. Write scratch files to a fresh
`mktemp -d`, and treat a failed write followed by a plausible result as a red flag.)*

### Content: none

Fifth run at zero, and the reason is sharper than before: internal links = 1, and the fix for that
is written and unpushed. Adding pages to a site Google has crawled and judged thin — while the
plumbing fix sits in a branch — would be the wrong move.

### Next run

1. **Were `55045ae` and `f33d66d` pushed?** Check first, say it loudly if not.
2. Sitemap status. If still "Couldn't fetch" at 48h+, remove and re-submit in GSC.
3. **After** the deploy lands: Request Indexing on `/` and `/vs`, and run
   `sh marketing/scripts/indexnow.sh` for the changed paths. Not before — it would re-cache the
   old pages.
4. Bing Webmaster Tools is now the top blocked item and has been for three runs.
5. Ask the owner about the Instagram channel.

---

## 2026-08-12 (later) — 🟢 MAJOR CORRECTION: the site IS verified and IS indexed

The owner opened Search Console and it was simply there. Everything below was then read
first-hand from GSC. **The core premise of the previous three runs was wrong.**

### What was wrong, and why

- **"Not verified in GSC" — false.** `sc-domain:getweft.xyz` has existed all along, under the
  owner's **second** Google account (`/u/1/`). The 08-11 run checked `/u/0/`
  (`amitmuwal@cuon.co.jp`), got "you do not have access," and reported a root cause. The playbook
  had explicitly flagged "it may be verified under a different Google account" as a caveat — and
  the run under-weighted its own caveat and led with the confident version. That is the actual
  process failure worth remembering, more than the wrong fact.
- **"Not indexed" — false.** GSC shows 1 page indexed and real search traffic.
- **Root cause of the wrong reading:** the `WebSearch` tool does not honour `site:`. Three runs
  fed it `site:getweft.xyz`, got generic `.xyz` TLD marketing pages, and scored that as "no
  results → not indexed." An unrelated result set was never evidence of anything. Recorded as a
  hard rule in PLAYBOOK and RUNBOOK: **GSC is the only source for index state.**

### The real numbers (GSC, read 2026-08-12)

**Page indexing:** 1 indexed · 4 not indexed —
2 "Alternate page with proper canonical tag", 1 "Page with redirect",
1 "Crawled - currently not indexed". So Google knows **5 URLs; the sitemap lists 15.**

**Performance, last 90 days:** 93 impressions · 5 clicks · 5.4% CTR · average position 12.1.

**Top queries:** `weft app` 16 impr · `w0yft` 7 · `welft` 1. All brand-navigational or typos.
Zero generic category terms — consistent with 1 indexed page and no authority.

### Shipped: sitemap submitted

Sitemaps was empty — `0 of 0`. **This part of the old diagnosis was real.** Submitted
`https://getweft.xyz/sitemap.xml` with the owner's explicit approval; GSC confirmed
"Sitemap submitted successfully" and the row now reads 1 of 1.

Status immediately after submission: **"Couldn't fetch", 0 discovered pages.** Checked the
obvious server-side causes and found none — as Googlebot: HTTP 200, `application/xml`, 4054 bytes,
zero redirects, parses as XML, 15 `<loc>` entries, no BOM before `<?xml`; `robots.txt` both
allows all and declares the sitemap. This is most likely the familiar transient state GSC shows
before it has actually attempted a fetch. **Not treating that as settled — next run must confirm
it flipped to "Success".** If it has not within ~48h, it is real and worth chasing.

That single submission plausibly matters more than anything else done this week: 10 of 15 URLs
were undiscovered purely because nothing ever told Google they existed.

### What this changes strategically

The framing shifts from "invisible to Google" to **"discovered, thin, and losing its own brand."**

- Position **12.1 for the site's own name** is the sharpest problem. A brand query should return
  1-3. `weft` is a textile term and `weft.io` is an established logistics company, so the brand
  SERP is contested. This is the most winnable near-term fight — and it is won with links and
  mentions, not pages.
- 1 indexed page and 0 referring domains. "Crawled - currently not indexed" is Google saying it
  looked and was unimpressed. More pages do not answer that; external signals do.
- The content ceiling stays at ~0-1/day for now. The reason changed but the answer did not.

### Also this run

- The competitor corrections were finally pushed as `seo/2026-08-12`, but the merge to `main`
  failed on a stale `.git/index.lock` **left by our own 08-11 run** — 0 bytes, ~18h old, owned by
  the sandbox user. The sandbox could not delete it (mount refuses cross-user unlink). Handed the
  owner `rm -f` plus `git push origin seo/2026-08-12:main`, which needs no checkout and cannot be
  lock-blocked. RUNBOOK now carries a cleanup check and that push form.
- Inline `#` comments in paste-ready command blocks broke on the owner's zsh
  (`interactive_comments` off) and were parsed as arguments. No comments in command blocks.
- **As of this entry the live site still serves the stale competitor facts** — the merge had not
  landed yet.

### Post-deploy audit — found and fixed the "Page with redirect" exclusion

The competitor corrections deployed (Vercel, commit `7a2a604`) and were verified live: `/vs/clay`
now titles "Weft vs Mesh (formerly Clay)" with zero `Mac-first`, `/vs/folk` reads $288/year,
`/vs/dex` reads $12/$20 per month. Only the one deliberate `clay.earth` rename sentence remains.

While checking, `/vs/` returned **308**. Chased it, and it is a real self-inflicted indexing bug
that maps directly onto a GSC exclusion:

- `vercel.json` sets `"trailingSlash": false`, so `/vs/` permanently redirects to `/vs`.
- But `sitemap.xml` listed `https://getweft.xyz/vs/`, and `marketing/vs/index.html` pointed its
  **canonical, both hreflang alternates, and `og:url`** at the same trailing-slash form — plus the
  four comparison pages linked `/vs/` in their breadcrumb JSON-LD.

So every self-reference for that page named a URL that redirects. That is almost certainly the
**"Page with redirect" = 1** exclusion, and plausibly feeds the canonical-alternate count too.
Fixed across 6 files; sitemap now has 0 trailing-slash URLs other than the root.

Second bug found the same way: `/blog/` → 308 → `/blog` → **404**. It appeared only inside the
blog post's `BreadcrumbList` JSON-LD as a "Blog" item — a breadcrumb asserting an index page that
has never existed. Removed the phantom item and renumbered; there is exactly one post, so the
honest breadcrumb is Weft > post.

Neither was findable from GSC's summary alone — both surfaced from auditing the live site against
the sitemap. Worth repeating after any deploy: **fetch every sitemap URL and assert 200.**

Validated after editing: all JSON-LD parses, sitemap and feed parse as XML, 15 URLs intact.

### Full technical audit + fixes — the discovery problem, found and fixed

Crawled all 15 sitemap URLs as Googlebot and rebuilt the internal link graph. The finding
explains the indexing numbers almost exactly.

**Three pages were unreachable by crawl — zero internal links, from anywhere:**
`/vs` (the comparison hub), `/press`, `/52-weeks`. They existed only in a sitemap that had
never been submitted, so there was no path to them at all.

**And the arithmetic lines up.** The homepage's only content links were `/vs/clay`, `/vs/dex`,
`/vs/folk`, `/vs/notion` and `/blog/why-another-personal-crm`. That is 5 pages — and GSC knows
about exactly 5 URLs. Google indexed the homepage and crawled what the homepage pointed at.
Everything else was invisible: no links in, no sitemap. This was never a penalty or a quality
problem. It was a plumbing problem.

Fixed:

- **`/vs` linked from 7 pages** (was 0) — "All comparisons" at the top of every Compare column.
  A hub page with no inbound links is the worst kind of orphan; it is the page meant to
  distribute authority to the four comparisons.
- **`/52-weeks` linked from 7 pages** (was 0), **`/press` from 14** (was 0).
- **42 schemeless relative hrefs made absolute** (`href="support"` → `/support`). They resolved
  correctly from `/` but would silently break from any nested path.
- **8 titles over Google's ~62-char display limit, shortened.** The worst was `/vs/clay` at 85
  chars — a third of it never displayed. Meaning and keywords preserved.
- **9 meta descriptions over ~160 chars, shortened.** Same reason.
- **Footer label "vs Clay" → "vs Mesh (Clay)"**, catching a spot the rename sweep had missed.
- **`en.json` kept in sync** for the two i18n-bound pages (`/`, `/terms`) so
  `inline-i18n-defaults.mjs` stays a no-op rather than reverting the new titles.

Verified after: 0 orphans, 0 titles over 62c, 0 descriptions over 160c, all JSON-LD parses,
sitemap and feed parse, all HTML tags balanced, `en.json` matches the inlined HTML.

*One false alarm worth recording so it is not re-investigated:* a naive `<ul>` grep reported an
imbalance on `/feature-requests`. It was the grep — it missed `<ul class="...">`. An
attribute-aware check shows every tag balanced. Do not trust bare-tag greps for markup checks.

### GSC drilldown — two more corrections, and a real bug

Stopped inferring and read the actual excluded URLs.

**I was wrong about the redirect exclusion.** Earlier today I said `/vs/` was "almost certainly"
the "Page with redirect" entry. It is not. The affected URL is **`http://getweft.xyz/`** — the
plain-HTTP homepage redirecting to HTTPS. That is normal, correct, and present on every HTTPS
site. Nothing to fix. The `/vs/` trailing-slash fix was still worth making on its own merits, but
it did not cause this and the exclusion will not clear because of it. Flagged so a future run does
not "validate fix" and wonder why nothing changes.

**"Alternate page with proper canonical tag" (2)** — both are homepage variants, both correctly
canonicalised, both benign:

- `https://getweft.xyz/?from=AppAgg.com&utm_campaign=AppAgg.com&utm_medium=referral&utm_source=AppAgg.com`
- `https://getweft.xyz/?q={search_term_string}`

The first is benign *and informative* — it is a referral URL, i.e. evidence of an inbound link.

**The second is a real bug, now fixed.** The homepage `WebSite` schema declared a
`potentialAction: SearchAction` with `urlTemplate: https://getweft.xyz/?q={search_term_string}`.
**The site has no search feature at all** — zero forms, no search input. So the markup advertised
a capability that does not exist, and Google dutifully crawled the literal placeholder as a URL.
Removed the `potentialAction` block; the other five schema types on the page are untouched and all
16 JSON-LD blocks across the site still parse.

### 🟢 Third false premise dead: the site is NOT at zero referring domains

GSC Links: **33 external links from 3 domains.**

| Linking site | Links |
|---|---|
| apple.com | 28 |
| **reddit.com** | **3** |
| appagg.com | 2 |

All target the homepage. The apple.com links are the App Store listing's "developer website"
field (the anchor text appears in English, Arabic, Spanish and Italian, which is the App Store
localising that label) — low value individually, but they are real and they are almost certainly
how Google discovered the site in the first place.

**The Reddit links are the interesting ones.** Three links, unprompted, before any outreach. GSC
will not reveal the source URLs for a domain property, so finding the threads is a manual job —
but somebody has already talked about this app somewhere, and that is a warmer starting point for
the LAUNCH-KIT Reddit section than a cold post.

**Internal links: 1.** Google found exactly one internal link across the whole site. That is the
single most damning number in this log, it corroborates the orphan finding precisely, and the
footer work done today is the direct fix for it.

### Deliberately NOT done: Request Indexing

Considered and rejected for now. Requesting indexing crawls the page *as it is at that moment*,
and the fixes from this run are committed but **not yet deployed**. Requesting now would have
Google re-cache the pre-fix pages. The correct order is deploy first, then request indexing on
`/` and `/vs`. Left for the owner or the next run.

### Next run

1. **GSC first, via `/u/1/`, with `&hl=en`.** Did the sitemap flip to "Success"? Did discovered
   pages rise? Did indexed rise off 1?
2. Confirm `main` merged and the Clay/Folk/Dex corrections are actually live.
3. Bing Webmaster — import from GSC now that the property is confirmed.
4. Then LAUNCH-KIT top-down. Links are now the main lever, not a prerequisite.

---

## 2026-08-12 (earlier)

**Index check — NO CHANGE. Still not indexed.** Day 3 of measurement, flat.

- `site:getweft.xyz` → no results for the domain; only generic `.xyz` TLD pages.
- Exact H1 `"Remember the people you love — one line at a time"` → no results, only unrelated
  quote-collection pages.

Flat is the expected reading. Nothing upstream has changed that would make indexing possible.

### 🔴 The main finding: yesterday's corrections never shipped

`origin/main` is still at `469be0b`. Branch `seo/2026-08-11` is **not on GitHub** —
`git ls-remote --heads origin` lists only `main`, `release/1.0.2` and `seo/sitemap-lastmod`.
The branch was landed into the owner's local checkout on 2026-08-11 and never pushed.

Confirmed against the live site rather than assumed. `https://getweft.xyz/vs/clay` today still
serves `Mac-first` three times and links `clay.earth` twice; `/vs/folk` still says
`$216+/year`; `/vs/dex` still says `$144/year ($12/month)`. So for a second day the site has been
publishing three false claims about competitors, including an entire comparison page written
against a product name that was retired in June 2025.

Nothing about yesterday's diagnosis was wrong. The work simply did not reach production, and a
day of it was nearly lost — the only copy was an unpushed branch in a scratch clone that a
container reset would have destroyed.

**Recovered.** Yesterday's commit was extracted with `git format-patch` and re-applied onto
`seo/2026-08-12`, which now carries both days' work. Re-verified after applying: no `Mac-first`
and no live `clay.earth` reference survives except the one deliberate sentence on `/vs/clay`
explaining the rename.

### GSC + Bing: blind this run

The Chrome bridge was connected (one macOS browser, local) but unusable. Search Console never
settled; Bing Webmaster returned `Frame with ID 0 was removed`; and a control navigation to
`example.com` also timed out after 45s waiting for `document_idle`. So this is the bridge or a
sleeping/locked desktop, not a GSC-specific problem — a scheduled run at 07:00 with nobody there
to clear a pending extension prompt is the likely cause.

**Stated plainly: this run could not confirm whether GSC verification has happened since
yesterday.** That is weaker information than yesterday, when the answer was a definitive "not
verified." Recorded as `unknown`, not carried forward as `NO`.

### Competitor facts — all four re-verified today, first-hand

Re-verified rather than trusted, because this run re-ships yesterday's claims and the runbook
forbids reporting anything not actually checked this run. Each against the vendor's own page:

- **Mesh** (me.sh/pricing) — Personal free up to 1,000 contacts, credit card required; Pro $10/mo;
  Team $40/seat/mo. Site footer lists macOS, web, Windows & iOS. Matches what shipped. ✅
- **Folk** (folk.app/pricing) — Standard $24/member/mo billed yearly, shown on the page as
  **$288 billed yearly**, or $30/mo billed monthly. Confirms the correction from `$216+`. ✅
- **Dex** (getdex.com/pricing) — Premium **$12/mo**, Professional **$20/mo**, with an
  Annual (40% off) / Quarterly (20% off) / Monthly toggle. The annual total still is not
  derivable from the page, so quoting per-month rates remains the honest call. Page also states
  "Start a 7-day free trial today," confirming the free-tier fix. ✅
- **Notion** (notion.com/pricing) — Free $0, Plus **$10/member/mo**, Business $20. The `/vs/notion`
  claims are correct. **Clears the oldest open maintenance item** — unchecked since May 2026.

The Automattic acquisition claim was also sourced properly this time: TechCrunch, 2025-06-12,
"Automattic acquires relationship manager Clay." Safe to state in the crm.org email.

### App Store: 0 ratings confirmed — and the app has been renamed

Queried the iTunes Lookup API directly (the HTML listing returns 0 bytes to this sandbox):

- `userRatingCount: 0`, `averageUserRating: 0` — **independently confirmed, no longer carried
  forward from notes.** Clears a backlog item.
- `releaseDate: 2026-05-21`, so the app is ~2.7 months old, not 3.
- `version: 1.0.2`, released 2026-08-04. `minimumOsVersion: 26.0` — confirms the "iOS 26 only"
  line in the Show HN draft. `formattedPrice: Free`. Genre Lifestyle / Productivity.
- **`trackName` is now `Weft: Personal CRM Journal`.** The launch kit was written when the app was
  "Weft — Stay Close."

That rename matters more than it looks. The AlternativeTo submission copy carried a name that no
longer matches the store listing, and a directory entry whose name disagrees with the App Store is
the kind of mismatch that gets a listing rejected or quietly de-duplicated. Fixed in LAUNCH-KIT §1,
with the old name kept as a former-name note since the store URL slug is still `weft-stay-close`.

### Competitive signal worth recording

Searching the Clay rebrand surfaced **trywend.io** — a rival personal CRM running this exact
playbook and winning it: "What Happened to Clay (clay.earth)? Clay Is Now Mesh", "Mesh (formerly
Clay) Alternatives in 2026", "Wend vs Mesh, formerly Clay (2026)". Dex is also ranking a
`/blog/mesh-review/` page.

Two honest readings. The strategy is sound — the rename genuinely is live search intent, and
`/vs/clay` is aimed at it correctly. But competitors are already indexed and answering that query
today, so this window is being consumed while Weft is invisible. It is an argument for urgency on
verification and links, not for writing more pages.

### Content

None. Correct number while unindexed — this is the third run in a row where the ceiling is zero
and the reason has not changed.

### Next run

1. Re-check index status.
2. **Check whether `seo/2026-08-12` was pushed.** If two days of corrections are still unshipped,
   say so first and loudly — it outranks everything else in this file.
3. Re-attempt GSC/Bing. If the bridge works, the first question is still verification + sitemap.
4. If GSC is verified: AlternativeTo and the crm.org correction email, in that order.

---

## 2026-08-11

**Index check — NO CHANGE. Still not indexed.**

- `site:getweft.xyz` → no results for the domain. Search engine returned generic `.xyz` TLD pages.
- Exact H1 `"Remember the people you love — one line at a time"` → no results. Only unrelated
  quote-collection pages.
- `getweft.xyz Weft personal CRM iOS` → no results mentioning the domain. (The Crunchbase "Weft"
  entry that surfaces is a 2013 logistics company at weft.io — unrelated, and worth remembering so
  it isn't mistaken for progress later.)

Day 2 of measurement, flat. Expected — nothing has changed upstream to make indexing possible.

### 🔴 Root cause found: getweft.xyz is not verified in Google Search Console

First run with access to the owner's browser, and it immediately answered the open question the
playbook flagged as the prime suspect.

Loaded GSC in the owner's logged-in Chrome. The session is signed in as `amitmuwal@cuon.co.jp`
and lands on `sc-domain:kurogane.app` — a different property, which shows the login works and GSC
is in use. Then:

- `sc-domain:getweft.xyz` → "You do not have access to this property"
- `https://getweft.xyz/` (URL-prefix variant) → same

So the domain was never added under this account, and the sitemap was therefore never submitted.
**Google may simply not know the site exists.** That is consistent with every other measurement:
crawlers get HTTP 200, robots and sitemap are clean, the H1 is server-rendered — and yet nothing
is indexed and no page anywhere links in. With no links and no submission there is no discovery
path at all.

*Caveat, stated plainly:* it is possible getweft.xyz is verified under a different Google account
(the owner also has a personal Gmail). Check that before re-verifying, to avoid a duplicate.

**Bing Webmaster Tools:** not signed in on this browser — landed on the signed-out marketing page.
Cannot confirm whether the site is submitted to Bing. Also unverified, in effect.

Did **not** attempt verification. It needs DNS/registrar access and is an account-settings change;
that is the owner's to do. Steps are written out in `LAUNCH-KIT.md` §0a.

### Shipped: competitor fact corrections

Ran the ≥30-day re-verification against each competitor's own pricing page. Found three real
errors, one severe. All fixed and validated.

**1. Clay no longer exists under that name — severe.** `/vs/clay` described "Clay (clay.earth)" as
a "beautiful Mac-first personal CRM" throughout. Clay was acquired by Automattic in June 2025 and
rebranded to **Mesh** (me.sh). Mesh's own site says "Available on macOS, Windows, Web, Android &
iOS" — so "Mac-first" was false too, independent of the rename. An entire comparison page was
arguing against a product under a retired name and a wrong platform story.

Fixed by rewriting the page around Mesh while **keeping the `/vs/clay` URL**. Deliberate call:
people still search "Clay", "what happened to Clay" is live intent, and moving the URL would have
cost the sitemap entry and any future equity for nothing. The page now opens by explaining the
rename, which is genuinely useful to a searcher and is the kind of thing answer engines quote.
"Clay" is retained in the title, H1, meta and schema `alternateName` so the keyword still matches.

Verified against me.sh/pricing: Personal free up to 1,000 contacts (credit card required), Pro
$10/mo billed annually for unlimited, Team $40/seat/mo. Updated the free-tier row (was "Limited
free / trial"), the people-cap row (was "Unlimited"), and the platform row. The ~$120/yr price
claim held up and was kept, restated as "$10/mo billed annually".

**2. Folk price was wrong.** Page claimed "$216+/year (team pricing)". folk.app/pricing lists
Standard at $24/member/month billed yearly = **$288/year**, or $30 billed monthly. Corrected in
the table and the prose.

**3. Dex price was unverifiable as stated.** Page claimed "$144/year ($12/month)". getdex.com's
pricing page shows Premium $12/mo and Professional $20/mo with an annual/quarterly/monthly toggle,
and it is not determinable from the page whether $12 is the annual-billed or monthly rate.
Replaced the derived annual figure with the two per-month prices, which are stated outright.
Also corrected the free tier from "Limited trial" to the stated "7-day free trial".

Swept the rest of the site for knock-on staleness: the `clay.earth` outbound link on the `/vs`
hub, "AI-heavy Mac-first" descriptors in three cross-page related-links blocks, the `/vs` hub
bullet, and the `feed.xml` summary. All updated. 41 edits total across 6 files.

Validated after editing: JSON-LD parses on all five `/vs` pages, `feed.xml` and `sitemap.xml`
parse as XML, comparison tables still have 3 cells per row, no `Mac-first` or live `clay.earth`
references remain.

**Not re-verified this run:** `/vs/notion` price claims ($10/mo Plus, free plan). Flagged in
BACKLOG. App Store rating count carried forward from prior notes as 0, not independently checked.

### Also: `seo/` did not exist

Cloned the repo and `seo/` was absent from `main` and from every branch — `git log --all -- seo/`
returns nothing, so the setup work referenced by the task was never merged. Recreated the memory
files from scratch this run: `PLAYBOOK.md`, `LAUNCH-KIT.md`, `RUNBOOK.md`, `LOG.md`, `BACKLOG.md`,
`metrics.csv`. Future runs now have memory, assuming this lands.

Two scripts the task procedure calls for are also missing: `marketing/scripts/build_page.py` and
`marketing/scripts/update_sitemap.py`. Only `indexnow.sh`, `iap-promo-images.py` and
`inline-i18n-defaults.mjs` exist. Noted in RUNBOOK and BACKLOG.

### Shipping arrangement resolved

The push failure was diagnosed properly rather than worked around. The sandbox is a separate Linux
VM with no `/Users` and no `~/.ssh`; the remote is SSH, so the key is simply absent. Network is
fine — `ssh -T git@github.com` reaches GitHub and returns "Permission denied (publickey)", and
port 22 is open.

The owner connected their checkout at `/Users/amuwal_1/Developer/weft` instead of mounting `.ssh`,
which is the right call — the private key stays on the Mac and is never readable in the sandbox.
Branch `seo/2026-08-11` was landed directly in their repo via
`git fetch /tmp/weft seo/2026-08-11:seo/2026-08-11`, which does not touch their working tree.
They were mid-release on `release/1.0.2` with six untracked files; all left alone. Verified with
`git fsck` and by re-parsing JSON-LD out of the branch contents.

Full procedure now written up in `RUNBOOK.md`. Future runs should commit into the connected
checkout and report the push commands, not produce patches.

### Next run

1. Re-check index status.
2. Check whether GSC verification happened. If yes: submit sitemap, request indexing on `/`, and
   record the first real impression numbers.
3. If GSC is verified, AlternativeTo and the crm.org correction email are the next two actions —
   both are written and ready in LAUNCH-KIT.
