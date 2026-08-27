# Backlog

Ordered by value. Move items to `LOG.md` when done.

## Blocked on the owner (highest value, cannot be agent-executed)

- [ ] 🔴 **SEND THE FOUR GMAIL DRAFTS — day 4, and still the single highest-value action in this
      project.** Verified unsent again on 2026-08-28 by reading Gmail directly: all four are still
      labelled `DRAFT`, and a search of **Sent** for the four recipients returns nothing.
      `info@crm.org` · `hello@yourpond.io` · `hello@blablanote.com` · `support@dextr.app`.
      Fifteen days at zero clicks and fifteen runs at zero third-party links are both downstream
      of this. One click each. *(Detail and rationale in the original item below.)*

- [ ] 🔴 **Delete the stale git lock — the sandbox cannot.** `.git/index.lock` is present again in
      the mounted checkout, dated **Aug 27 07:18** (a run that started and did not finish; there is
      no `seo/2026-08-27` branch and no 08-27 log entry). It blocks *your* git commands, not the
      agent's.
      ```
      rm -f ~/Developer/weft/.git/index.lock
      ```

- [x] ~~🔴 **The `seo/` memory has forked.**~~ 🟢 **RESOLVED 2026-08-28 by merging.** `origin/main`
      (`b1f1553`, the 08-26 run) and local `main` (`e563c0f`, "SEO 2026-08-24..25") were
      **divergent** — neither contained the other. `seo/2026-08-28` is a true merge of both and
      nothing was dropped. **The 08-26 entry was written without sight of 08-24/08-25 and
      re-derives things they had settled; read it with that in mind.**
      *Prevention is now Runbook rule 0c: check ancestry in both directions before branching.*

- [ ] 🟡 **Page indexing report: anomaly trigger tripped, do not act yet.** `Last update` has read
      `8/21/26` on four consecutive reads (08-24 → 08-28) and is seven days stale. Independently
      confirmed stale, not flat: `/vs/dex-vs-mesh` was indexed Aug 27 while the report and the
      `ALL_URLS` drilldown both still show 13 URLs with a newest crawl of Aug 21. Every page-level
      instrument is green. **If it still reads 8/21 on 2026-08-31, treat it as a GSC reporting
      fault worth reporting to Google — not as a site problem to debug.**

- [x] ~~🟡 **Fix the "Updated May 2026" stamp on `/vs` and `/vs/notion`.**~~ 🟢 **DONE 2026-08-28.**
      Both now read *Updated August 2026*, matching the other three comparison pages. Deferred on
      08-24 and 08-25 for the right reason — the files sat inside the owner's uncommitted rewrite,
      which has since shipped.

- [x] ~~🔴 **Commit the 2026-08-24 and 2026-08-25 `seo/` changes.**~~ 🟢 **DONE BY THE OWNER** as
      `e563c0f`. *(This is what created the fork; see above. No fault — the fix is the ancestry
      check, not a change to this habit.)*

- [ ] 🟢 **Recorded, no action: the App Store listing was renamed.** `trackName` is now
      **"Weft: Personal CRM Journal"** (was "Weft: Stay Close"), version **1.1.0**. Read from the
      iTunes Lookup API on 2026-08-28. Good change — the old name carried no category term.
      **Every earlier log entry's product-name reference is now stale.** `userRatingCount` is
      still **0** at ~3.2 months.

- [x] ~~🔴 **Push five unpushed branches (08-19 … 08-23).**~~ 🟢 **CLEARED BY THE OWNER —
      verified 2026-08-26.** GitHub `main` is now **`4b4dda4`** and *contains* the owner's local
      `main` (`7d4544d`, the 08-23 work); `git merge-base --is-ancestor` returns YES. All five
      branches are pushed and the memory backlog reported for three consecutive runs is gone.
      The owner also landed ten commits of site work on top (agent-readiness package,
      `index.html` → `home.html` with vercel routing, a claims-correction pass) — **verified live
      on 08-26: 15/15 URLs 200 with no redirects, favicon 200, homepage has title, canonical, one
      `<h1>` and JSON-LD, `/home.html` 308s, and a default `Accept: */*` returns HTML rather than
      markdown.** Nothing broken.
      *Standing note: base new branches on GitHub's `main`, and compare it against the mounted
      checkout before assuming either is newest.*

- [ ] 🟡 **Open question, do NOT act on one observation: `?lang=ja` URLs are being indexed as
      separate pages.** `/feature-requests?lang=ja` and, as of Aug 21, `/about?lang=ja` are in
      the indexed set rather than excluded as alternate-canonical — while the `ja` variant serves
      **byte-identical English** (the 08-14 finding). That is duplicate content by any normal
      reading. Two observations is not enough to justify touching canonicals or hreflang on a site
      this small. **Watch whether more `?lang=ja` URLs get indexed; decide then.**

- [ ] 🟡 **Retire or repair the position-reconstruction method.** The PAGES-rows-vs-headline gap
      jumped from +1/+2 to **+31** on 08-26 and the position weight stopped bracketing the reported
      average for the first time in five runs. Hypothesis: GSC dedupes site-level impressions when
      several URLs of the same site share a SERP. **Test: does the gap track the number of
      surfacing pages?** Until answered, do not quote the "strip the deep pages and it is 12.36"
      counterfactual.
- [ ] 🟢 **Send the four Gmail drafts. This is the single highest-value action available.**
      Created 2026-08-25 and sitting in Drafts, **unsent**. One click each. Fifteen runs have now
      ended with "links are the entire story" and zero links; these four emails are the first
      thing that has ever been one action away from changing that.

      | To | Subject |
      |---|---|
      | `info@crm.org` | Correction for your personal CRM roundup — Clay is now Mesh |
      | `hello@yourpond.io` | Weft (iOS) for your personal CRM roundup |
      | `hello@blablanote.com` | Weft (iOS) for your personal CRM roundup |
      | `support@dextr.app` | Weft (iOS) for your "Best Personal CRM Apps in 2026" list |

      Read them first — each states where Weft is worse before anything good, on purpose.
      One email each, **no follow-up chasing**, never offer anything in exchange for a link.

- [ ] 🟡 **Confirm which pricing tiers are current.** The live site advertises **$2.99/month**
      alongside $18.99/year and $39.99 lifetime. LAUNCH-KIT copy and every prior log entry mention
      only the latter two. Not changed — pricing is owner-gated — and the drafted emails omit the
      monthly price rather than state a number that may be stale. Found 2026-08-25.

- [ ] 🟡 **Reply to the two live r/CRMSoftware threads** (paste-ready comment in LAUNCH-KIT §5).
      `r/CRMSoftware` has **zero rules**, and the 2026-07-26 thread contains a user who tried Dex,
      liked it, will not pay $144/year and says they are still looking. Disclose in the first line,
      state the limitations before the pitch, recommend Dex where Dex is better, one comment per
      thread, no follow-up. Added 2026-08-25.

