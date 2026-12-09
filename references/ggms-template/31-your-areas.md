# Checklist step "Your areas": community pages, places, school districts, schools, builders and features

Field and ability names verified on the GGMS template (v1.59.0), 2026-12-01, against a live ACF export and the WordPress MCP ability list.

**First, always:** changing a published page's address (its slug, its parent or its Located in) makes Rank Math add a 301 by itself. After the change, read the redirections (`rank-math/get-redirections`); before launch, offer to move that 301 to the redirect trash (an old sample address has no visitors); after launch, keep it (`35-site-migration.md`, `04-approvals-and-live-saves.md` → "Changing a published post's address makes a redirect by itself"). Testers miss this often.

## Goal
Replace the sample communities with the client's area pages, tagged with the shared lists (places, school districts, schools, builders, features, regions) so the hub pages fill themselves. Choose which pages to build, and in what order, with `60-buildout-strategy.md`. Listings: `20-crm-saved-searches.md`.

## What the Checklist checks
| Row | Done when |
|---|---|
| Community pages | No published community has demo content or a sample name, and each has a saved search ID or search filters. A site can launch with none |
| Listings checks | No community or school district is Needs review or Needs setup, and every published page with a search is Checked |
| School districts | Each district in use is the client's, with its name, summary and official website (boundary lookup expected) |
| Schools | No ratings, rankings, test scores or "best"; each has an MLS school name or search, a zone lookup and a tagged community |
| Builders | Each builder in use has its own name, summary and logo |
| Feature pages | Each feature in use has a summary without sample text (starter text can launch) |

## Ask the client
| Fact | Notes |
|---|---|
| Areas by level | Counties, cities, neighborhoods, subdivisions, buildings, ZIP codes, collections |
| Notes per area | Homes, prices with an "as of" date, HOA, getting around. Agent insight in the agent's words |
| Saved search per page | Or approval to build one |
| Photos | Own or licensed (`08-when-things-go-wrong.md` → "Photos and files") |
| Landmarks buyers move for | Beaches, hospitals, employers, airports |
| Districts and schools | Official names; each school's MLS school name from the site search suggestion |
| Builders | Official name and logo, only for new construction they sell |

