# Buildout strategy: ideal client, service area, community levels and what to build next

Use this before building pages, and again every month or so after launch. It turns what the client wants (their ideal clients and area) into a plan of pages, in order. It changes nothing by itself: every page it proposes is built as a draft with the client's approval (`01-rules.md`).

## 1. Ideal client and service area (save in the client profile)
GGMS's onboarding asks the same: where the ideal client wants to live, their price range and why they're moving, plus three neighborhoods and five questions buyers always ask. In the first session ask only the five profile questions (`05-first-session.md`); ask the rest of this table as each step needs it. Ask:
| Ask | Why | Fair Housing note |
|---|---|---|
| Who they help most: first-time buyers, move-up buyers, sellers, relocation, investors, luxury, new construction, condos, waterfront, land, rentals | Decides services, collections, guides and the Home page | Describe clients by **need, property and transaction**, never by family status, age, religion, race, national origin, sex or disability |
| Price ranges they work in | Collections and market reports by price band | — |
| Where: counties, cities, neighborhoods, subdivisions, buildings, ZIP codes they actually sell in; their "farm" area | Community pages, in levels (below) | Only areas they can speak to with first-hand knowledge |
| Why their clients move (jobs, schools, retirement, water, space, cost) | Places ("homes near"), guides, FAQs | Write about the place and the homes, not who the place suits |
| Their specialties and credentials | Services, team bios | Facts only, as the client gives them |
| Business type and team (solo, team, brokerage, multi-office) | Pages that show, routing, agent pages | — |
| Goals for the next 90 days (more seller leads, a new area, recruiting) | Order of work | — |

Save the answers in the profile's `buildout` section (`ideal_clients`, `service_area`, `specialties`, `goals`) after the client approves them.

## 2. Community levels: build the area top-down, then deepen where the clients are
The template's community page types, from widest to narrowest:
| Level | When to make it | URL |
|---|---|---|
| **County** | Only when the client works in more than one county (one county: skip it; City pages start the breadcrumb) | `/communities/<county>-county/` |
| **City** | Every city or town in the service area where they sell (including unincorporated places people search by name) | `/communities/<city>/` |
| **Neighborhood** | Named areas inside a city that buyers search for | `/communities/<city>/<name>/` |
| **Subdivision** | Named developments, especially with HOA, amenities or new construction | same |
| **Building** | Condo or apartment buildings with regular sales | same |
| **ZIP code** | When buyers search by ZIP, or a ZIP crosses neighborhoods | `/communities/<zip>/` |
| **Collection** | A niche the ideal client wants, chosen by the client (not homes picked one by one): "Condos in Dunedin" (an area-wide feature such as waterfront is a feature page, `31-your-areas.md`; a Collection is for a niche inside one place, such as "Waterfront homes in Clearwater"), "Homes under $400,000". One saved search covers it (`81-glossary.md`) | `/communities/<city>/<name>/` |

For schools, walking and lifestyle facts, follow `../../shared/neighborhood-lifestyle-intelligence.md` (never infer school assignments or scores). For market numbers, `../../shared/realtor-research-intelligence.md` and the client's MLS data.

Alongside the pages, the community taxonomies add site-wide hubs: **Features** (waterfront, golf, boating, no HOA…), **Places** (hospitals, beaches, universities, employers: "homes near"), **School districts** (district name and official links only), **Builders** (new construction), **Regions** and **Lists**. Tag each community page with the ones that apply; the hub pages fill themselves.

**Order:** 1) City pages for the core cities; 2) the client's three best neighborhoods or subdivisions; 3) Collections for each ideal-client niche in the core city; 4) Places that drive moves (main employers, hospitals, beaches, universities); 5) the rest of the service area, a few pages a week; 6) County pages only for multi-county work. Quality over count: one complete page (summary, facts, FAQ for that page, saved search checked, photos) beats five thin ones.

**Area pages are community pages.** The CRM's Areas (Featured Areas, Areas Page) are legacy and going away: never suggest them.

**One page per search:** before proposing a page, check one doesn't already exist for the same place or niche (including Feature, Place and Collection pages). Two pages for the same search compete with each other. Also compare the saved search IDs already on published pages: two pages with the same ID (for example a feature page and a neighborhood) show the same homes. Flag it, and give the page that doesn't match that search its own.

## 3. Gap check: what's missing for this client
Compare the site with the profile and propose what's missing, with the reason:
| Content | Gap when | Propose |
|---|---|---|
| Community pages | A service-area city, or a neighborhood the client named, has no page; a niche from the profile has no Collection or Feature | The page, at the right level, with its saved search (`20-crm-saved-searches.md`) |
| Places | A move driver from the profile (employer, hospital, base, university, beach) isn't a Place linked to nearby communities | The Place, with its kind and coordinates |
| Services | The client does work that has no service page (relocation, luxury, new construction, property management, investors, home valuation) | A service page per real service |
| Team | Agents on the team without a team member page, or with sample details | Team member pages; agent subdomains for teams (`22-crm-lead-routing.md`) |
| Vendors | No lender, title, inspector or insurance vendor the client recommends | Vendor pages, with RESPA disclosure answers |
| Reviews | Fewer than about 5 real reviews showing | Ask for real reviews; import word for word |
| Market reports | Core cities without a recent report | A monthly or quarterly report per core city, from MLS data with dates and sources |
| Guides | No buyer, seller or relocation guide for the area | Guides the client can stand behind (their PDF) |
| Blog | Common questions from the profile and Search Console with no answer on the site | Posts that answer them, linked to the matching community pages |
| Careers | A team or brokerage that's hiring, with Join our team unused | Open positions |
| Landing pages | Ads or mailers running without a matching `/lp/` page | One landing page per campaign |
| Offices | A multi-office brokerage without office pages | Office pages |
| Forms and follow-up | Any form missing, broken or without a workflow | See `21-crm-forms.md` |

Use data where it exists (`70-performance.md`): Search Console searches with impressions but no matching page, and community pages with traffic but no leads, are the strongest reasons to build or fix something.

## 4. The plan you give the client
Write it in the buildout plan (`../../templates/buildout-plan.md`). For each proposed item: what it is, why (profile or data), the level or type, effort (small, medium, large), what's needed from the client (photos, facts, reviews, approval), and order. Group it into the next 2 weeks, next 30 days and later. Build one item at a time as a draft; publish with the client's approval; then re-check the gap list.

## Done when
- The client approved the plan, and its ideal clients, service area and goals are saved in the profile's `buildout` section.
- Each planned item has a level or type, a reason, what's needed from the client, and an order.

## Don't
- Don't create pages for areas the client doesn't serve, or many near-identical pages to "cover" a region.
- Don't describe who an area suits, or target ideal clients by protected characteristics.
- Don't invent facts, prices, statistics, reviews or first-hand experience to fill a page.