- [ ] 🟡 **Commit the 2026-08-24 *and* 2026-08-25 `seo/` changes** — both days are on disk and
      uncommitted for the same reason (no git command may write to `.git`; see Process).
      `git add seo/ && git commit -m "SEO 2026-08-24..25"`

- [ ] 🔴 **Delete five stranded files by hand — the sandbox cannot.** Established
      2026-08-24: `rm` returns `Operation not permitted` **everywhere under the mount**, including
      `.git/`. Files can be created and modified but never deleted. This is the direct cause of
      the stale-lock incidents that ran 08-12 → 08-19.
      ```
      cd ~/Developer/weft
      rm -f .git/index.lock .git/objects/maintenance.lock .git/.wtest .scratch/w seo/.w
      ```
      The last three were created by the 08-24 run's writability probe. That was my mistake and it
      will not be repeated — see the standing rule in **Process**.

- [ ] 🔴 **Commit and merge the 2026-08-24 `seo/` changes.** `LOG.md`, `metrics.csv` and
      this file were written to disk and **deliberately left uncommitted**: the checkout is on
      `codex/is-agentic-100` with 103 modified paths, and no git command was run once it was clear
      the sandbox strands locks. Stage `seo/` only — the rest of the tree is your in-flight work.
      ```
      cd ~/Developer/weft && git add seo/ && git commit -m "SEO run 2026-08-24"
      ```

- [ ] 🟡 **The marketing rewrite in the working tree is not deployed.** 103 modified paths
      on `codex/is-agentic-100` — a positioning rewrite across all five `/vs` pages, `home.html`,
      `llms.txt`, `llms-full.txt`, `feed.xml`, `about.html`, `press.html` and both i18n files
      ("caps at 25 people" → "designed around a small circle", "on-device" → "local by default",
      "no account" → "no Weft account", explicit CloudKit sync wording). Verified against the live
      site on 2026-08-24: `/vs` still serves the old copy. Nothing is broken — production is
      simply older than the checkout. Ship when you are ready; run
      `python3 marketing/scripts/update_sitemap.py` if any page set changes, then
      `sh marketing/scripts/indexnow.sh` with **only** the changed paths.

- [ ] 🟡 **Fold this one-line fix into that rewrite:** `marketing/vs/index.html` (line ~99)
      and `marketing/vs/notion.html` (line ~95) still stamp **"Updated May 2026"**, while
      `/vs/clay`, `/vs/dex` and `/vs/folk` correctly say **August 2026**. All five were
      substantively corrected on 08-11/08-12, so the May stamp is factually wrong and understates
      freshness — which costs both readers and answer engines on comparison pages. **Not edited by
      the 08-24 run on purpose**, because editing files inside someone else's uncommitted rewrite
      is how that rewrite gets lost.

- [x] ~~🔴 **Push FOUR unpushed branches**~~ 🟢 **CLEARED — verified 2026-08-24.**
      `origin/main` = **`cd1b456`**, `origin/seo/2026-08-23` = `7d4544d` exists on GitHub, and
      **every** `seo/` branch from 08-12 to 08-23 reports **0 commits ahead of `origin/main`**.
      All five days of memory (08-19 → 08-23) are shipped. Flagged 🔴 for five consecutive
      runs; closing it as loudly as it was opened.

- [ ] 🔴 ~~**Push FOUR unpushed branches — superseded, see above.**~~ Original text kept
      for the record:
      🔴 **Push FOUR unpushed branches — the only thing genuinely at risk right now.**
      `seo/2026-08-19` (`9591970`), `seo/2026-08-20` (`8102301`), `seo/2026-08-21` (`6faeb5c`)
      and `seo/2026-08-22` exist **only in the local checkout.** GitHub `main` is still
      **`716d524`** (the 08-18 work).
      **Nothing site-facing is at risk** — all four touch `seo/` only, and production is current
      (`favicon.ico` 200, 15/15 URLs 200). **What is at risk is four days of memory**, including
      two of the three most informative findings this project has produced: natural discovery
      firing (08-20) and the first non-brand query (08-22). One command:
      ```
      cd ~/Developer/weft && git push origin seo/2026-08-22:main
      ```
      **Reported for a third consecutive run.**

- [x] ~~🔴 **Remove the stale git locks.**~~ 🟢 **CLEARED BY THE OWNER — verified gone
      2026-08-19.** Neither `.git/index.lock` (ours, dated Aug 12, reported for **seven**
      consecutive runs) nor `refs/heads/seo/2026-08-17.lock` is present any more. Nothing to
      report and nothing for the owner to do. *Standing note for future runs: a `git fetch` or
      `git status` run from the sandbox against the mounted checkout can strand a new one, and
      the sandbox usually cannot delete it. Check at the end of every run.*

- [x] ~~🔴 **Push three days of finished work.**~~ **SHIPPED 2026-08-16.** `origin/main` on
      GitHub is now **`67e587c`** — the tip of `seo/2026-08-15`, carrying all five SEO commits.
      Verified by the one-second check rather than assumed: **`https://getweft.xyz/favicon.ico`
      returns 200** (it was 404 on 08-14 and 08-15). `check-live-urls.sh`: 15/15 200, no redirects.
      ⚠️ **The owner's *local* `main` is stale at `469be0b`** — their checkout has not been fetched
      since. Base new branches on **GitHub's** `main`, and do not trust `origin/main` as read from
      inside the mounted checkout.

- [x] ~~Verify getweft.xyz in GSC + submit sitemap.~~ **Both resolved 2026-08-12.** It was
      verified all along under the second Google account (`/u/1/`); the sitemap was genuinely
      missing and is now submitted.
