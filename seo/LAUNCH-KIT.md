# Launch Kit — the priority queue

Copy-paste-ready assets, ordered by value per unit of effort. Work top-down. Log every submission
in `LOG.md` with the date and what came back.

**Status legend:** `TODO` · `SUBMITTED (date)` · `LIVE (url)` · `REJECTED (reason)`

> **Status 2026-08-24 — owner-gated for the 13th consecutive run.** Everything below §0 is a
> publishing action taken in the owner's name: creating a directory listing, posting to HN or
> Product Hunt, sending the crm.org correction. A scheduled run with nobody present is not the
> place to take them, so no submission has been made. The copy is written and, as of today, matches
> the new positioning. GSC on 2026-08-24: 33 external links from 3 domains — apple.com 28,
> reddit.com 3 (our own self-posts), appagg.com 2. **Zero third-party links, unchanged for 13
> runs.** This file is the only lever left that changes that number.

---

## v1.1 App Store release notes

### English

Getting started is smoother, and privacy-sensitive features now wait for your choice.

- Guided setup helps you add your first person and first note.
- iCloud sync and the daily reminder stay off until you turn them on.
- Deletion and privacy wording is clearer.
- Small fixes and polish throughout.

### 日本語

はじめの設定をわかりやすくし、プライバシーに関わる機能を自分で選べる初期設定に整えました。

- 最初の人と最初のメモを追加するガイドを追加しました。
- iCloud同期と1日1回の通知は、自分でオンにするまでオフです。
- 削除とプライバシーの説明をより明確にしました。
- 細かな修正と仕上げを行いました。

---

## 0. Blocked on the owner — do these first, they gate everything

> **2026-08-26 status of this file: still untouched, thirteenth consecutive run.** Zero third-party
> referring domains. Every item below is owner-gated.
>
> 🟢 **But the framing has changed and it matters for prioritisation.** This run measured `/vs`
> moving 59.3 → 47.9 and `/vs/folk` 64.2 → 55.8, four new category queries, and daily impressions
> tripling — **all with the link graph completely static.** Links are still the lever for page 5 →
> page 1. They are **not** what was holding these pages at 60. So the honest pitch for doing this
> work is no longer "nothing can move until we get a link"; it is **"the pages are climbing on
> their own and a single real referring domain would compound that."**
>
> 🔴 **The number to lead with when asking the owner for ten minutes: zero clicks on every single
> day from Aug 11 to Aug 23.** Impressions have tripled and produced no click. Distribution is what
> closes that gap, and none of it is agent-executable.


### 0a. Google Search Console — `DONE (2026-08-12)` ✅ · indexing requested 2026-08-16 ✅
**The 08-11 entry here was wrong.** The property has existed all along under the owner's
**second** Google account — console URL `/u/1/`. Sitemap submitted 2026-08-12
(it had never been submitted; that part was real). Add `&hl=en`, the UI defaults to Japanese.

**Request Indexing — done 2026-08-16.** Nine pages queued: `/vs/clay`, `/vs`, `/vs/dex`,
`/vs/notion`, `/vs/folk`, `/blog/why-another-personal-crm`, `/52-weeks`, `/about`, `/press`.
All nine had reported **"URL is unknown to Google"** beforehand. Done under the task's standing
approval and only after the deploy landed, so the pages Google fetches are the current ones.

🟢 **RESULT, 2026-08-17: all nine are indexed.** Each now reports "URL is on Google — Page is
indexed"; the control page `/support`, which was deliberately not requested, still reports "URL is
not on Google." Indexed pages went **1 → 10 in 24 hours** and the cause is unambiguous.
**Request Indexing is the discovery mechanism on this site.** File genuinely new or genuinely
changed pages through it; do not wait on the sitemap.

🟢 **2026-08-20 — natural discovery started; Request Indexing is no longer the only path.**
`/feature-requests` and `/feature-requests?lang=ja` are indexed and were **never requested**
(both skipped on 08-16 as low value). Inspection names **`https://getweft.xyz/` as the referring
page** — the first referring page ever reported on this site. Indexed count in the aggregate
report: **12**. Discovery is partial: `/support`, `/feedback`, `/privacy` and `/terms` remain
unrequested and unindexed, and are held as the control set. **Do not file them.**

