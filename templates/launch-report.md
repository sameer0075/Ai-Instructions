# Launch report

The record of going live on the client's own domain, for a client with no old website. Fill it in as you follow `../references/ggms-template/14-launch.md`; a client moving from an old site follows `../references/ggms-template/35-site-migration.md` → "6. Launch day: switching the domain" and adds its redirect checks. Never put passwords, tokens or contact details in it.

**Site:** <domain> · **Template version:** <vX.Y.Z> · **Launch date:** <date> · **Approver:** <site admin signed in>

## Before-launch gate
| Item | Result |
|---|---|
| Checklist Steps 1 and 2 done (Your business; Broker, MLS and legal) | <Done / Not done: launch stops> |
| Checklist Steps 3 to 5 | <Done, or the open items listed> |
| Open items the client accepted | <each item, and the client's decision and date> |
| Sample content gone or in Draft (team, reviews, vendors, About, FAQ answers) | <Done / items left> |
| Every form has a follow-up workflow and was tested once | <Done / forms left> |
| Tracking IDs set, or a plan | <Done / plan> |
| GGMS addresses added to marketing accounts; GGMS delegate access at the registrar (suggested) | <Done / declined / not yet> |
| Launch day is a quiet day with someone available afterwards | <date> |

## Domain
| Item | Result |
|---|---|
| Domain connected (Manage domain wizard, by GGMS) | <date> |
| Email at the domain checked with GGMS before the switch | <Yes / No email at the domain> |
| The domain opens the site over `https` | <date checked> |

## Indexing
| Item | Result |
|---|---|
| Typed phrase | `TURN ON INDEXING` |
| Typed by | <name and role> |
| Date and time | <date> |
| Old value recorded in the undo log | <undo ID> |

## Checks after the switch
| Check | Result |
|---|---|
| `/sitemap_index.xml` opens signed out, and each sitemap it lists opens | <OK, or which returned "not found" and when it was reported to GGMS> |
| The account redirects read with `rank-math/get-redirections`: the template's account redirect (302: saved-searches → `/account/saved-searches/`); sites cloned from older template versions may also have 7 older ones (auth, sign-in, sign-up, verify-email, recover-password, change-password, dashboard). Each points at a full temporary address until the switch; whether the switch rewrites them is `Pending verification`. Never edit them | <on the domain / still on the temporary address and reported to GGMS on <date>> |
| Search Console connected and sitemap submitted (the client) | <date, or the client's planned date> |
| Bing Webmaster Tools (the client; can import from Search Console) | <date / not yet> |
| Business Profile website link set to the domain (the client) | <date / not yet> |
| Meta domain verification requested from GGMS, if Meta ads or a Pixel | <date / not needed> |

## Launch-day signed-out checks
- [ ] Home page and one community page show the client's own title and description, with no `[Area]`.
- [ ] Every page's footer shows the right brokerage, license line and MLS disclaimer; on a Team site, the brokerage name shows wherever the team name does.
- [ ] The Contact page shows the right name, phone, email and address.
- [ ] `/team/`, `/reviews/` and `/vendors/` show real content, or are hidden.
- [ ] Menu links open the right pages.
- [ ] Tracking works in a private window (signed-in visits count as internal), and the Checklist's **Data connections** row shows Google Analytics as added.
- [ ] The Checklist shows "Your site is live at <domain>" at the top.

## First-week follow-up
| Follow-up | Date |
|---|---|
| Read Search Console's indexing report, reason by reason | <date> |
| Read lead routing's Routing history and acceptance rate | <date> |
| Check GGMS accepted the access invites and Meta verification; status recorded in `buildout.connections` | <date> |
| Any address change on a published page since launch: its automatic 301 read and kept | <date, or "none"> |
| Start the After launch rows (blog author and categories) | <date> |
| First monthly review (about 30 days after launch) | <date> |

## Open items
<anything that failed or waits on someone, with who and when>