- [ ] 🟢 **Sitemap: the FILE IS FINE. Stop debugging it.** Settled 2026-08-16 by external
      evidence: **Bing Webmaster Tools reads the identical file with Status `Success`, 15 URLs
      discovered, 0 errors, 0 warnings** (last crawl 8/7/2026). A second search engine parsing it
      cleanly ends the file-defect hypothesis that four runs spent time on.

      Sandbox checks concur and are now redundant: no BOM, strict XML parse OK, 15 `<loc>`, no
      illegal control bytes, no non-ASCII, `application/xml`, correct encoding negotiation.

      **Two reading errors to not repeat:**
      1. The GSC Sitemaps **list view** shows `Last read` **blank**; the **drill-down page** shows
         **`Last read: 8/14/26`** with *"Sitemap could not be read."* Google fetched it and failed
         to parse. Prior runs read the blank column as "never fetched." **Open the drill-down.**
      2. **URL Inspection → TEST LIVE URL on the sitemap URL itself** (first done 08-16) returns
         **"URL is available to Google."** Google's own infrastructure fetches it fine right now.

      **Delete-and-re-add executed 2026-08-16** — the 08-15 trigger fired. ("Remove sitemap" lives
      on the **drill-down** `⋮` menu; the list-row kebab has no delete.) Re-added immediately:
      *"Sitemap submitted successfully"*, Submitted = Aug 16. Status still read `Couldn't fetch`
      seconds later, which is too early to mean anything.
      🟢 **VERDICT IN, one day early — 2026-08-17. CLOSED.** The drill-down `Last read` moved
      **8/14/26 → 8/16/26** and the error is unchanged: *"Sitemap could not be read."* Google
      fetched the freshly re-added record on the day it was added and failed to parse it again.
      The delete-and-re-add lever is **spent and answered — do not pull it a third time.**

      One last new check before closing, deliberately not a repeat of the BOM/parse/content-type
      checks: the hypothesis that Google's stricter parser rejects an `xhtml:link` namespace Bing
      tolerates. **It does not apply** — the root declares both
      `xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"` and
      `xmlns:xhtml="http://www.w3.org/1999/xhtml"`, and the only tags present are `urlset`, `url`,
      `loc`, `lastmod`, `changefreq`, `priority`, `xhtml:link` — all legal.

      **And it stopped mattering the same day.** Ten pages are indexed via a sitemap Google has
      never successfully read. This was treated as a blocker for five runs and was never on the
      critical path. **Stop investigating the sitemap.**

- [x] ~~Root cause of the low page count~~ — **found 2026-08-12: 3 orphan pages and a homepage
      that linked only 5 content pages, which is exactly the 5 URLs GSC knows.** Fixed; `/vs`
      now has 7 inbound links, `/press` 14, `/52-weeks` 7.
- [x] ~~**Get the indexed count off 1.**~~ 🟢 **DONE 2026-08-17 — it is 10.** All nine pages
      requested on 08-16 report "URL is on Google / Page is indexed" in URL Inspection. The
      control page `/support`, deliberately not requested, still reports "URL is not on Google" —
      which is what makes this causal rather than coincidental. **Request Indexing did it; the
      sitemap, IndexNow and the deploy did not.**
      ⚠️ The **Page indexing report still displayed "Indexed 1"** on 08-17 — it lags inspection by
      2–3 days. Expect it to catch up ~08-18/19. Do not re-request pages inspection already shows
      as indexed.
- [x] ~~"Page with redirect" (1)~~ — **found and fixed 2026-08-12.** Sitemap + canonical +
      hreflang + og:url all named `/vs/`, which 308s to `/vs` under `trailingSlash: false`.
      Also fixed a phantom `/blog/` breadcrumb pointing at a 404. Re-check GSC in a few days to
      confirm the exclusion clears.
- [x] ~~**Post-deploy check that every sitemap URL returns 200.**~~ Run 2026-08-13:
      **15/15 return 200**, zero redirects; the `/vs/` 308 is confirmed gone from production.
      Keep running this every deploy — it is ten seconds and it caught two real bugs on 08-12.
      *Gotcha:* write the URL list to a fresh `mktemp -d`, not a fixed `/tmp` path. A previous
      run's file survived a failed write and produced a convincing false positive this run.
- [x] ~~"Alternate page with proper canonical" (2)~~ — identified 2026-08-12: an AppAgg referral
      URL (benign) and `?q={search_term_string}` from a bogus `SearchAction` in the homepage
      schema. The site has no search; the block is removed. Should clear on re-crawl.
- [x] ~~"Page with redirect" (1)~~ — it is `http://getweft.xyz/` → HTTPS. **Normal. Do not
      "fix" it and do not run Validate Fix expecting it to clear.**
- [x] ~~**Request indexing on `/` and `/vs` — AFTER the current fixes deploy.**~~ **Done
      2026-08-16, and went far wider than planned.** The deploy landed, so this unblocked. **Nine
      pages** were pushed into Google's priority crawl queue: `/vs/clay`, `/vs`, `/vs/dex`,
      `/vs/notion`, `/vs/folk`, `/blog/why-another-personal-crm`, `/52-weeks`, `/about`, `/press`.
      All nine returned *"Indexing requested — URL was added to a priority crawl queue."*

      **Every one of them first reported "URL is unknown to Google"**, with `Last crawl: N/A`,
      `Sitemaps: No referring sitemaps detected` and `Referring page: None detected`. That is
      page-by-page proof the discovery failure is **total**. `/` was skipped (already the one
      indexed page); `/support`, `/feedback`, `/feature-requests`, `/privacy`, `/terms` skipped as
      low value.

      *Gotchas for next time:* the inspection box is a controlled React input — `form_input` does
      not take and a post-modal click does not focus it; **`triple_click` then `type` with a
      trailing newline** works. The "Indexing requested" dialog is **modal** and `Escape` does not
      close it — click **Dismiss** first, or the next click hits `REQUEST AGAIN` and burns quota.
- [x] ~~Find the 3 Reddit threads linking to getweft.xyz.~~ **Found 2026-08-13, and they are
      ours.** Two self-posts by `u/Cold-Tear-968`: r/apps (**1 upvote, 0 comments**) and
      r/sideprojects. There is **no** unprompted third-party thread. LAUNCH-KIT §5 is a cold
      start. The 1-upvote result on r/apps is also a verdict on that copy — rewrite before
      reusing it.
- [ ] **Investigate the remaining exclusion reason** once more URLs are discovered: 2 "Alternate page
      with proper canonical" (probably the en/ja hreflang pairs — likely benign), 1 "Page with
      redirect", 1 "Crawled - currently not indexed" (the meaningful one: a quality/authority
      signal, not a technical fault).
