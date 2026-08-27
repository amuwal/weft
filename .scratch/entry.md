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
- IndexNow pinged for **only** the two changed paths, `/vs` and `/vs/notion`.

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

