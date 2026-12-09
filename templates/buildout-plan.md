# Buildout plan

The plan of what to build next, from `../references/ggms-template/60-buildout-strategy.md` → "4. The plan you give the client". The plan changes nothing by itself: build one item at a time as a draft, publish with the client's approval, then re-check the gap list ("3. Gap check: what's missing for this client"). Refresh it every month or so after launch.

**Site:** <address> · **Date:** <date> · **Based on:** <profile answers, gap check, and any data with its source and period>

## Inputs
- **Ideal clients:** <by need, property and transaction, never by family status, age, religion, race, national origin, sex or disability>
- **Service area:** <counties, cities, neighborhoods, ZIP codes the client sells in>
- **Goals for the next 90 days:** <from the client>
- **Data used:** <for example "Search Console, last 28 days: searches with impressions and no matching page", or "none yet">

## The plan
Level or type: County, City, Neighborhood, Subdivision, Building, ZIP code, Collection, Place, Feature, or another content type (service, team member, vendor, review, market report, guide, blog post, career, landing page, office, form and follow-up).

### Next 2 weeks
| Order | Item | Why (profile or data) | Level or type | Effort (S/M/L) | Needed from the client |
|---|---|---|---|---|---|
| 1 | | | | | |

### Next 30 days
| Order | Item | Why (profile or data) | Level or type | Effort (S/M/L) | Needed from the client |
|---|---|---|---|---|---|
| | | | | | |

### Later
| Order | Item | Why (profile or data) | Level or type | Effort (S/M/L) | Needed from the client |
|---|---|---|---|---|---|
| | | | | | |

"Needed from the client" is specific: photos they own or license, facts, reviews, a saved search or approval to build one, and approval of the draft.

## Checks before the client sees it
- [ ] One page per search: no item repeats an existing page, feature, place or collection, or reuses a saved search ID that's already on a published page.
- [ ] Every area is one the client serves and can speak to first-hand; no near-identical pages to "cover" a region.
- [ ] No item describes who an area suits.
- [ ] Each item has a level or type, a reason, what's needed and an order.

## Approval
- **Approved by:** <name and role, as stated> · **Date:** <date>
- **Saved to the profile's `buildout`:** `ideal_clients`, `service_area`, `specialties`, `goals` on <date>. The profile has no key for the plan itself (`Pending verification`): keep this file with the session reports.
- **Declined items:** <item and the client's reason; hints the client asked to skip go in `buildout.declined_hints`>