- [x] ~~**Sign in to Bing Webmaster Tools and add the site.**~~ 🔴 **IT WAS ALREADY DONE —
      this item was wrong for five runs.** Opened Bing 2026-08-16: `getweft.xyz` is a live
      property and has been since at least **2026-08-05**, with the sitemap submitted and crawled.
      The 08-11 run loaded Bing once, hit a signed-out landing page, wrote "not signed in," and
      four later runs copied that forward. **Same error class as the GSC `/u/0/` vs `/u/1/`
      mistake: a signed-out page is evidence about the browser session, not about whether the
      property exists.** Re-check adverse findings before inheriting them.

      **Current Bing state (2026-08-17) — worse than 08-16 recorded.** URL Inspection on `/`
      reads **"Discovered but not crawled — URL cannot appear on Bing."** Bing has not merely
      failed to index the homepage, it has **never fetched it.** (`Discovered on 01 Jan 2006` is
      a null placeholder, not a real date.) Site Explorer still "No data available"; Search
      Performance 0/0. Sitemap still `Success` / 15 URLs / 0 errors.

      Delivery is definitively not the problem: the **IndexNow panel shows all 15 URLs received
      2026-08-16 at 07:29, source "Self."** IndexNow worked and produced zero crawls.

      🟢 **ACTED 2026-08-17:** submitted the 10 priority URLs via **Bing URL Submission**
      (URL Inspection → Request indexing), which is a *different* mechanism from IndexNow and is
      what Bing's own remediation text points at. Verified afterwards in the submission log:
      **10 rows, no duplicates, quota 90/100 remaining**, resets in 22h.
      🟢 **ANSWERED 2026-08-18: it produced NO crawl, and the Bing technical thread is CLOSED.**
      `/` is still *"Discovered but not crawled"* (null `01 Jan 2006` placeholder); `/vs/notion`
      was discovered **11 Aug** and has still never been fetched — seven days. The asymmetry the
      08-17 run predicted would "itself be the finding" is confirmed: **Request Indexing worked
      overnight on Google and has done nothing on Bing in 24h.**

      ~~Also worth watching, unexplained: `/vs/notion`, `/vs/folk` and
      `/blog/why-another-personal-crm` report **"known to Bing but has some issues which are
      preventing indexation"**.~~ 🟢 **DISPROVED 2026-08-18 — it is boilerplate, not a defect.**
      Bing's own **Live URL** test on `/vs/notion` (and on `/`) returns **"URL can be indexed by
      Bing"** and **"No SEO/GEO issues found."** The index tab's warning string contradicts Bing's
      own live fetch of the same URL. **Fifth inherited blocking-negative to evaporate on
      re-test.** Stop watching it.

      🟢 **BING IS CLOSED AS A TECHNICAL THREAD (2026-08-18).** Sitemap parses (Success/15/0),
      IndexNow delivered 15/15, 10 URLs submitted and logged, live fetch clean, zero SEO issues —
      and **0 pages crawled in 13 days.** Nothing testable is red and no agent-executable lever
      remains. Bing's crawl scheduling for an unknown domain is a **trust judgment**, i.e. the
      same authority problem as Google's ranking. **Do not re-submit, do not re-investigate.**
      Re-read state occasionally; treat any change as news, not as something to chase.

- [x] ~~**The 20% redirect share in Crawl Stats.**~~ **Found and fixed 2026-08-14.** 44 links
      across 6 pages pointed at `index.html`, which 308s to `/` under `cleanUrls` +
      `trailingSlash: false`. A fifth of Google's crawl budget was spent on a redirect we aimed
      it at. All 298 internal hrefs are now root-absolute. **Measurable prediction: after this
      deploys, the 301 share should fall well below 20% and Discovery should rise off 2%.**
      Check Crawl Stats a few days post-deploy — if it does not move, the diagnosis was wrong.
      **Still unverifiable on 2026-08-15: the fix has not deployed, so 301 remains 21% and
      Discovery 2%.** The prediction stands untested until the push happens.

- [x] ~~🟡 **Crawl rate is falling.**~~ **Recovered 2026-08-17.** 495 (08-14) → 454 (08-15) →
      **486 (08-17)**, +7%, reversing the decline. **Discovery 2% → 3%.** Hosts "No problems",
      251 ms. The prediction that it would recover post-deploy held.
- [ ] ⏳ **Internal-link fix: 08-25 recheck done, STILL NOT RESOLVABLE — next read 2026-09-15.**
      Read 2026-08-25: 200/404/301 = **56 / 21 / 19** (was 55/20/20 on 08-17). The 301 share moved
      one point. Crawl Stats is a trailing **90-day** window and the deploy is 9 days old, so the
      predicted share today is 20% x (81/90) = **~18% if the fix works** and **20% if it does
      nothing** — observed 19% sits between and resolves neither. **Stop re-checking weekly.** At
      30 days post-deploy (**2026-09-15**) the predictions separate cleanly: **~13% if working,
      ~20% if not.** The window does not fully clear until ~2026-11-14.
      Same read: crawl requests **486 -> 551 (+13%)**, Discovery holding at **3%**, avg response
      **242 ms** (best recorded), hosts "No problems". `www.getweft.xyz` appears as a separate host
      with 4 requests — that is the source of the "DNS error <1%" line.

- [ ] 🟡 **`www.getweft.xyz` has no DNS record.** Found 2026-08-16: `dig +short www.getweft.xyz`
      returns nothing and `curl` reports "Could not resolve host". Not a sandbox artifact — plain
      DNS resolution works fine there. This plausibly explains the **"DNS error <1%"** line in the
      08-14 Crawl Stats read, since a `sc-domain` property makes Google try `www` too. **Impact is
      small and it is NOT a cause of the indexing problem.** A `www` CNAME to the apex would
      silence it. DNS is the owner's to change.

- [x] ~~Root `/favicon.ico` 404~~ — **fixed 2026-08-14** with a Vercel rewrite to
      `/assets/favicon.ico`. The HTML always pointed at the asset path, but browsers and crawlers
      request the root path by convention.

- [x] 🚫 ~~**`/app-ads.txt` 404**~~ — **declined 2026-08-14, CONFIRMED CLOSED 2026-08-15. Do not
      reopen.** The 08-15 run read "By Googlebot type" for the first time and found **AdsBot is
      34% of all crawl requests** — a much larger share than the earlier note implied, which is
      why it deserved one proper check rather than a reflex. Checked: crawl budget only binds on
      large sites, and at ~5 requests/day this site is orders of magnitude below any budget, so
      the 404s cost nothing. Google states a missing `app-ads.txt` does not affect Search, and
      Weft sells no ads, so the file would assert nothing. **Settled. Future runs: stop
      re-discovering this.**

- [ ] ❓ **Owner decision: the `ja` hreflang points at pages that serve English.** Seven pages
      declare `hreflang="ja"` → `?lang=ja`, but that URL returns **byte-identical English HTML**
      (67,046 bytes, zero CJK, `<html lang="en">`, canonical back to the English URL). The i18n
      layer is client-side, so a crawler never sees Japanese. Two options, and this is a product
      call, not an SEO one:
      **(a)** drop the `ja` annotations until Japanese is server-rendered — honest today, loses
      nothing real, stops Google crawling 7 duplicate URLs;
      **(b)** server-render the Japanese pages — the i18n data already exists in `i18n/ja.json`.
      Deliberately not changed by the agent. Low urgency: Google is handling the duplicates
      correctly and no real page is blocked.

- [x] ~~`vs/notion.html` missing `x-default`~~ — **fixed 2026-08-14.** It declared `hreflang="en"`
      alone among the five `/vs` pages.