**Sitemap: CLOSED 2026-08-17.** The drill-down `Last read` moved 8/14 → 8/16 with the same
"Sitemap could not be read" error, so the delete-and-re-add is answered and **spent — do not
repeat it.** It also stopped mattering: ten pages are indexed via a sitemap Google has never
read.

### 0b. Bing Webmaster Tools — `DONE` ✅ · **CLOSED 2026-08-18 — nothing technical left to do**
Checked properly on 2026-08-16: `getweft.xyz` is a **live property** and has been since at least
**2026-08-05**. The "not signed in" note came from a single glance at a signed-out landing page on
08-11 and was then copied forward by four later runs. *(The page takes ~20 seconds to render —
an early screenshot looks signed-out even when it is not.)*

**State on 2026-08-16:**

| | |
|---|---|
| Sitemap status | **Success** — 15 URLs discovered, 0 errors, 0 warnings |
| Last crawl | 8/7/2026 |
| Search performance | 0 clicks, 0 impressions |
| Site Explorer → Indexed URLs | **"No data available"** |

So Bing has **discovered all 15 URLs and indexed none.** The discovery path works; the authority
problem is the same one Google has.

**The valuable by-product:** Bing parsing the identical `sitemap.xml` with zero errors is what
proved the file was never the cause of Google's "Sitemap could not be read." Use Bing as the
control whenever Google reports a file-level fault.

**2026-08-17 — Bing is further behind than 08-16 recorded, and it has now been acted on.**
URL Inspection on `/` reads **"Discovered but not crawled — URL cannot appear on Bing."** Bing has
never fetched the homepage. The IndexNow panel shows **all 15 URLs received 08-16 at 07:29
(source "Self")** — so delivery works and produced zero crawls.

**Submitted the 10 priority URLs via Bing URL Submission** (URL Inspection → *Request indexing*),
which is a different mechanism from IndexNow and is what Bing's own error text recommends.
Verified: **10 rows in the submission log, no duplicates, quota 90/100 left**, resets in 22h.
Quota is generous — ~100/day — so this is repeatable if it proves to work.

*Gotchas:* verify the URL inside the confirmation dialog before clicking Submit — typing a new URL
while the previous dialog is closing silently fails and the next request re-fires the **previous**
URL (one duplicate `/vs/folk` was caught and cancelled). The window can also resize mid-session,
moving the Submit button.

🟢 **ANSWERED 2026-08-18 — no, and this section is now CLOSED.** `/` is still *"Discovered but
not crawled"*; `/vs/notion`, discovered **11 Aug**, has still never been fetched. The submissions
changed nothing in 24h, on the same site where Google's Request Indexing worked overnight.

**The decisive check was Bing's own Live URL tab**, which no prior run had used — the analogue of
GSC's TEST LIVE URL. On both `/` and `/vs/notion`, today at 07:10–07:11:

> ✅ **URL can be indexed by Bing** · ✅ **No SEO/GEO issues found** · ℹ️ 2 markup types

That also **disproves** the "known to Bing but has some issues which are preventing indexation"
message recorded on 08-17 — Bing's live fetch of that exact URL finds zero issues. Boilerplate,
not a defect.

**Everything testable on Bing is green and Bing has crawled 0 pages in 13 days.** Sitemap parses,
IndexNow delivers, submissions log, the page fetches clean. There is no technical fault left and
no agent-executable lever left. Bing's crawl scheduling for an unknown domain is a **trust
judgment — the same authority problem as everything below §1.**

🚫 **Do not re-submit these URLs and do not re-investigate Bing.** Doing the same thing again is
not a finding. Re-read the state occasionally; treat a change as news.

### 0c. IndexNow key — `DONE (2026-08-15)` ✅
Key file verified: `https://getweft.xyz/0325d2ef1f3c51e28992f5b343647609.txt` returns 200 and its
body is exactly the key `indexnow.sh` sends.

