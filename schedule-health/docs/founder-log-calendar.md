# Founder Log — 90-day content calendar

> **Status:** 🟡 Active build-out | **Purpose:** One distinct, on-topic post per day for 90 days, posted identically to LinkedIn and the ordo7.pro blog, with consistent Nocturne visuals throughout. | **Last Updated:** 2026-07-29

Companion to `brand-narrative.md`, which holds the locked voice rules and the "don't fabricate" standard this calendar is built to honor. This doc is the day-by-day topic bank; `render/` (in `marketing-assets/linkedin-founder-log/`) is the graphic pipeline; `backend/src/blog-content.js` is where the matching blog post for each day gets appended.

**Changelog (2026-07-20):** swapped two Slot G days to cover real product capabilities the market hasn't heard about yet, per `brand-narrative.md`'s new "Product capabilities" section — Day 014 (was "audience before ask," now redundant with Day 044's near-identical angle) → **Ask Ordo spotlight**, timely because a well-funded competitor just validated the same feature category; Day 077 (was "scope cuts") → **what-if sandbox spotlight**. Reserved, not yet assigned a day: **Portfolio Overview / Multi-Project Leaderboard**, **printable status report**, **Team seats**, **shareable snapshot links** — all real, all currently undocumented in any Founder Log content. These don't have a natural home in the current 7-slot wheel without displacing more reflective/meta topics than is worth it in one pass — flag for a decision on where they go (a short feature-spotlight sub-series, or folded into the next 90-day cycle) rather than cramming them in unilaterally.

**Changelog (2026-07-20, second entry):** sharpened Day 035 (Slot G) with real, cited numbers — a leading schedule-analytics platform's own 2026 industry report independently confirmed the exact data-integrity problem the original generic topic was gesturing at (44% of schedule updates carry risky changed-actual-dates, teams self-rate quality ~3x better than measured). Same "never name the publisher, reference generically" rule applied as Day 014. Copy in `batch-03-linkedin-captions.md`, graphic rendered, blog post appended.

## The structure: a 7-slot weekly wheel

Every day maps to one of 7 recurring content categories, so the calendar has rhythm (same 7 categories every week — the "consistent theme, feel") while every single day covers a different specific topic (the "different topic every day"). Slot assignment is just `(day number − 1) mod 7`:

| Slot | Category | What it is | Source material |
|---|---|---|---|
| **A** | Build Log | What actually happened in the build this week | Live/current — real milestones only |
| **B** | Spark / Market Thesis | Why now — the boom, the labor shortage, the migration parallel | `brand-narrative.md` → "The spark" |
| **C** | Educational (DCMA-14) | One schedule-health concept per post, plain-language | The real DCMA 14-point assessment |
| **D** | Industry Pain Point | A specific industry's scheduling reality | `brand-narrative.md` → Founder background (5 industries) |
| **E** | Founder Story | A real, quantified anchor from Taj's track record | `brand-narrative.md` → confirmed track record |
| **F** | User Feedback / Community | A real user comment or request, anonymized | Live/current — real quotes only, never fabricated |
| **G** | Reflective / Meta | Why build in public, who this is for, how the product thinks | Voice + product philosophy |

**Hard rule for Slots A and F:** these are the two "live" categories. Never pre-write a specific milestone or quote that hasn't happened yet. If a given week has nothing real to report, that day's post either slips to the next real event or runs a category-appropriate placeholder ("still heads-down on X — more next week") rather than inventing content. This is the same standard the product holds itself to in `design-notes.md` ("don't fabricate metrics") — the brand doesn't get a pass the product doesn't get.

Portrait side alternates strictly left/right by day (odd = left, even = right) for visual rhythm, matching Founder Log 001/002.

## Slot C — the real DCMA 14-point checklist

This calendar runs the actual, industry-standard DCMA 14-point schedule health assessment as a 14-part educational series (13 fit inside these 90 days; the 14th — Baseline Execution Index — opens the *next* 90-day cycle, so the series completes rather than being cut short):

1. Logic 2. Leads 3. Lags 4. Relationship Types 5. Hard Constraints 6. High Float 7. Negative Float 8. High Duration 9. Invalid Dates 10. Resources 11. Missed Tasks 12. Critical Path Test 13. Critical Path Length Index (CPLI) 14. Baseline Execution Index (BEI) — *Day 91*

## The 90 days

Days 001–002 are already published (see `../marketing-assets/linkedin-founder-log/`). Everything below is the topic/angle for each remaining day — not final copy. Full copy + rendered graphics get drafted in batches (see "Drafting batches" below); writing all 90 in full now would front-load content past the point the live slots (A/F) can actually stay honest.

| Day | Slot | Topic |
|---|---|---|
| 001 ✅ | A | *Published.* Invite: "Scheduling's been broken for years. I decided to fix it." |
| 002 ✅ | B | *Published.* PMs are doing two jobs — Ordo7 takes one back |
| 003 | C | Logic — every activity needs a predecessor and a successor |
| 004 | D | Utility maintenance programs — why safety adherence and schedule discipline go together |
| 005 | E | Why I got into project controls, and what 8+ years and a PMP actually taught me |
| 006 | F | *Placeholder — real user comment/request, anonymized. Do not write until true.* |
| 007 | G | Why I'm building this in public — no big team, no permission, just the work |
| 008 | A | *Placeholder — real build milestone from the week.* |
| 009 | B | The staffing shortage — demand for controls talent is outpacing supply |
| 010 | C | Leads — why negative lag quietly breaks your logic |
| 011 | D | Manufacturing's capital boom, seen from the inside — project controls stretched thin |
| 012 | E | Improved schedule baseline accuracy 17% on a $1M–$25M energy portfolio — what that took |
| 013 | F | *Placeholder — real user comment/request, anonymized.* |
| 014 | G | A well-funded competitor just shipped "chat with your schedule." Ordo7's had it since day one — Ask Ordo spotlight |
| 015 | A | *Placeholder — real build milestone from the week.* |
| 016 | B | The CA→TX/AZ migration, and why infrastructure can't keep up — the org-capacity parallel |
| 017 | C | Lags — when "wait time" hides schedule risk |
| 018 | D | Pharma capital projects — why validation milestones leave zero slack |
| 019 | E | Ran $35M+ in monthly forecasting cycles, cut cost variance 12% — the discipline behind that |
| 020 | F | *Placeholder — real user comment/request, anonymized.* |
| 021 | G | Who Ordo7 is actually for — superintendents, facilities directors, bond program directors |
| 022 | A | *Placeholder — real build milestone from the week.* |
| 023 | B | The data-center and manufacturing capital boom driving the demand spike |
| 024 | C | Relationship Types — why Finish-to-Start should dominate your network |
| 025 | D | Oil & gas turnaround planning — 18% schedule-deviation reduction through EVM |
| 026 | E | 11% performance improvement across a 15-project energy portfolio through variance analysis |
| 027 | F | *Placeholder — real user comment/request, anonymized.* |
| 028 | G | Why plain language is a design principle here, not a compromise |
| 029 | A | *Placeholder — real build milestone from the week.* |
| 030 | B | "The tool that didn't exist" — I've built this kind of tool before, by hand |
| 031 | C | Hard Constraints — how "must finish by" dates override the schedule's own logic |
| 032 | D | K-12 bond programs — delivering a $50M modernization 12% under budget, ahead of schedule |
| 033 | E | The Excel tool I built from scratch before Ordo7 existed — same instinct, earlier problem |
| 034 | F | *Placeholder — real user comment/request, anonymized.* |
| 035 | G | An industry report found 44% of schedule updates rewrite the actuals — why Ordo7 never will |
| 036 | A | *Placeholder — real build milestone from the week.* |
| 037 | B | Why plain language beats a 35-metric dashboard nobody has time to read |
| 038 | C | High Float — the tasks nobody's watching because they look safe |
| 039 | D | Utility programs and the compliance clock — why maintenance schedules don't get extensions |
| 040 | E | Delivering a $50M K-12 modernization program 12% under budget, ahead of schedule |
| 041 | F | *Placeholder — real user comment/request, anonymized.* |
| 042 | G | The feedback loop is already built in — why this product won't ship-and-freeze |
| 043 | A | *Placeholder — real build milestone from the week.* |
| 044 | B | "Follow the journey," not "buy now" — why the ask right now is attention, not a sale |
| 045 | C | Negative Float — the clearest signal your schedule is already broken |
| 046 | D | Why manufacturing schedules break first when demand spikes faster than staffing |
| 047 | E | A 9% reduction in safety incidents on a water utility program — discipline as safety |
| 048 | F | *Placeholder — real user comment/request, anonymized.* |
| 049 | G | Why "zero setup, one upload" was the bar from day one |
| 050 | A | *Placeholder — real build milestone from the week.* |
| 051 | B | A dedicated analyst shouldn't be a luxury — what Ordo7 stands in for |
| 052 | C | High Duration — why a 44-day activity is a planning shortcut, not a plan |
| 053 | D | Pharma's other constraint — coordinating capital work around production/validation windows |
| 054 | E | 18% reduction in schedule deviation on an oil & gas turnaround using EVM |
| 055 | F | *Placeholder — real user comment/request, anonymized.* |
| 056 | G | Why I picked a boring, zero-dependency stack on purpose |
| 057 | A | *Placeholder — real build milestone from the week.* |
| 058 | B | The gap between "the schedule says green" and what's actually happening on site |
| 059 | C | Invalid Dates — actual vs. planned dates that don't make sense together |
| 060 | D | Turnarounds are the least forgiving schedule in any industry — why |
| 061 | E | A 15% cost reduction through supplier contract negotiations — controls beyond the schedule |
| 062 | F | *Placeholder — real user comment/request, anonymized.* |
| 063 | G | What "evolving, not static" has looked like these past weeks |
| 064 | A | *Placeholder — real build milestone from the week.* |
| 065 | B | Why this problem isn't new — it's just gotten louder as project volume climbs |
| 066 | C | Unassigned Resources — a task with no owner isn't a real task |
| 067 | D | K-12 bond programs — >95% schedule adherence, 30% fewer year-end budget lapses |
| 068 | E | Why I went back to finish a degree in Construction Management while already doing the work |
| 069 | F | *Placeholder — real user comment/request, anonymized.* |
| 070 | G | Why the score is shown with its logic, not as a black-box number |
| 071 | A | *Placeholder — real build milestone from the week.* |
| 072 | B | What happens to a project when nobody's watching the schedule full-time |
| 073 | C | Missed Tasks — what a blown baseline finish date is actually telling you |
| 074 | D | What a utility maintenance backlog actually costs, beyond the obvious |
| 075 | E | What a 4:45pm status-meeting scramble actually looks like — and why it keeps happening |
| 076 | F | *Placeholder — real user comment/request, anonymized.* |
| 077 | G | The what-if sandbox — test a schedule fix before you commit to it |
| 078 | A | *Placeholder — real build milestone from the week.* |
| 079 | B | Building for the person who inherited the controls job, not chose it |
| 080 | C | The Critical Path Test — does your "critical" path actually drive the finish date? |
| 081 | D | Manufacturing capital projects and the hidden cost of an under-resourced controls function |
| 082 | E | $100M+ in portfolios, five industries — what stayed the same everywhere I worked |
| 083 | F | *Placeholder — real user comment/request, anonymized.* |
| 084 | G | Two weeks from spark to launch-ready — what that pace cost, and what it didn't |
| 085 | A | *Placeholder — real build milestone from the week.* |
| 086 | B | The real cost of "we'll catch up on the schedule next week" |
| 087 | C | Critical Path Length Index (CPLI) — how much float cushion is really left |
| 088 | D | Why a pharma delay is never "just" a schedule problem |
| 089 | E | Why "the tool wasn't good enough" has been the pattern of my whole career, not just this once |
| 090 | F | *Placeholder — real user comment/request, anonymized. Closes the first 90 days on the community that's been following along.* |

## Drafting batches

Full copy + rendered graphics get produced in small batches, not all 90 at once — this keeps Slots A and F honest (nothing gets written before it's true) and keeps quality consistent (each batch gets reviewed against voice guidelines before it ships). First batch: Days 003–009 (closes out the rest of week one). See `../marketing-assets/linkedin-founder-log/render/` for the pipeline that turns a finished batch into graphics.

**Batch 04 (Days 010–012, 2026-07-25):** pre-drafted by Cresco so the daily posting Routine has ready-made content and never has to draft live — blog posts in `backend/src/blog-content.js`, captions in `../marketing-assets/linkedin-founder-log/batch-04-linkedin-captions.md`, graphics rendered and deployed to `backend/public/brand/` under descriptive slugs (`leads-negative-lag-p6-dcma-check-2`, `manufacturing-capital-boom-project-controls`, `schedule-baseline-accuracy-energy-portfolio`). Full status in `../marketing-assets/linkedin-founder-log/posting-log.md`.

## GTM action items (non-content — tracked here for visibility, not part of the daily posting cadence)

The Founder Log is one channel, not the whole go-to-market plan. These are the near-term, low-cost moves worth doing alongside it — sequenced cheap-and-true-to-brand first, expensive and enterprise-shaped later, since Ordo7 is bootstrapped and self-serve rather than funded like the larger players in this category. (Full research and reasoning behind this sequencing lives in the private competitive-intelligence tracking — ask before assuming any specific claim about a competitor's marketing is fair game for public content.)

- [ ] **SEO blog backlog** — a handful of dedicated long-tail posts targeting real commercial-intent searches, separate from the daily Founder Log narrative: "DCMA 14 point check software," "Primavera schedule health score," "P6 schedule review tool." Candidates for `blog-content.js` once the DCMA-14 educational series (Slot C) wraps around Day 087.
- [ ] **Earned-coverage outreach** — guest posts / interviews with PM and scheduling educators and niche communities (Planning Planet, PMI local chapters, construction-scheduling YouTube/newsletter voices); a guest lecture or case-study conversation tied to the Construction Management coursework.
- [ ] **Light-touch referral/consultant channel** — identify a handful of independent project-controls consultants or freelance schedulers who might refer clients; test an informal referral arrangement before building anything formal. **2026-12-07 update:** after ten straight empty runs on this category (freelance platforms either anonymize names or can't be independently verified — see `gtm-action-log.md`), the daily engine found its first real, independently-verified, send-ready target: **Walter McBrier**, founder of **GCM Group LLC** (globalcostmanagement.com, Boise ID) — a small, owner-led forensic schedule/delay-analysis and construction-risk-advisory practice with plain-text contact info. Gmail drafting was interrupted twice this run; the ready-to-send inquiry text (to `contact@globalcostmanagement.com`) is written out in full in `gtm-action-log.md`'s 2026-12-07 row, pending Taj's review and manual send. Honest caveat: his practice reads more litigation/advisory than "scheduling consultant who refers clients," so the referral-channel fit is a genuine open question, not a sure thing — the draft asks it directly.
- [ ] **Small, targeted event presence** — regional/local AGC chapter events or startup/tech-showcase tracks at larger conferences, not full booth sponsorship. Even just attending and turning it into real Founder Log content ("here's what I heard this week") is on-brand and costs a plane ticket. **2026-07-22 update:** the daily engine identified a real, dated candidate — AGC Technology Conference 2026 (Minneapolis, Aug 4-6) — and drafted a low-commitment inquiry to its exhibitor contact (Gmail draft, pending Taj's review, not sent). The only confirmed opportunity there is a paid $9.5K-$15K sponsor/exhibitor package, which runs against the "not yet, on purpose" rule directly below — the draft deliberately asks about a smaller option instead of committing to one. See `gtm-action-log.md`'s 2026-07-22 row for full detail. **2026-11-30 update:** a genuinely cheaper, more on-topic candidate surfaced — **ASCE2027** (Philadelphia, Mar 1-5), which includes ASCE's Construction Institute under one roof and publishes a **$4,250 small-business booth rate** (vs. AGC Tech Conference's $9.5K+). Gmail drafting was interrupted twice this run; the ready-to-send inquiry text (to named contact Sean Scully, sscully@asce.org) is written out in full in `gtm-action-log.md`'s 2026-11-30 row, pending Taj's review and manual send. **2026-12-21 update:** an even cheaper, more directly relevant candidate surfaced — the **University of Maryland Project Management Symposium, 2027** (April 29-30) — whose Exhibitor tier has run **$2,000** in recent years, with a direct precedent of a scheduling/EVM software vendor (SNA Software LLC) sponsoring before. Gmail drafting was again interrupted twice; the ready-to-send inquiry text (to named contact Kathleen Frankle, kfrankle@umd.edu) is written out in full in `gtm-action-log.md`'s 2026-12-21 row, pending Taj's review and manual send.
- [ ] **Not yet, on purpose:** paid conference sponsorship and published case studies both wait on having real, permissioned user results to point to — don't force either before that's true.

The three relationship-building items (earned-coverage outreach, referral channel, event presence) run on a daily automated engine — see `gtm-action-log.md` for the rotation, the research/draft-only rule, and the running log of what's been found and drafted.

## Cresco — recommended inserts (SEO-sourced)

> Added by **Cresco** (Growth & SEO analyst — see `cresco-growth-seo-agent.md`). Each topic targets a real, low-difficulty keyword Ordo7 can realistically rank for from a standing start. Slot into upcoming **Slot C (educational)** / product-explainer days; the posting routine can draw from here. Source: Semrush (US), Brief #1, 2026-07-22.

| Priority | Topic (Ordo7 voice) | Target keyword | Vol/mo | Difficulty | Why it's winnable |
|---|---|---|---|:--:|---|
| 1 | The DCMA 14-point check, in plain English | dcma 14 point assessment | 320 | 14 | Highest-volume low-difficulty term in Ordo7's wheelhouse; Ordo7 runs these checks. Commercial intent. |
| 2 | What a free XER viewer actually tells you about your schedule | xer file viewer | 40 | 0 | Ordo7 parses `.xer` directly — near-zero difficulty, commercial ($4.56 CPC). |
| 3 | Schedule Performance Index (SPI), without the jargon | what is schedule performance index | 90 | 12 | Ordo7 computes Earned Schedule; educational, low difficulty. |
| 4 | Which schedule dependency type is most common — and why it bites you | which type of dependency is most common in project schedules | 70 | 11 | Maps to the DCMA relationship-types educational post. |

**Longer-term commercial target (harder):** *project controls software* — 320/mo, difficulty 24, $13.03 CPC. Worth a dedicated product/comparison page once the domain has authority.

**Gate on all of the above:** ordo7.pro has *zero* organic footprint until Google indexes it — connect Google Search Console and submit the sitemap first (Cresco Brief #1).

### Week 2 check-in (2026-07-29) — gate still active, no new inserts

Ran the weekly re-check. Nothing below changes the four inserts above; recorded here so the next run has a real baseline to diff against.

- **Indexing: still zero.** `site:ordo7.pro` returns no results (WebSearch, 2026-07-29). Semrush `domain_rank`/`resource_organic` for ordo7.pro (us): `NOTHING FOUND` — 0 organic keywords, 0 traffic, unchanged from Brief #1. This is expected at ~1 week; not a regression.
- **Connectors: GSC and GA4 still not connected.** `get_connectors` (Windsor.ai) returns an empty connected-account list — no source has been authorized yet. The Brief #1 gate (connect GSC, submit sitemap) has not been actioned. This is the highest-leverage open task — it's the only way to see real query/impression data once Google starts crawling, and it can't be substituted with Semrush (which only sees confirmed rankings, not pre-ranking impressions).
- **Keyword volumes refreshed, same shortlist.** Re-pulled all 4 Brief #1 targets: `dcma 14 point assessment` (320/mo, KD 14) and `xer file viewer` (40/mo, KD 0) are unchanged. `what is schedule performance index` and `which type of dependency is most common in project schedules` moved from 90/KD12 and 70/KD11 (Brief #1) to 320/KD15 and 110/KD13 respectively — Semrush's own monthly volume-model update, not anything Ordo7 caused. Doesn't change the priority order.
- **Site audit: stable, minor-only.** Semrush Site Audit (project `ordo7.pro`, snapshot 2026-07-28) score 89/100, delta 0 vs. the 2026-07-21 snapshot — 1 error (structured-data markup), a handful of 1-count perf warnings (uncompressed/unminified/uncached JS-CSS, low text/HTML ratio), notices (multiple H1, no `llms.txt`, no HSTS, pages with only one internal link). Nothing new broke; nothing new fixed.
- **Backlinks: still no real authority.** `backlinks_overview` shows 25 links / 5 referring domains, but Authority Score 0 and 0 follow links — and `backlinks_refdomains` shows all 5 are `fiverr-*-seo-*.site` scraper/spam domains (domain score 2–3). Functionally zero backlink profile; not worth chasing yet.
- **Net:** week-over-week is "as expected, nothing to react to." No new calendar inserts this run — see the SEO-fixes list and recommendation in this week's Cresco brief for the prioritized next actions (GSC connection first).

## Obsidian / cross-references

- [[brand-narrative.md]] — voice rules, locked copy, the "don't fabricate" standard this calendar follows
- [[../marketing-assets/README.md]] — asset inventory
- [[../marketing-assets/linkedin-founder-log/render/README.md]] — render pipeline usage