- [x] ~~🔴 **Natural discovery is still not running — Request Indexing is currently the ONLY
      path.**~~ 🟢 **DISPROVED 2026-08-20. It is running.** `/feature-requests` and
      `/feature-requests?lang=ja` are **indexed and were never requested** (both explicitly
      skipped on 08-16 as low value). URL Inspection on `/feature-requests` reports
      **`Referring page: https://getweft.xyz/`** plus the `?lang=ja` and `http://` variants —
      the **first referring page ever reported for any URL on this site.** Crawled Aug 17,
      02:32, Googlebot smartphone, fetch Successful. **The 08-16 root-absolute internal-link
      deploy worked**; it needed ~24h, and the 08-18/08-19 checks were inspecting `/support`,
      a page Google had not yet reached. **Seventh inherited blocking-negative to dissolve on
      re-test.**

      ⚠️ **Two corrections that follow from it.** (1) `GSC → Links internal = 1` is **not**
      evidence that no internal link has registered — it contradicts inspection and it is the
      laggier report. (2) Discovery is **partial**: `/support` is still unknown four days on,
      and the orphan hypothesis is **false** — `/support` and `/feature-requests` are linked
      from the **identical seven files** including the homepage (7 vs 11 inbound). The
      difference is Google's **crawl allocation**, not the link graph.

      🔴 **NARROWED 2026-08-21 — discovery fired once and has stalled.** `/support` **and**
      `/feedback` are **both** still `URL is unknown to Google`, `Referring page: None detected`,
      `Last crawl: N/A` — **five days** after the deploy, and **no further page has been discovered
      in the four days since `/feature-requests`.** The 08-20 finding stands, but the accurate
      standing statement is narrower: **natural discovery works and is not sustained. One page,
      once.** Keep `/support` and `/feedback` as the control set and do not spend Request Indexing
      on them. **The signal to watch is a *third* page being discovered unrequested.**
- [x] ~~⏳ **THE measurement: do the nine indexed pages earn impressions?**~~ 🟢 **ANSWERED
      2026-08-19 — YES, marginally.** Performance → PAGES went **3 rows → 5**. `/52-weeks` and
      `/vs/clay` each logged **1 impression** — the **first non-homepage impressions this site has
      ever recorded**. The DAYS tab confirms the window now ends **Aug 16**, giving exactly one
      eligible day; that day carried **3 impressions**, two of them from the new pages.

      **What it settles:** the "indexed but worthless without links" branch is **ruled out**.
      These pages are served to real queries.

      **What it does not settle:** it is 2 impressions, on 1 day, from 2 of 9 pages. **Seven of
      the nine earned nothing.** This is not evidence of merit and not a mandate to write.
      ⏳ **Re-read ~2026-08-22**, when the window covers 5–7 post-indexing days. If several pages
      are surfacing by then, content can resume at 1/day; if it is still these two, the pages are
      technically fine and the constraint is authority, as ever.

- [ ] 🧪 **Keep the unrequested CONTROL SET — and it now measures something better.**
      Updated 2026-08-20. The original question ("does natural discovery ever start?") is
      **answered yes**. The live question is now **how far down the site discovery reaches**, and
      the instrument is the four pages that have never been requested and are still not indexed:
      **`/support`, `/feedback`, `/privacy`, `/terms`.** `/support` is the longest-running one —
      **still `URL is unknown to Google`, `Referring page: None detected`, on day 6 (08-22).**
      **Do not spend Request Indexing on any of them** — they are worth more as measurement than
      as indexed support pages. Five days after `/feature-requests` was crawled unrequested,
      discovery has reached **not one further page**.

- [x] ~~⏳ **THE measurement, second read due ~2026-08-22: are the pages still surfacing?**~~
      🟢 **ANSWERED 2026-08-22: YES, and better than expected — FIVE of nine, and one matched a
      non-brand query.** `/vs/notion` joined at position 1.0. **Aug 19 logged 8 impressions**
      (previous best 3) at average position 45.3, with per-page deltas summing to exactly +8 and
      the **homepage flat** — the second day ever where 100% of impressions came from newly
      indexed pages. **It is one day**; Aug 18 was 1, so treat it as a spike until 2-3 more days
      confirm. **Decision taken: content stays at zero, for a changed reason — see Process.**
      *(original framing below)*
      🟢 **08-19: two of nine surfaced. 🟢 08-20: four of nine, rotating** — `/52-weeks` +
      `/vs/clay` (Aug 16), `/vs/folk` + `/vs` (Aug 17); both days 3 impressions against a 0–2
      baseline, and both days decompose exactly (1 homepage + 2 new pages). "Indexed but
      worthless" is ruled out. **On 08-22 the window should hold 5–7 post-indexing days** — that
      is the read that decides whether content resumes at 1/day.

- [x] ~~🟡 **Average position is sliding: 11.6 → 12.4 → 13.2 → 13.8 → 16.3.**~~ 🟢 **CLOSED
      2026-08-22, second independent confirmation.** The counterfactual was re-run on the new
      numbers: **strip `/vs/folk` and `/vs` and the site averages 12.36 — the identical figure
      computed on 08-21.** The baseline has not moved at all across two days; the entire
      13.8 → 16.3 step is those two pages growing their impression share from 2.9% to 8.1%
      (they now carry 29.6% of position weight). The homepage read 12.7 → **12.8**, so the
      08-21 "honest residual" is **noise and the 08-25 re-read is discharged.**
      **Do not reopen this on headline position alone — always read the per-page breakdown.**
      *(original framing below)*
      Two consecutive declines, the largest cumulative move recorded. The standing explanation is
      mechanical — the mean is computed over ~104 impressions and four pages have now entered it
      at deep positions where before there were two. **That was offered on 08-19 as a hypothesis
      conditional on the slide stopping, and it has not stopped.** If position is still falling on
      **08-22** with the same page set, stop attributing it to mix and investigate properly.
      Clicks have been flat at 5 since 08-12, so the CTR decline (5.2 → 4.8%) is arithmetic, not
      behaviour.

- [ ] 🟢 **WATCH: does a category query recur? This is now the content flip condition.**
      Found 2026-08-22. **`dex crm alternative` — 1 impression, position 61.0 — is the first
      query in the site's history that is not the brand name or a typo of it.** Eleven runs
      logged the same four brand rows. It is tiny, and its value is categorical, not
      quantitative: it is the first evidence the `/vs` pages match the class of query they were
      written for. **A second instance, on a different day, flips the content hold.** Read
      Performance → QUERIES every run and note any non-brand row.

- [ ] 🟡 **OBSERVATION, deliberately NOT acted on: `dex crm alternative` matched `/vs` (the hub),
      not `/vs/dex`.** Found 2026-08-22 by applying the query filter and reading the PAGES
      breakdown — `https://getweft.xyz/vs`, 1 impression, position 61.0, and `/vs/dex` does not
      appear at all. If real, that is a targeting mismatch: the page actually about Dex should
      outrank the hub for a Dex query. **It is one impression. n=1 is not a mandate to re-target
      a page**, and this project's whole methodology is built on not doing that.
      **Reopen only if a category query recurs and again prefers the hub over the specific page.**

## Now the main lever — brand SERP and links