`indexnow.sh` was **also rewritten on 2026-08-15** — it had been ignoring its arguments and
pinging a hardcoded, out-of-date list of 10 URLs on every run, which is the throttling behaviour
this note warned about. It is now argument-driven and pre-checks each path for a 200:

```
sh marketing/scripts/indexnow.sh /vs/clay /vs/dex     # only what changed
```

**First real submission: 2026-08-16.** `indexnow.sh --all` — all 15 URLs pre-checked 200, POST
returned **HTTP 200**. `--all` was justified because that deploy rewrote internal links on every
page. Default back to naming only changed paths.

---

> ### ⚠️ Everything below §1 is owner-gated. Read this before wondering why nothing moves.
>
> As of 2026-08-23 these items have sat at TODO for **twelve** consecutive runs. That is not neglect —
> **no scheduled agent run can clear them.** AlternativeTo, SaaSHub and Indie Hackers require
> *creating an account*; the crm.org correction requires *sending mail as the owner*; Reddit,
> Show HN and Product Hunt require *posting publicly as the owner*. An automated run is not
> permitted to do any of those, and should not be.
>
> The copy below is written, fact-checked and ready to paste. **The bottleneck is 20 minutes of
> the owner's time, not more agent work.** As of 2026-08-23 the site side is working — **12 pages
> indexed, five earning impressions, and now TWO non-brand category queries
> (`dex crm alternative`, `folk crm pricing`), each matching the correct page** — and there are
> still **0 third-party referring domains, twelve runs running.** This queue is the binding constraint on the whole project.
>
> 🟢🔴 **08-23 removes the last excuse for waiting: the pages are PROVEN, and still invisible.**
> For eleven runs it was fair to ask whether the comparison pages were any good. That question is
> answered. Two category queries have now matched them — `dex crm alternative` → `/vs` (a list
> query hitting the hub) and `folk crm pricing` → `/vs/folk` (a product query hitting the specific
> page). **Google is matching them correctly.** Five of nine pages surface; `/vs/notion` matches at
> position 1.0.
>
> And they earned **zero clicks between Aug 11 and Aug 20** — ten straight days — because the two
> pages carrying volume rank **59.3 and 64.2**. The argument for this queue is therefore no longer
> a prediction that content will not be enough. **It is a measurement: correct, indexed, accurate
> pages ranking on page six, because nothing on the internet links to them.**

> 🔴 **08-22 makes the cost concrete, not abstract.** The two pages that carry any impressions
> rank at **54.5 and 62.2** — page six or seven — and have earned **zero clicks in four days.**
> The pages are written, indexed, served and correct. They are ~50 positions from being seen, and
> **the only input that closes that gap is a referring domain.** One real inbound link is still
> worth more than anything else on this list.
>
> **Truer again on 2026-08-18: Bing is now closed too.** With the Bing technical thread shut, the
> sitemap thread shut, the deploy live and ten pages indexed, **there is no remaining engine-side
> work of any kind.** The queue below is not one of several options — it is the only one.
>
> **This is truer on 2026-08-16 than it has ever been.** Every other lever is now spent: the code
> is shipped and live, Bing is set up and reading the sitemap cleanly, nine pages are sitting in
> Google's priority crawl queue, and IndexNow has been pinged. There is no remaining technical
> task an agent can do that would move traffic. **Links are the entire remaining story.**

## 1. Directory listings — no gatekeeper, permanent, crawled

These are the cheapest real links available. None require a launch date.

### AlternativeTo — `TODO`
*Name re-verified 2026-08-13 against the iTunes Lookup API: **Weft: Personal CRM Journal**
(it was "Weft — Stay Close" when this kit was written). Use the current name — a directory entry
that disagrees with the App Store gets rejected or de-duplicated.*

***Slug correction (2026-08-13):** the 08-12 note said the URL slug was still `weft-stay-close`
and should not be corrected. That is now false — Apple has moved it, and
`…/weft-stay-close/id6770074864` **301s** to `…/weft-personal-crm-journal/id6770074864`. Always
link the canonical form:*
`https://apps.apple.com/us/app/weft-personal-crm-journal/id6770074864`

