# Ad campaign plan

A plan for one paid campaign pointing at one landing page. SI proposes and checks; the client decides and spends. SI never creates or changes ads, audiences, budgets, tags or conversions (`../references/ggms-template/39-off-site-marketing.md`; the page itself: `../references/ggms-template/41-landing-pages-and-guides.md`). Counts only: never contact details or click IDs.

**Site:** <address> · **Campaign:** <name, lowercase with underscores> · **Date:** <date>

## Channel and targeting
| Item | Value |
|---|---|
| Channel | <Meta / Google / Microsoft Advertising> |
| Special ad category | <Housing (homes and rentals) / Employment (a careers ad)> |
| Targeting limits that apply | <from the platform's current policy page or Ads Manager, checked on <date>: for example no targeting by age, gender or ZIP code, and a minimum location radius on Meta> |
| Audience | <places and property only, never a protected characteristic> |

The limits change: check the platform's current options before proposing targeting. The ad and the page follow Fair Housing in full, whatever the platform allows.

## Landing page and form
- **Landing page:** `/lp/<name>/` · **Status:** <draft / published with approval>
- **`?area=` per ad group or ad set:** <values, or "none"> (the client or their ads manager sets it)
- **Form:** <`site` (by Offer) / `custom`, CRM form ID <id>> · **Follow-up label:** <must be Followed up>
- **Agent on the page:** <team member page name, or "none">

## Before ads point at the page
- [ ] Checklist Steps 1 and 2 are done: the page shows the business, brokerage and license.
- [ ] The page's form is **Followed up**.
- [ ] Tracking IDs are set, checked signed out in a private window, never by submitting a form.
- [ ] The domain is connected (ads on the temporary `*.site.ggms.com` address: `Pending verification`).
- [ ] GGMS has access to the ad accounts, or the client chose not to give it.
- [ ] The client has looked at **CRM Settings → Marketing → Tracking**.

## Ad text and compliance
Draft only: the client or their ads manager puts it in the ad. Sources: `../references/ggms-template/39-off-site-marketing.md` → "Compliance for every post", `../references/ggms-template/03-compliance.md`, `../references/ggms-template/37-listing-stories.md` → "Before a story goes live".

| Item | Draft |
|---|---|
| Headline | <in the client's voice> |
| Body | <in the client's voice> |
| Call to action | <for example "Get your home value"> |

**Matches the landing page** (`../references/ggms-template/41-landing-pages-and-guides.md`):
- Promise: <what the ad says the visitor gets, and the page's headline that says the same>
- Place: <the area named in the ad, and the page's `[Area]` or `?area=` value>
- Offer: <the ad's offer, and the page's Offer and form>

**Checks** (tick each, or note what's open):
- [ ] Brokerage name in the ad, and Equal Housing where the state's rules or the broker require it (`../references/ggms-template/03-compliance.md` → "Team advertising").
- [ ] Fair Housing wording: places and homes, never who an area suits (`../references/ggms-template/01-rules.md` → "Fair Housing and compliance").
- [ ] No rates, payments or other financing terms (`../references/ggms-template/03-compliance.md` → "Rates, payments and incentives").
- [ ] No "free to buyers" or other compensation wording (`../references/ggms-template/03-compliance.md` → "Commission and compensation wording").
- [ ] A listing in the ad is the client's own, with the seller's written OK; pre-market (Off market, Coming soon) also has the broker's OK (`../references/ggms-template/03-compliance.md` → "Listings not on the MLS"), or "no listing".
- [ ] Photos are the client's own or licensed for ads; edited or AI photos labelled (`../references/ggms-template/08-when-things-go-wrong.md` → "Photos and files"; `../references/ggms-template/03-compliance.md` → "Edited and AI images").

## Budget and stop rule
| Item | Value |
|---|---|
| Test budget | <amount the client sets, one channel and one landing page> |
| Test period | <start> to <end> (for example four weeks) |
| Cost-per-lead target | <the client's limit> |
| Stop rule (agreed up front) | <for example "pause and rethink if cost per lead stays above the limit after the test period, or leads don't match the ideal client"> |
| Who spends | The client. SI never spends |

No promised lead counts or results.

## Tracking and measuring
- **Tracking link** for posts and emails that promote the page: the client makes it with **Tracking link** in the WordPress toolbar: <name, or "none">. No `utm_content` on a link to a page with an Agent.
- **Measured by** (`../references/ggms-template/70-performance.md`): CRM leads from the page's form, GA4 `generate_lead` with `lead_source` `landing_page`, and the client's ad export for spend, each with its period. Cost per lead uses the CRM count for the same period.
- **Review date:** <end of the test period>

## Client decision
- **Approved by:** <name and role, as they stated it>
- **Date:** <date>
- The client launches the ads. SI never creates, launches or changes ads, and never spends.

## Test result
Fill at the review date. Measured as in `../references/ggms-template/70-performance.md` → "What to look for"; numbers from an export are labelled "from your export" (`../references/ggms-template/70-performance.md` → "Numbers the client pastes in").

| Item | Value |
|---|---|
| Period | <start> to <end> |
| Spend | <amount, from the client's own ad export for the period> |
| CRM leads | <count of leads from the page's form, same period> |
| Cost per lead | <spend ÷ CRM leads>, against the limit in "Budget and stop rule": <above / within> |
| Stop rule met? | <yes / no, and why> |
| Decision (the client's) | <keep / change (what) / pause> |
| Sources | <ad export file and date, CRM view and filter, GA4 report if used> |

Say when the numbers are small or modelled; no forecasts.