- [x] ~~🟡 **Investigate the position slide (trigger date 08-22).**~~ 🟢 **RESOLVED 2026-08-21, a
      day early, and it is not a ranking problem.** Per-page position, measured for the first time:
      homepage **12.7**, `/vs/folk` **58.5**, `/vs` **64.0**, all else 5.0–7.0. Two pages carry
      **12.7% of the position weight on 2.9% of the impressions**; strip them and the site average
      is **12.36** — the 12.4 of 08-19. The whole 11.6 → 13.8 slide is deep pages entering the
      mean. **Do not reopen.** One residual worth a glance on ~08-25: the **homepage alone** moved
      11.6 → 12.7, a real +1.1 that mix does not explain — small for a brand term on a five-plus
      same-name SERP, and not actionable unless it keeps moving.

- [ ] 🟢 **Two more inclusion targets, found 2026-08-21.** Both are live "best personal CRM for
      iPhone" roundups Weft plausibly belongs in, and a mention is a link:
      **`intriq.app/blog/best-personal-crm-apps-for-iphone/`** and
      **`dextr.app/articles/best-personal-crm-apps-in-2026/`**. Joins the Dex 60+ list, yourpond
      and blablanote. Owner-gated: each needs a mail sent as the owner.

- [ ] **Retarget off the bare brand term.** ⚠️ **Corrected 2026-08-22: `weft app` reads position
      **7.5** at the query level** (15 impressions), not 12 — the old "12" was the site-wide
      average misread as a brand-query number. The retargeting argument survives anyway, because
      the 2026-08-13 SERP
      read shows **five-plus live products named Weft** — `getweft.app` (wardrobe app),
      `letsweft.com` (Scrumban), Weft.ai, Weft: Mind Maps, WEFT FM, Cityweft. Top-3 there is not
      the cheap win it was recorded as. **Track `weft personal CRM` / `weft journal app` instead**
      and watch those in the GSC query table.
- [ ] **`getweft.app` is a different live product one TLD from our domain.** Standing brand-
      confusion risk. Nothing to do technically, but worth the owner knowing; it also argues for
      always writing the full name "Weft: Personal CRM Journal" in directory listings and press.
- [ ] 🟡 **Ask the owner about the Instagram channel.** `weft.stay.close` plus a stream of creator
      posts (`itsalexalexander` 180+ likes, `heartfelt_writing_journey` 400+, `friendshipforadults`,
      `after5co`, `journalbyalina`, `thetinywisdom`…) all ending "Free on the App Store —
      getweft.xyz". **This log had no record of it.** Instagram links are `nofollow` so they will
      not move GSC, but it means distribution is running. Is it paid UGC, a creator programme, or
      organic? If it is driving installs and still yielding **0 ratings**, the bottleneck is the
      in-app review ask, not reach.

- [ ] 🟢 **Directory/roundup inclusion targets found 2026-08-17.** A web search for the app
      surfaced live "best personal CRM" roundups that accept or periodically refresh entries:
      **Dex's "Personal CRMs in 2026: The Complete List (60+ Apps Compared)"** (a competitor, but
      the format is a genuine catch-all list), plus `yourpond.io/blog/best-personal-crm-apps-2026`
      and `blablanote.com/blog/best-personal-crm-apps/`. These are **inclusion** targets, not
      pages to outrank — a mention is a link. Each needs an email sent as the owner, so it is
      owner-gated like the rest of LAUNCH-KIT. Add the copy there before the next run.

## Next up (agent-executable once the above unblocks)

- [ ] AlternativeTo listing — copy is written and ready in LAUNCH-KIT §1.
- [ ] crm.org correction email — copy ready in LAUNCH-KIT §3. Their roundup still says Clay.
      Now doubly worth sending, since we have verified the current Mesh facts ourselves.
- [ ] SaaSHub + Indie Hackers product listings.
- [ ] Indie iOS press, one at a time, with promo codes.

## Deliberately held back

- [ ] **Show HN and Product Hunt.** Both are one-shot. Do not fire until GSC is verified and the
      site is indexed, or most of the compounding benefit is wasted.

## Maintenance

- [ ] **Folk facts verified 2026-08-24, out of turn** (was not due until ~09-11) because
      `/vs/folk` is now the #2 page by impressions and catches two of the four category queries.
      `folk.app/pricing`: Standard **$24/member/mo billed yearly, shown as $288 billed yearly**, or
      $30/mo monthly. **The live `/vs/folk` claim "$288/year per member (Standard)" is correct —
      no change needed.** Facts confirmed but *not* currently used anywhere, available if the page
      is ever expanded: Premium $48/mo yearly ($576 billed yearly), Enterprise from $80/mo yearly
      ($960 billed yearly), trial is **14 days with no credit card required**.

- [ ] **Ambiguity, logged not asserted:** `folk.app/pricing` shows **no Free plan card**, yet the
      page title ("Free, Standard & Premium Plans") and a FAQ answer ("downgrade to the free plan")
      both reference one. Do not state either way on `/vs/folk` without a better source. The
      comparison table currently has no Folk free-tier row at all, which is the safe position.

- [ ] **Next competitor checks due ~2026-09-11:** Mesh (me.sh) and Dex (getdex.com), both last
      verified 08-12. Notion cleared 08-23. Folk cleared 08-24.


- [x] ~~Re-verify `/vs/notion` claims against notion.so/pricing.~~ **Done 2026-08-12** —
      Free $0, Plus $10/member/mo, Business $20. Page claims are correct; no edit needed.
- [x] ~~Re-verify App Store rating count directly.~~ **Done 2026-08-12** — iTunes Lookup API
      returns `userRatingCount: 0`. Confirmed, not carried forward.
- [ ] **Still 0 ratings at ~2.7 months.** Worth its own decision: an in-app review prompt after a
      few weeks of use is the standard fix, but it touches the iOS source and needs the owner's
      say-so. Ratings are also an App Store *search* ranking input, which is a separate discovery
      channel from the website and not blocked on any of the SEO work.
- [x] ~~Confirm the IndexNow key file matches what `indexnow.sh` sends.~~ **Verified
      2026-08-15.** `https://getweft.xyz/0325d2ef1f3c51e28992f5b343647609.txt` returns 200 and
      its body is exactly the key the script sends. Mechanism is sound.