## Where it lives
Community pages are posts, created as drafts. Everything else here is a taxonomy term, live at once on save (`04-approvals-and-live-saves.md` → "Saves that go live at once").
| Screen → tab | Field (label on screen) | Field name |
|---|---|---|
| Communities → Basics | Community type (required), Located in, City page, ZIP code, Communities included, Region, Lists | `community_type`, `community_located_in`, `community_area`, `community_zip`, `community_collection_members`, `community_regions`, `community_lists` |
| Communities → Overview | Page summary (required), Card description, Highlights 1–5, Features, Agent insight | `community_summary`, `community_short_description`, `community_highlight_N`, `community_features`, `community_agent_insight` |
| Communities → Listings | Saved search ID, Search filters, MLS subdivision names | `community_saved_search_id`, `community_search_params`, `community_mls_subdivisions` |
| Communities → New construction | New construction, Builders | `community_new_construction`, `community_builders` |
| Communities → Living here | Nearby places (up to 8) | `community_places` |
| Communities → Good to know | Flood map link, Evacuation zone lookup link, School districts | `community_flood_link`, `community_evacuation_link`, `community_school_districts` |
| Communities → FAQ | Question and Answer 1–8 | `community_faq_N_q`, `community_faq_N_a` |
| Communities → Photos and video | Video link, title, date, summary (feed the page's VideoObject schema; ZIP code and Collection templates show no video) | `community_video_url`, `community_video_title`, `community_video_date`, `community_video_summary` (on the "Photos and video" tab; checked 2026-12-02). Only the client's own or licensed videos, or a YouTube video its owner allows embedding |
| Communities → Advanced (All fields) | Listings check, Listings check note, Fact sources | `community_listings_check`, `community_listings_check_note`, `community_sources` |
| Communities → Places | Kind of place, Address, Latitude, Longitude, Intro, Summary, Saved search ID, FAQ 1–4 | `place_kind`, `place_address`, `place_lat`, `place_lng`, `place_intro`, `place_summary`, `place_saved_search_id`, `place_faq_N_q` / `_a` |
| Communities → School districts | School level, MLS school name, Official website, Boundary lookup, Summary, Listings check, FAQ 1–4 | `district_level`, `district_mls_school_name`, `district_website`, `district_boundary_link`, `district_summary`, `district_listings_check`, `district_faq_N_q` / `_a` |
| Communities → Builders | Logo, Builder website, Summary, Warranty, Saved search ID, FAQ 1–4 | `builder_logo`, `builder_website`, `builder_summary`, `builder_warranty`, `builder_saved_search_id`, `builder_faq_N_q` / `_a` |
| Communities → Features | Intro, Summary, Saved search ID, Icon, FAQ 1–4 | `feature_intro`, `feature_summary`, `feature_saved_search_id`, `feature_icon`, `feature_faq_N_q` / `_a` |
| Communities → Cities, Regions, Lists | Name only; Lists holds Featured | — |

URLs: `/communities/<city>/<name>/` (City, County and ZIP code pages at `/communities/<name>/`), `/homes-near/<place>/`, `/school-districts/<district>/<school>/`, `/builders/<name>/`, `/community-features/<name>/`. Cities and regions have no page.

Abilities confirmed: `acf/create-community`, `acf/update-community`, `acf/view-community`, `acf/create-community-place`, `acf/update-community-school-district`. Each taxonomy has a create and an update ability: `acf/create-community-builder`, `-feature`, `-school-district`, `-area` (cities), `-region`, `-list`, `-type`, and the matching `acf/update-…`. Read each ability's description before writing.

## Fill
1. List existing communities and terms. Reuse a term; never create a duplicate. One page per search: no page that repeats a feature, place or collection page.
2. Check the city's City page term and City community page exist before its neighborhoods. Create a missing term only with approval.
3. Create each page as a draft with `acf/create-community`, Community type first; it decides which fields apply.
   - County: only for multi-county clients. Then set each City page's Located in to its County page, and give every page in that county the county's Region. With one county, leave Located in blank on City pages.
   - City page term: a City uses its own; pages inside a city use the city's; a ZIP code only if it lies in one city. Located in: the page it sits in.
   - Located in and Parent build the URL and breadcrumb (Home › Communities › County › City › page). The edit screen fills Parent; an ability save doesn't, so send `parent` (the City page for pages inside a city; none for City, County or ZIP code) and `excerpt` = Card description. Whether the ability takes them: `Pending verification`.
   - Collection: fill Communities included (`community_collection_members`) with at least two community pages; the readiness check needs them. The field help says the members will show on the page once the GGMS communities plugin adds it, so tell the client the list doesn't show yet but groups the collection for later.
   - Set the slug before the first publish: the place name in lowercase with hyphens; a ZIP code page uses the 5-digit number. Changing the slug or Located in of a published page (often a sample inside `/communities/clearwater/`, at `city-name/…` on clones made before 2026-12-01) changes its live address: a live change (`04-approvals-and-live-saves.md` → "Changing a post that's already published"). Rank Math adds a 301 by itself: follow "First, always" at the top of this file.
4. Write the summary (40–60 words, answer first), card description (160 characters or fewer) and main text (500–800 words for County and City, 300–500 otherwise), with sources in Fact sources.
5. FAQ: County and City 6–8, Neighborhood 5–6, others 4–5, written for this page only (`01-rules.md` → "Writing"). Term pages: 3–4.
6. Add the saved search ID (Subdivision and Building: also MLS subdivision names). Each page gets its own search: never a sample's ID or one already on another published page (`60-buildout-strategy.md` → "2. Community levels: build the area top-down, then deepen where the clients are", "One page per search"). Preview, then set Listings check: Checked only with evidence; otherwise Needs review or Needs setup with a note.
7. On every `acf/update-community`, resend `community_type`, `community_summary` and `community_area` (when set). An empty `community_area` clears it.
8. Places: only when 2 or more communities are near. Fill kind, address, latitude and longitude (for distances), intro, summary and 3–4 FAQs. Never schools or places of worship. Tag communities under Nearby places.
9. School districts: official website and boundary lookup, facts only. Fill the district's MLS school name only if the MLS has a district-level value; without one the district page shows no listings (the template's Pinellas County Schools has none, 2026-12-01). Whether an MLS offers a district value is `Pending verification` per MLS: tell the client the page will show district facts and the school pages will carry the listings.
   - **Sample terms:** every clone ships with `[School District Name]` and its child `[School Name]`. They're in no community and the Checklist only checks districts in use, but their pages still exist. Rename one to the client's real district or school (a live term save, values shown first), or leave them. On current template versions the Checklist treats a district as a sample only when its name has square brackets, so a real district (including Pinellas County Schools, the template's dummy example, which the pre-production strip-out removes) passes once it has its own summary and official links. On sites on older template versions the row named Pinellas County Schools as the sample district by name: confirm its details with the client and tell them the row may still show until the site is updated. Term deletes are permanent, with no Trash: delete one only with a typed confirmation (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities"), after checking no community uses it.
   - **"Schools near X":** say the difference plainly: "A school close to a home isn't always the one it's zoned for. Each school page links to the district's official school-zone lookup, so you can check an address." Never rate, rank or call a school "best", and never copy ratings from GreatSchools or similar sites (their terms forbid it and it breaks the no-ratings rule). Schools: add in the screen under the district with Level, District and MLS school name; the screen builds the search and hidden fields. An ability save must send those fields itself (school pages record): `Pending verification` for SI. Tag at least one community per school.
10. Builders: official name, logo, website and warranty as the builder states them. Tag communities on New construction.
11. Features: add local detail to starter text. Add a feature only when several communities share it.
12. Lists → Featured shows a community on Home (first 4 by page order), the Communities page and the footer.

## Page count and quality
- **Build pages people search for, each with something of its own:** its own saved search with listings, its own facts and local detail, its own FAQ. A page per ZIP code, building or street with the same words and no listings of its own is scaled, low-value content under Google's spam policies and can hurt the whole site.
- Propose the next pages from the gap check (`60-buildout-strategy.md`). Build and review them in groups the client can review well (often about 10 pages), for quality and pace, not to stay under a count: build them as drafts, have the client review each, and publish with approval. Groups that serve one goal count together: more than 10 in total takes the typed phrase with the total (`07-typed-confirmation.md` → "Batches that serve one goal count together"). Pace with `../../shared/efficiency.md`.

## Hubs and pages with pages inside them
- **Template structure:** the Communities page (`/communities/`, page 26021 on the template) and the community address base `/communities/` are linked from every community page's breadcrumb, the menus and the Featured list. Renaming their address or setting the Communities hub to Draft is a change request, not a live save. Other hubs' addresses (`/services/`, `/team/`, `/reviews/`, `/blog/`, `/market-reports/`, `/guides/`, `/careers/`, `/vendors/`) are template structure too: never rename them. Hiding one of those hubs (setting it to Draft) is a normal live save with its menu and footer links removed first, as `30-replace-samples.md` does for Meet the Team and Preferred Vendors.
- **Menu items are custom links** (seen 2026-12-01): they don't follow a page's rename or status, so check the menus after any address or status change.
- **Repurposing a page that has pages inside it** (for example turning the sample Clearwater into Tampa): list its children first. They move to the new address with it (their addresses include the parent's), each move may make its own automatic redirect (`Pending verification`; read the redirects after), and their titles, words and Located in still describe the old place. For each child: rewrite it for the new place, move it under the right parent, or set it to Draft, with the client's OK, before or with the parent change.

## Choosing the page for a search
- **One listings section per community page.** Its Listings type (For sale, For rent, Recently sold) sets the heading; the page's saved search or Search filters must match it. A community page doesn't get a second section: for sold homes in the same area, the client chooses which the page shows, or a separate page.
- **A feature across the area** ("waterfront homes", "golf", "55+"): a feature page. A feature inside one place ("Waterfront homes in Clearwater", like the template's sample) is a Collection under that place (`60-buildout-strategy.md`). For the area-wide case, keep the community page's own area search, and use a feature page (`/community-features/<feature>/`) with its own saved search; tag the communities with the feature. Don't swap an area page's search for a feature search.
- **Listings check on a published page** (setting Checked or adding a note) is a live change: show it and get approval for that page (`04-approvals-and-live-saves.md` → "Changing a post that's already published"). On drafts, set it as you build.

## Done when
The six rows show done, new pages are drafts awaiting approval (`04-approvals-and-live-saves.md` → "Publishing with approval"), and each published page's listings match its area.

## Don't
- Don't publish a page without a search or with Listings check at Needs review or Needs setup.
- Don't rate schools or say who an area suits.
- Don't add schema in Rank Math; the plugin outputs it.
- Don't reuse the template's sample searches, videos or photos, or suggest CRM Areas.
- Don't edit community templates, hub strips or taxonomy structure. Look changes: settings first, then a fork (`40-extending.md` → section 5).
