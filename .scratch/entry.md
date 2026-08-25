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