- [x] ~~Re-verify `/vs/notion` claims (flagged un-re-verified by 08-22).~~ **Done 2026-08-23** —
      `notion.com/pricing` states **Free $0 per member/month** and **Plus $10 per member/month**,
      identically in the plan card and the full comparison table. The page's `$0 (Free plan) /
      $10 mo Plus` is **accurate; no edit made.**
- [ ] **Residual, do not resolve by guessing: Notion's annual-vs-monthly toggle.** The pricing
      page carries "Save up to 20% with yearly", and the served HTML does not disambiguate
      whether the displayed $10 is the annual-billed or monthly-billed rate (Notion's monthly
      rate is commonly quoted higher). Our page matches Notion's own headline figure, which is
      the defensible position. **Same ambiguity class as the Dex price 08-22 handled the same
      way.** Resolve only with a source that states the billing period outright.
- [x] ~~Re-confirm App Store rating count.~~ **Done 2026-08-23** — iTunes Lookup returns
      `userRatingCount: 0`, `averageUserRating: 0`, v1.0.2, `minimumOsVersion: 26.0`. **Zero
      ratings at ~3.5 months.**
- [ ] Competitor re-verification is due every ~30 days. Next: **2026-09-10**.
      Watch specifically: Mesh pricing (post-Automattic, likely to move), Dex annual pricing
      ambiguity, Folk tier renames. All four re-verified 2026-08-12; next due **2026-09-11**.
- [x] ~~Re-check the App Store `trackName` each run.~~ Checked 2026-08-13: unchanged at
      `Weft: Personal CRM Journal`. **But the URL slug moved** — `weft-stay-close` now **301s** to
      `weft-personal-crm-journal`. All 17 site links updated this run. Keep checking both fields.
- [ ] **Still 0 App Store ratings.** `userRatingCount: 0`, re-confirmed 2026-08-13. See the
      Instagram item — if that channel is driving installs, this is an in-app-prompt problem and
      it touches the iOS source, so it needs the owner's say-so.

## Tooling

- [x] ~~`indexnow.sh` takes no arguments.~~ **Rewritten 2026-08-15.** It had been ignoring its
      documented arguments and POSTing a **hardcoded list of 10 URLs on every run** — the exact
      key-throttling behaviour the runbook warns against, inside the tool meant to prevent it.
      The list had also drifted, missing 5 of the site's 15 URLs (`/vs`, `/vs/notion`,
      `/52-weeks`, `/press`, `/support`). Now argument-driven, rejects non-`/` paths, and
      **pre-checks that every path returns 200 before submitting** — a 404 or redirect in an
      IndexNow payload is worse than no ping. `--all` reads the live sitemap instead of a literal.
- [x] ~~Automate the post-deploy 200 check.~~ **`marketing/scripts/check-live-urls.sh`, added
      2026-08-15.** Fresh `mktemp -d` (the false-positive gotcha) and deliberately no `curl -L`,
      so a redirect reports as a redirect. Ran clean: 15/15 200. **Run this after every deploy.**
- [ ] `marketing/scripts/build_page.py` — referenced by the run procedure, does not exist.
      Needed so new pages stop being hand-copied shells. *Low priority: the right number of new
      pages is currently zero, so nothing is blocked on this.*
- [ ] `marketing/scripts/update_sitemap.py` — same. Must preserve `xhtml:link hreflang`
      alternates for every URL.

## Process — read this before running again

- **Never probe writability by creating files under the mount, and never run git commands that
  write to `.git`.** Added 2026-08-24 after a probe stranded three files that the sandbox then
  could not delete. The mount is create-and-modify only. Write the memory files, report, and let
  the owner commit. Checking `find .git -name '*.lock'` is read-only and still fine.

- **Read the `Last update` caption on the Page indexing report before comparing its numbers**
  (08-19 rule, still earning its keep — the report was frozen at 8/17 for four days and unfroze to
  8/21 on 08-24).

- **Inspect URLs one per round trip and verify the header**, per 08-17. The URL Inspection box is
  the sidebar item plus the top search field; the `.../inspect?...&id=<url>` deep link 404s.

- **GSC deep links that work:** append `&metrics=CLICKS,IMPRESSIONS,POSITION` for per-row position,
  `&breakdown=page` / `&breakdown=date` for the PAGES and DAYS tabs, and `&query=!<exact phrase>`
  to filter one query to its matching pages. Clicking those tabs is unreliable; the URLs are not.


- [x] ~~**Never write scratch files to bare `/tmp`.**~~ **Learned the hard way 2026-08-23.**
      `/tmp/entry.md` still existed from the **08-22** run, owned by a different uid, so
      `cat > /tmp/entry.md` failed with `Permission denied` — and the Python step that followed
      read the path anyway and spliced **yesterday's LOG entry into the log a second time.**
      Caught by `grep -c '^## 2026-08-22'` returning 2, reverted with `git checkout --`, redone
      under `.scratch/` inside the clone. **The sandbox reuses `/tmp` across runs with a
      different uid.** Write scratch inside your own clone, and check the write succeeded before
      consuming the file — a failed redirect does not stop the next command.

**2026-08-17 changed it again, and this time in the numbers.** Indexed pages went **1 → 10**.
The "pause the daily run" recommendation from 08-15 stays **withdrawn** — the next three runs have
something real to watch (does the aggregate report catch up; do the new pages earn impressions;
does Bing crawl). After that, if links are still zero, the honest recommendation is that the
bottleneck is entirely owner-gated and a daily agent run adds little.

**Two premises inherited across multiple runs turned out to be false**, both disproved by simply
looking again:

| Believed | Actually |
|---|---|
| Bing was never set up (5 runs) | Live property since ~Aug 5, sitemap crawled |
| The sitemap file is broken (4 runs) | Bing parses it perfectly — 15 URLs, 0 errors |
| The sitemap is what blocks discovery (5 runs) | **Irrelevant — 10 pages indexed without it (08-17)** |
| Bing indexes faster than Google | **Bing has crawled 0 pages in 12 days (08-17)** |

Both came from a single adverse observation that was never re-tested. **The standing lesson —
now with three instances, counting the GSC `/u/0/` mistake — is: re-verify a blocking negative
before building a run's plan on it.**

**2026-08-19 adds a sixth**, and it is the second in three runs caused by an unread date caption:

| Believed | Actually |
|---|---|
| The Page indexing report merely *lags* inspection 2–3 days (6 runs) | **Its data is dated 8/14/26 — it says so in `Last update`. `Indexed 1` accurately describes August 14 and never contradicted anything.** |

**What actually matters now, in order:**

1. ~~Watch the indexed count.~~ **Answered 08-17: 1 → 10.** ~~Do those pages earn impressions?~~
   **Answered 08-19: yes.** ~~Are they still surfacing on 08-22?~~ 🟢 **Answered 08-22: yes —
   five of nine, and Aug 19 logged 8 impressions, nearly triple the previous best day.** Every
   question this run sequence was created to answer is now closed. **The new watch is narrower and
   is the one that matters: do NON-BRAND queries recur?** 08-22 produced the first
   (`dex crm alternative`, position 61). One instance is not a pattern. Read QUERIES every run.
2. **🔴 Links. This is now the ENTIRE remaining story, and 08-22 sharpened the number.**
   33 external links from 3 domains, **zero third-party** (28 Apple, 3 our own Reddit self-posts,
   2 appagg) — **unchanged for ELEVEN runs.** An eleventh web search returned **nothing**; no page
   anywhere mentions this site. As of 08-22 there are **12 indexed pages, five of them earning
   impressions, natural discovery working, and a first non-brand query** — and the two pages
   carrying any volume rank at **54.5 and 62.2 with zero clicks in four days.** The site side is
   functioning; **the ~50 positions between those pages and page one is what "no authority" costs,
   measured.** Everything in `LAUNCH-KIT.md` is owner-gated and untouched for **eleven** runs.
3. ~~`rm -f ~/Developer/weft/.git/index.lock`~~ — **cleared by the owner; both stale locks
   are gone as of 08-19.**

**2026-08-21 adds a seventh and an eighth**, and one of them was our own hypothesis:

| Believed | Actually |
|---|---|
| The position slide might be a real ranking problem (2 runs, trigger set for 08-22) | **Pure mix. Homepage 12.7; `/vs/folk` 58.5 and `/vs` 64.0 drag the mean. Strip them and it is 12.4 — the 08-19 figure.** |
| Natural discovery is now running generally (08-20) | **It fired once. `/support` *and* `/feedback` are still unknown to Google five days on; no third page in four days.** |

**🔴 Do not publish new content. As of 08-21 the reason is measured, not argued.** The pages that
did get indexed rank at **58.5 and 64.0** — page six or seven. A tenth page would be discovered
and indexed within a day now, and would land at ~60 beside them. **Publishing cannot fix a
ranking problem caused by having no external signals.** The 08-22 reassessment should resolve to
**hold**, and the condition for resuming should be restated: *a real referring domain, or several
pages holding positions inside the top ~30* — not a page count and not a calendar date.

**The bottleneck is unchanged and it is not content.** Twelve indexed pages, four surfacing,
**zero third-party links for a tenth run**, homepage at 12.7 on its own name. Nothing an agent can
do on-site moves that. The honest recommendation from 08-15 is worth revisiting: with every
on-site lever spent and every remaining item owner-gated, a **daily** agent run now mostly
produces measurement. A twice-weekly cadence would lose little until a link lands.

## Open instrument watch

- **Content flip condition, REVISED 2026-08-24.** The 08-22 condition ("category queries recurring
  across several days, or any page reaching page 2-3") had **clause one satisfied** — four category
  queries, one recurring and improving 74.0 → 61.0 — **and it changed nothing**, because positions
  54-62 produce zero clicks. Recurrence is therefore proven insufficient as a trigger. New
  condition, narrower: **publish when any existing page reaches position ~11-30 on a non-brand
  query, or when the first third-party link lands.**

- **Hub vs specific-page matching: CLOSED with a reason 2026-08-24.** Four datapoints show a
  coherent rule — cross-product queries (`clay vs dex`, `dex crm alternative`) match `/vs`;
  single-product queries (`folk crm pricing`, `folk tool`) match that product's page. No
  cannibalisation. **Reopen only if a single-product query starts matching the hub.**

- **Is the Aug 21 level real?** Aug 21 logged 8 impressions at position 31.1, tying Aug 19's record
  at a much better position. Post-index days now run 3, 3, 1, 8, 3, 8 — mean 4.3/day against a
  pre-index ~1/day. Two days at ~8 would make it a level; one is still a spike.

- **~~Which URL is the 13th indexed page?~~ ANSWERED AND CLOSED 2026-08-25: `/about?lang=ja`,
  last crawled Aug 21, never requested.** Read directly from the indexed-URL list. The premise of
  the 08-24 note was also wrong: **GSC does expose an indexed-URL list for a domain property** —
  Page indexing -> "View data about indexed pages" -> `/index/drilldown?...&pages=ALL_URLS` returns
  an Examples table of every indexed URL with last-crawled dates, paginated. Use it every run; it
  is now the best instrument on this property. The single "Crawled - currently not indexed" page is
  `/?lang=ja` (last crawled May 26) — a variant, not a control page, nothing to fix.

- **Rows-sum gap is growing:** PAGES rows summed 124 against a stated total of 119 on 08-24. The
  gap has gone +1 → +2 → +5 over three runs. Still not worth chasing; worth watching.


- [x] ~~**Page indexing `Last update` frozen at `8/17/26`, anomaly trigger 2026-08-25.**~~
      **DISCHARGED 2026-08-25 — it moved.** `Last update` went 8/17 -> 8/21 on 08-24, so the freeze
      was never an anomaly. It has frozen again at **8/21** for two days (08-24, 08-25), which is
      fresh and unremarkable. **New trigger: if still 8/21 on 2026-08-27, then treat it as stuck.**
      The 08-19 rule still applies meanwhile — read the `Last update` date before comparing the
      numbers, and call a frozen report **stale**, never **flat**.

- **Natural discovery is a RATE, not a one-off — the "one page, once" finding is RETIRED
  2026-08-25.** It has fired twice: Aug 17 (`/feature-requests` + its `?lang=ja` variant) and
  Aug 21 (`/about?lang=ja`). Roughly one new unrequested page every four days, working the
  `?lang=ja` long tail first. **Prediction to test: a new unrequested URL should appear in the
  indexed list around Aug 25-26.** Check the drilldown, not the controls — the controls
  (`/support`, `/feedback`, `/privacy`, `/terms`) remain unknown to Google entirely and are a much
  slower instrument.

- **Rows-sum gap is still growing: +1 -> +2 -> +5 -> +6.** PAGES rows summed 122 against a stated
  total of 116 on 08-25. Almost certainly GSC's own aggregation/anonymisation rather than an error
  in the decomposition, which has reconstructed the headline exactly seven runs running. Name it
  each run; do not chase it unless it starts distorting a conclusion.

- **Homepage position is oscillating, not drifting.** Five runs: 12.7, 12.8, 12.8, 12.3, 12.8. The
  08-21 "honest residual" and the 08-22 "resolved as noise" both hold. Stop reopening it.

- **Junk `X vs Y` matches.** `fullcontact resolve vs bdex identity graph` (2026-08-25, 1 impr) is a
  B2B identity-graph query caught by the `/vs` pattern. **Not filtered to PAGES, so the hub match
  is assumed, not verified.** Harmless at n=1. If irrelevant B2B queries start outnumbering real
  category queries on `/vs`, the hub's title and description are attracting the wrong intent and
  should be looked at.

- **Clicks: no new click since 2026-08-10.** Every day from Aug 11 to Aug 22 logged zero. The
  headline click count has only ever fallen because old launch-week days age out of the 90-day
  window (5 -> 4 -> 3 -> 1). **Report the zero-streak, not the headline delta.**

## Competitive watch

- [ ] **trywend.io is executing this playbook and ranking for it.** Live and indexed as of
      2026-08-12: "What Happened to Clay (clay.earth)? Clay Is Now Mesh", "Mesh (formerly Clay)
      Alternatives in 2026", "Wend vs Mesh, formerly Clay (2026)". Dex ranks `/blog/mesh-review/`.
      The rebrand-intent window is real but is being taken while Weft is invisible. Argues for
      urgency on verification and links — **not** for writing more pages.