*Note when writing listings: **five-plus other live products are called Weft**, including
`getweft.app` (a wardrobe app one TLD away). Always use the full name, never the bare word.*

https://alternativeto.net/manage/new-app/ — list Weft as an alternative to Dex, Mesh, Monica,
Notion. High domain authority, and it is a common source for AI answer engines.

> **Name:** Weft: Personal CRM Journal
> **Category:** Personal CRM / Productivity · **Platform:** iOS
> **License:** Freemium
> **Short description:** A private, local-first personal CRM for iOS, designed for the small circle
> you actually want to stay close to — not a contact database. Write one line after you talk; Weft
> keeps it in context and surfaces a short Today list. There is no Weft account or notes backend,
> and no cloud AI reads or writes your notes. Premium users can explicitly enable private iCloud
> sync; synced records are encrypted in transit and at rest. Free for 7 people forever; Premium
> supports unlimited people for $18.99/year or $39.99 once.

### Other directories — `TODO`
- **Product Hunt** — see §2, needs a scheduled date.
- **Indie Hackers** products directory — free listing, allows a founder story.
- **SaaSHub** — https://www.saashub.com/submit — mirrors AlternativeTo, separately crawled.
- **Apple's own "Made in Japan" / indie roundups** — see §4.

---

## 2. Show HN + Product Hunt — one shot each, do not waste them

Do **not** fire these until GSC is verified. If the launch lands while the site is invisible to
Google you lose most of the compounding benefit.

### Show HN — `TODO`
Post Tue-Thu, 8-10am ET. Title must start `Show HN:`. No marketing voice; HN punishes it.

> **Title:** Show HN: Weft – a local-first personal CRM for your small circle
>
> **Body:**
> I built this because I realised I had not called my closest friend in four months, and I only
> noticed by accident.
>
> Every personal CRM I tried was built for networkers — thousands of contacts, LinkedIn
> enrichment, pipeline views. I did not want a pipeline for my friends. I wanted somewhere to
> write "she is worried about her mum's surgery on the 14th" and see that open thread when I next
> checked who was on my mind.
>
> So Weft is designed around a small circle: free supports seven people, and Premium supports
> unlimited people. Notes stay local by default. Premium users can explicitly
> enable private CloudKit sync, where records are encrypted in transit and at rest. There is no
> Weft notes backend, and Weft cannot access those private records. No cloud LLM reads or writes
> your notes; I think an auto-generated summary of a friend defeats the point.
>
> Trade-offs, honestly: iOS 26 only, so most of the world cannot run it. No web app. No import,
> so you type the names in yourself. If you need to track 500 people, Dex or Mesh will serve you
> far better and I would rather you used them.
>
> Free for 7 people, $18.99/year or $39.99 once. Solo dev in Tokyo.
> https://getweft.xyz

### Product Hunt — `TODO`
Book a Tuesday or Wednesday. Needs: gallery images, a 60s demo video, first comment ready.
Reuse the Show HN body, softened, for the first comment.

---

## 3. The crm.org correction email — `TODO`

crm.org's personal-CRM roundup still lists Clay at clay.earth. Clay was acquired by Automattic in
June 2025 and is now **Mesh** at me.sh. A correction email is a legitimate reason to make contact
and often earns a mention.

