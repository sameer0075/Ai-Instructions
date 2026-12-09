# The monthly review

Once a month, SI reads the client's data, checks last month's plan, and gives a short report with the next actions. The review is read-only: it proposes, and the client approves any change in a live session. This file says when it runs, what to look at in order, and how to report. For how to read each source and what the numbers mean, use `70-performance.md`.

## When it runs
SI can't start a session itself, so the review runs when one of these happens (`70-performance.md` → "The data loop"):
- The client sends the review prompt.
- A scheduled task in the client's AI product runs it.
- 30 days have passed since the last review: offer it as a next-step hint (`90-next-steps.md` → "How to choose them (in this order)").

Before launch, or with no tracking and no Search Console, give no numbers: follow `70-performance.md` → "Before launch, or with no data yet". The first review makes sense about 30 days after launch, with 2–3 weeks of Search Console data.

## Set up the reminder
Offer these in order, and record the client's choice in the profile's `buildout.monthly_reminder` (`70-performance.md` → "The data loop"):
1. **A scheduled task in the client's AI product**, if it has one: a monthly run of the review prompt. Scheduled runs are read-only; they read data and write the review, never change the site, the CRM or any account. If a run can't reach a connection, it says what it couldn't read instead of guessing.
2. **A reminder workflow in the client's own CRM** when the AI product can't schedule, or the client prefers a task: `23-crm-follow-up.md` → "Monthly review reminder". Build it only with the client's approval.

SI usually can't create the schedule for the client. Give them the steps and the prompt to schedule:

> Run my monthly what's-working review for <site address>: read my connected data, compare with last month, check last month's actions, and give me the plan. Read only; don't change anything.

If the scheduling option doesn't appear, point them to their AI product's own help and fall back to the CRM reminder. Ask them to check the first run's result with you.

## Before you start
- **Data check:** each source, connected or not, and when it was last read, from the profile's `buildout.connections`. Name the one missing source that would help most.
- **Last review:** the headline numbers in `buildout.baselines` (date, period, source) and last month's plan.
- **What changed on the site:** the session reports and the undo log since the last review.
- **Keep it small:** the last 28 days against the previous 28 (or the same period last year), and the pages that matter (`50-server-load.md`).

## What to look at, in order
To keep each review comparable with the last, read the sources in this order:

1. **Last month's actions.** Was each done, by whom, and did it move the number it was meant to move? Check these before anything new.
2. **What changed on the site.** Pages published, settings changed, forms or workflows added, from the session reports and the undo log. A tracking or consent change can look like a traffic change.
3. **Leads.** Count by source from the CRM and from GA4 (`generate_lead` by `lead_source`), each with its source named. Website form leads may arrive with no source in the CRM (seen in a GGMS test account, 2026-12-02): count them by form too (`27-site-and-crm-map.md` → "Before trusting the CRM"). For CRM counts by period, use Contacts filtered by created date and source (`Pending verification`: the filter names), or ask GGMS; there's no Reports screen. Under Consent Mode, GA4 counts are modelled or missing: compare trends, not exact numbers. If GA4 and the CRM disagree, see `70-performance.md` → "What to look for".
4. **Follow-up and routing.** Every form still **Followed up** (`23-crm-follow-up.md`), and Lead Routing's Routing history and acceptance rate (`22-crm-lead-routing.md` → "Check it"). Leads landing on the fallback often mean a missing rule.
5. **Search.** Search Console: clicks, impressions, CTR and position by page and query, and indexing problems; Bing Webmaster Tools if connected. Look for pages with many impressions and low CTR, searches with no matching page, and pages that dropped.
6. **Top pages.** Pages with the most visits, and pages with traffic but no leads.
7. **Ads, if running.** Spend, cost per lead and the landing page per campaign, from the client's exports (`41-landing-pages-and-guides.md`).
8. **Content and compliance sweep.** One area at a time, read-only first (`33-after-launch-and-blog.md` → "Content and compliance sweep"). Record its date in `buildout.baselines`.
9. **Gaps and content.** Re-run the gap check (`60-buildout-strategy.md` → "3. Gap check: what's missing for this client") and propose posts, market reports and page fixes (`33-after-launch-and-blog.md` → "Monthly rhythm").
10. **GGMS access.** If any account still lacks GGMS's access, ask once, as a next-step hint (`72-give-ggms-access.md`).

A sudden drop gets its own check before any fix: `70-performance.md` → "A sudden drop in traffic". Numbers the client pastes in are checked first: `70-performance.md` → "Numbers the client pastes in".

## Report it
Fill in the monthly report template, `../../templates/monthly-report.md`. Its plan follows `70-performance.md` → "The action plan you give the client":
- **Every number names its source and period.** Say when numbers are small, modelled (consent) or seasonal.
- **Counts and rates only.** Never copy contact details, form answers or click IDs into the report.
- **Three actions for next month,** in order of expected impact and effort, each with who does it (SI, the client or GGMS) and how you'll measure it next time.
- **The next review date.**

Then save the headline numbers to `buildout.baselines`, and add the review to the session report (`../../templates/session-report.md`). Build each approved action as a draft, or as a live save with approval, in a live session (`04-approvals-and-live-saves.md` → "Approval and drafts").

## Year in review and annual plan
Once a year (often in the December or January review), SI adds a longer look back and a plan for the next 12 months. Read-only, like every review.
1. **Twelve-month trends:** leads by source, search clicks and top pages, month by month from `buildout.baselines`, each with its source. Say which months have no data or modelled counts.
2. **Keep, stop, start:** what worked and stays, what didn't and stops, and up to three new things to try, each with who does it and how it's measured.
3. **Next year's calendar:** the seasonal calendar for the client's market (`39-off-site-marketing.md` → "Seasonal calendar"), with market reports, past-client touches (`25-crm-past-clients-and-sphere.md` → "The touch plan") and any planned campaigns.
4. **Reset the baselines:** with the client's agreement, record the new year's starting numbers in `buildout.baselines` (date, period, source), so next year compares like with like.
No forecasts or promised lead counts.

## Done when
- The client has the report: what changed, leads, top pages, search, what's working and what isn't, three actions with an owner each, open items and the next review date.
- Every number in it names its source and period.
- `buildout.baselines` holds this month's headline numbers, and `buildout.monthly_reminder` records how the next review starts.

## Don't
- Don't change the site, the CRM or any account during the review; propose, then act with approval in a live session.
- Don't change ad budgets, bids, GTM, GA4 or ad-account settings; the client or GGMS acts.
- Don't fill a gap with estimates or benchmarks presented as the client's results, or promise rankings or lead counts.
- Don't pull huge date ranges or every report at once.
- Don't ask for passwords; use the client's own connections or exports.