> **Subject:** Correction for your personal CRM roundup — Clay is now Mesh
>
> Hi — small factual note on your personal CRM roundup: Clay (clay.earth) was acquired by
> Automattic in June 2025 and has rebranded to Mesh, at me.sh. The old name and domain still
> appear in the piece. Their pricing page now lists a free Personal tier up to 1,000 contacts and
> Pro at $10/month billed annually.
>
> Unrelated, and entirely up to you: I make a small iOS personal CRM called Weft
> (https://getweft.xyz) — local-first, no Weft account, and designed around a small circle. It is a
> deliberately narrow tool and not a fit for every roundup, but if you ever cover the
> privacy-first end of the category I would be glad to answer questions.
>
> Either way, thanks for maintaining the list.

**Rule:** send the correction because it is true and useful. Do not condition it on coverage.

---

## 3b. Roundup inclusion emails — `TODO` (found 2026-08-17, extended 2026-08-23)

Four live "best personal CRM" roundups that already rank and that periodically refresh their
entries. A mention in any of them is a real third-party link — currently the site has **zero**.
These are *inclusion* requests, not attempts to outrank the page.

**⚠️ Target list re-verified 2026-08-25 — two of the four were wrong.**

- **🔴 Dex — "Personal CRMs in 2026: The Complete List (60+ Apps Compared)"**
  `getdex.com/blog/personal-crm-list/` — **DEAD, HTTP 404** as of 2026-08-25. Dex serves its own
  "Page not found". Removed as a target. The live replacement is
  `getdex.com/blog/personal-crm-for-networking/` (16 Jan 2026, Kevin Sun), which lists Dex, Clay
  (noted as now Mesh), Monica, Covve, Notion, Airtable, folk, Regards, Contacts+, Orvo and a
  "Shut-Down Personal CRMs" section. Competitor-owned and realistically unpitchable — keep it as
  competitive intel, not as an outreach target.
- **🟢 `yourpond.io/blog/best-personal-crm-apps-2026`** — live, still a roundup ("The 5 Best
  Personal CRM Apps in 2026, Tested Hands-On"), covers Dex, Clay, Monica, Cloze. Contact
  `hello@yourpond.io`; solo founder Emily Hyeamang (LilyPadLabs), per `yourpond.io/about`.
  Competitor-owned but indie-to-indie — **highest odds of a human reply.**
- **🟢 `blablanote.com/blog/best-personal-crm-apps/`** — live, still a roundup, covers Dex, Clay,
  Monica, folk, Covve, Notion. Contact `hello@blablanote.com` or the form at
  `blablanote.com/contact/`.
- **🟡 iGeeksBlog — "Best CRM Apps for iPhone and iPad in 2026"**
  `igeeksblog.com/best-iphone-crm-apps/` — live, but **it is a sales-CRM roundup, not a personal
  CRM roundup**: the actual list is Zendesk Sell, Contacts Journal CRM, Zoho, Nimble, Salesmate,
  MS Dynamics, Insightly, OnePageCRM, Capsule. Dex, Clay/Mesh and Monica are not on it. An
  inclusion ask would be a category mismatch. If pitched at all, pitch it as a *review request*
  via `igeeksblog.com/contact/` (the form has a "Review Request" subject option), not as an
  addition. Note `/contact-us/` returns HTTP 410 — use `/contact/`.
- **🟢 `intriq.app/blog/best-personal-crm-apps-for-iphone/`** — live, covers Dex, Monica, Covve.
  Contact `support@intriq.app` or `intriq.app/feedback/`. Competitor-owned (iPhone personal CRM).
- **🟢 `dextr.app/articles/best-personal-crm-apps-in-2026/`** — live, covers Dex, Clay, Monica,
  folk, Notion, Airtable, Contacts+. Contact `support@dextr.app` (per `dextr.app/support/`).
  Competitor-owned (iOS personal CRM).

**Pattern worth naming:** five of the seven live personal-CRM roundups are published by direct
competitors. The only genuinely independent, pitchable outlet in the set is **crm.org** — and
iGeeksBlog, which does not actually cover this category. That is the shape of the niche.

Draft — keep it short, factual, and easy to say yes to. Send as the owner.

> Subject: Weft (iOS) for your personal CRM roundup
>
> Hi — I build Weft, a personal CRM for iOS. I saw your roundup of personal CRM apps and
> wondered whether it's worth a line.
>
> The short version: notes stay local by default, there is no Weft account or notes backend, and
> no cloud AI reads or writes them. Premium users can explicitly enable private CloudKit sync.
> Free for up to 7 people, iOS 26+. It's a one-person project, released May 2026.
>
> https://getweft.xyz · https://apps.apple.com/us/app/weft-personal-crm-journal/id6770074864
>
> Happy to send a promo code if you'd like to try it, and no hard feelings if it isn't a fit —
> it's a young app and I know it's a crowded list.
>
> — Amit

**Rules:** one email each, no follow-up chasing, and never offer anything in exchange for a link.
Log what comes back.

### 📨 Gmail drafts created 2026-08-25 — `DRAFTED, NOT SENT`

Four drafts are sitting in the owner's Gmail Drafts folder. **Nothing was sent** — sending is the
owner's call and takes one click each. They are one click from being the first real outreach in
15 runs.

| Draft | To | Subject |
|---|---|---|
| crm.org correction (§3) | `info@crm.org` | Correction for your personal CRM roundup — Clay is now Mesh |
| Pond inclusion | `hello@yourpond.io` | Weft (iOS) for your personal CRM roundup |
| BlaBlaNote inclusion | `hello@blablanote.com` | Weft (iOS) for your personal CRM roundup |
| Dextr inclusion | `support@dextr.app` | Weft (iOS) for your "Best Personal CRM Apps in 2026" list |

Not drafted: **intriq.app** (`support@intriq.app`) — duplicate the BlaBlaNote draft if wanted;
**iGeeksBlog** — wrong category, see above.

Each draft states where Weft is worse (iOS 26 only, iPhone only, no import, no reviews) before it
states anything good. That is deliberate: it is true, it is the site's voice, and it makes the
email easy to act on rather than easy to delete.


## 4. Indie iOS press — `TODO`

Small, personal, one at a time. Include a promo code. Never BCC a list.

- **The Sweet Setup** — https://thesweetsetup.com/contact/
- **MacStories** — app submissions; Federico Viticci and John Voorhees
- **9to5Mac** / **iMore** tips lines
- **Six Colors** (Jason Snell) — occasional indie roundups
- **Japanese Mac/iOS blogs** — an underused angle: solo dev in Tokyo, bilingual site

**Verified app facts (2026-08-12, iTunes Lookup API) — reuse these, do not re-derive:**
name `Weft: Personal CRM Journal` · v1.0.2 (2026-08-04) · first released 2026-05-21 ·
requires iOS 26.0 · free with IAP · Lifestyle / Productivity · 0 ratings.

> **Pitch (keep it this short):**
> Weft is a local-first personal CRM for iOS, designed for a small circle. There is no Weft account
> or notes backend, and no cloud AI reads or writes notes. Premium users can explicitly enable
> private CloudKit sync. Built by one person in Tokyo. Free for 7 people; Premium supports unlimited
> people for $18.99/yr or $39.99 once. Happy to send a promo code.
> https://getweft.xyz

---

## 5. Reddit — `TODO`, rules read first-hand 2026-08-25

**Cold start, corrected 2026-08-13.** The 3 Reddit links GSC reports are **our own** — two
self-posts by `u/Cold-Tear-968` in **r/apps** (1 upvote, 0 comments) and **r/sideprojects**. An
earlier note claimed these were unprompted third-party mentions and a warm entry point. They are
not; there is no existing thread to join.

**Treat the r/apps result as a test that failed.** The small-circle product framing earned 1
upvote and no comments. Do not recycle it.

### 🔴 Do not post. Rules read directly from each sub's `/about/rules.json`, 2026-08-25.

Every one of these bans self-promotion outright; several name app promotion specifically and
state that violations are permanent bans. The playbook's "~39% ban it" estimate was, if anything,
optimistic for the obvious subs.

`r/productivity` · `r/ADHD` · `r/Journaling` · `r/digitalminimalism` · `r/NoteTaking` ·
`r/privacy` · `r/simpleliving` · `r/Anticonsumption` · `r/selfimprovement` · `r/Productivitycafe`

Specifics worth remembering:
- **r/ADHD** — "No ads or app promotion… Violations = permanent ban. NO EXCEPTIONS."
- **r/Journaling** — the rule title is literally "App promotion will get you banned."
- **r/productivity** — bans self-promotion "even if asked for recommendations."
- **r/NoteTaking** — bans paid *and freemium* apps; open source only. Weft is freemium.
- **r/privacy** — bans closed-source privacy software, and app posts are on hold entirely.
- **r/selfhosted** — wrong audience, not just a rules problem: mobile apps are allowed only as
  companions to a self-hosted backend. Weft has no backend at all.

**🔴 `r/PersonalCRM` is dead.** 9 subscribers, `subreddit_type: restricted`,
`restrict_posting: true`. Build nothing on it. (It looks like the obvious target; it is not.)

### 🟢 The three that have no self-promotion rules at all

Verified: each returns **zero rules** from `/about/rules.json`.

- **`r/CRMSoftware`** — 12,592 subs. Small, but perfectly qualified, and it is where the live
  conversation actually is. Dex's own founder posts there.
- **`r/CRM`** — 56,574 subs.
- **`r/SideProject`** — 817,732 subs. Big and promo-tolerant by design.

### 🟡 Conditional — real hoops, worth clearing

- **`r/iosapps`** — needs **10 points of local karma** earned by commenting in the sub first;
  self-promotion capped at once per developer per 30 days; non-qualifiers are confined to the
  monthly App Shelf Megathread; flair required (Freemium). **Notable: the sub bans generative-AI
  and AI-wrapped apps, which makes Weft's no-AI-on-notes stance an asset rather than a
  liability here.** This is the best-fit large sub, and the karma requirement is a week of
  genuine commenting, not a trick.
- **`r/apple`** — developer self-promotion allowed **on Sundays only** (California time),
  self-post only, with organic-participation requirements enforced.
- **`r/ProductivityApps`** — once a month, needs 10 community karma.
- **`r/iphone`** — must modmail the mods first.
- **`r/PKMS`** — for-profit systems go in the monthly self-promotion thread or you get banned.
- **`r/macapps`** — same shape as r/iosapps, but **Weft has no Mac app**, so it is a poor fit.

### Two live threads worth an honest reply

These are real, open, and in a zero-rules sub. A reply is not a launch — it is answering someone
who asked, with the disclosure up front and the limitations stated.

1. **r/CRMSoftware, 2026-07-26** — "Best Personal CRM for Relationship Management and Contact
   Reminders", 9 points / 40 comments.
   `reddit.com/r/CRMSoftware/comments/1v6rzm7/`
   The clearest switching signal found anywhere: a user tried Dex, liked it, and will not pay
   $144/year — and says they are *still looking*. Dex's founder is in the thread.
2. **r/CRMSoftware, 2026-08-20** — "Need a Personal CRM That Helps Me Remember People",
   8 points / 14 comments. `reddit.com/r/CRMSoftware/comments/1vtisvm/`
   A former Dex user objects to the price and to Dex auto-appending data to every contact. Dex's
   team replies in-thread; someone else drops a Mesh affiliate link.

**Paste-ready reply — use as a comment, not a post. Owner sends it, from an account that has
commented elsewhere first.**

> Disclosure up front: I make one of these, so discount accordingly.
>
> If you want the thing that remembers your whole network — job changes, last email, LinkedIn —
> Dex and Mesh genuinely do that and nothing I've built comes close. That's worth the money if
> your network is your work.
>
> The thing neither of them does well is the *small* version. I wanted somewhere to write "she's
> worried about her mum's surgery on the 14th" and see that again next time I thought about her.
> Seven people, not seven hundred. So I built Weft for that. Notes stay on the phone, there's no
> account, and no AI reads them — which is a feature to me and a missing feature to plenty of
> other people.
>
> Honestly, the reasons not to: iOS 26 or newer only, iPhone only, no import at all, and it's
> three months old with no reviews. If any of those are dealbreakers, Dex is the safer answer and
> I'd rather you used it than were disappointed.
>
> https://getweft.xyz

**Rules for this, and they are not negotiable:** disclose in the first line, state the
limitations before the pitch, recommend the competitor where the competitor is genuinely better,
one comment per thread, and no follow-up if it lands badly. If it reads like marketing in a
zero-rules sub, the sub gets rules.

### The lifetime-pricing signal

Two separate threads — r/macapps 2026-06-12 (25 comments) and r/iosapps 2026-03-29 (36
comments) — show active resentment of *subscriptions* for apps that sync via the user's own
iCloud, and people explicitly asking for a lifetime option. Weft's $39.99 one-time tier answers
a complaint the category keeps generating. Lead with it, not with the yearly price.
