# Listings on a page: GGMS CRM saved searches

Verified on the GGMS template: CRM screens and IDs 2026-11-21; `SS-` IDs and new `/search/` addresses working on the website 2026-11-30, and checked again 2026-12-01 (`SS-ZKT43T` on a draft community showed 12 Clearwater Beach listings, and "View all" carried the search's rules).

## How it works
A page shows homes for sale from a **saved search** built in the client's GGMS CRM. The search's **SS ID** (like `SS-3C5CER`) goes in the page's Saved search ID field; the page then shows that search's listings, and its "View all" link opens the full search. To change which homes show later, edit the saved search in the CRM, not the page. That edit is live at once on every page that uses the search and in any listing alert built on it: follow `04-approvals-and-live-saves.md` → "CRM changes that go live at once".

**Two kinds of ID work in the field.** A page set up since 2026-11-30 holds an `SS-` ID (from **Copy SS ID**). Older pages, including the template's sample communities and features, hold the search's 24-character `_id` (for example `6b051c55…`), which the website accepted before `SS-` IDs worked (verified 2026-11-21 on the Home page and sample communities). Both work; don't replace a working `_id` just because of its format. The CRM's screens don't show `_id`, so to find which search a page uses, compare the page's "View all" rules with each search's criteria, or ask GGMS. On a cloned site, a sample page's ID (either form) is the template's test-account search: treat it as not working for the client (`00-how-the-template-works.md`) and replace it like any sample ID. "Both work" above means both formats work for the client's own searches.

**"Unused" and "Referenced on" aren't reliable.** The CRM marks searches Unused (and "Not referenced on any page yet") even when published pages show them by `_id` (`SS-U5LZ7A`'s `_id` was on 8 published sample communities, 2026-11-21). Check a page's listings signed out before judging its search. Never delete, rename or "tidy up" a search because the CRM says Unused; check the site first.

Saved searches belong to the client's CRM account. They aren't copied when a site is cloned, so any template sample ID must be replaced with one from the client's CRM.

## Where saved search IDs go
| Page | Field (screen) | Field name |
|---|---|---|
| Community page | Listings tab → Saved search ID (needed before publishing: this or Search filters) | `community_saved_search_id` |
| Place, builder, school district, feature page | Saved search ID | `place_saved_search_id`, `builder_saved_search_id`, `district_saved_search_id`, `feature_saved_search_id` |
| Office page | Listings saved search ID | `office_saved_search_id` |
| Team member profile | Saved search ID (the agent's listings); Recently sold saved search ID | `team_saved_search_id`, `team_sold_saved_search_id` |
| Service page | Homes for sale → Saved search ID | `svc_saved_search_id` |
| Blog post | Homes on this post → Saved search ID | `post_saved_search_id` |
| Market report | Listings saved search ID | `mr_saved_search_id` |
| Home page | Site Settings → Home page → featured listings, and Tabs 2–4 | `home_listings_saved_search_id`, `home_listings_tab_N_saved_search_id` |
| Recently sold (site-wide) | Site Settings → Business → Sold homes → Saved search ID | `business_sold_saved_search_id` |
| Listing story ("Similar homes") | Listing story edit screen (no ability: `37-listing-stories.md`) | `ls_saved_search` |

Most of these also have a **Search filters** field (a website search address). Use **one or the other, not both**: when both are filled, the Search filters win. Prefer the saved search.

**Five listings sections show a fixed fallback instead of hiding.** On the template (2026-12-03), two Listings sections on the Home page, the About page's listings, the Market report template and the Office template hold a fixed collection from the template's test CRM account (homes with more than 4 bedrooms, tied to the test account's agent). When the field the section reads is empty, that collection shows instead of nothing. On a client site, open those pages signed out: homes in one of those sections while its field is empty (Home page → Listings; Business → Sold homes for About, `Pending verification`; the report's or office's own saved search ID) are the template's collection, not the client's. Fill the field with the client's own search; the widgets are template originals, so never edit them.

### Search filters (the website search address)
The fallback when no saved search is possible. Search on the client's own website with the page's filters, then copy the address from `/search/` onward.
- **Format (2026-11-30):** `/search/<place type>/<place>/filter/<key>=<value>,<key>=<value>,…`, for example `/search/city/clearwater/filter/min-beds=4,min-baths=2,property-category=residential,property-status=Coming%20Soon%2BActive`. The filters go in the path after `/filter/`, separated by commas.
- `?key=value` after the address is ignored: `/search/city/clearwater/?min-beds=4` shows every Clearwater home.
- GGMS moved the search from `/listings/` to `/search/` (2026-11-30). Old `/listings/…` addresses redirect, and pages saved with one still show the right homes. Either prefix works; the field help says `/search/`.
- Minimums include the number (`min-beds=4` includes 4-bedroom homes; fixed by GGMS, confirmed 2026-11-30).
- A new `/search/…` address works in a page's Search filters field (verified 2026-11-30: `/search/city/clearwater/filter/min-beds=4,min-baths=2,property-category=residential,property-status=Active` showed only matching homes). "View all" opens the same rules.
- Known GGMS issues (regression check 2026-11-30): garage "N+" means more than N; Home type Land ignores the type; sorting by lot size drops listings. Use a saved search for those. Lot size filters work again (acres).

## Ways to create a saved search
| Way | Who | Use it when |
|---|---|---|
| **CRM screens** (Listings → Search → Filters → Save search) | The client, or SI driving the client's signed-in CRM in the browser | Always the first choice |
| **Client builds it from SI's instructions** | The client, with the exact filters SI gives | SI has no CRM browser access |
| **GGMS CRM MCP** (when GGMS ships it) | SI, if its tools cover saved searches | Check its tool list; otherwise use the CRM screens |
| **GGMS CRM API** (agent token) | Scripts outside chat | Not for SI (CRM work is browser-only until the CRM MCP exists); it needs the agent's sign-in token, which must never go into chat |

A website visitor's own saved searches (made when they sign in on the site) belong to that visitor, not the agent, and can't be used on pages.

## Build a saved search in the CRM (client signed in, or SI in the client's browser)
1. In the CRM: **Listings** (house icon) → **Search**.
2. **Filters**: set at least **Standard Status** (for example Active, plus Coming Soon if wanted) and **Property Type** (for example Residential). An empty box applies no rule: an empty Standard Status includes sold and expired listings.
3. Add the location or other filters (recipes below). The count at the bottom updates.
4. **Show N listings**, check the map and cards.
5. **Save search**; give it a name that says what it shows (the suggested name leaves out the location).
6. In **Saved Searches**, use **Copy SS ID** and paste it into the page's field. A new search can take about 7 minutes to reach the website (seen 2026-11-24): until then the page shows the default listings feed, so wait and recheck signed out before changing anything.

Don't draw map areas for a search meant for the website: the website ignores drawn areas and shows the filters only. Use location filters (City / Town, Zip, Subdivision, MLS Area, County).

## Recipes
| Page | Filters |
|---|---|
| Community page | Standard Status is Active (and Coming Soon if wanted); Property Type is Residential; Subdivision is <name>, or City / Town, Zip or MLS Area. One saved search per community page |
| Agent's own listings (team profile) | Standard Status is Active, Active Under Contract, Coming Soon; List Agent Mls Id is the agent's full MLS ID |
| Agent's recently sold | Standard Status is Closed; Close Date in the last 6 or 12 months; Property Type is Residential; List Agent Mls Id |
| Office listings | Standard Status as above; List Office Mls Id is the office's ID |
| Homes on 1 acre or more | Standard Status is Active; Property Type is Residential; Property Sub Type is Single Family Residence; Lot Acres min 1; a location. Without the sub type, condos match (a condo's lot is the whole complex) |
| Waterfront | Has Waterfront Yes; optionally Water Body Name contains the water's name |
| New construction | New Construction Yes; Standard Status is Active, Coming Soon |
| Rentals | Property Type is Residential Lease; List Price is the monthly rent |
| Recently sold in an area | Standard Status is Closed; Close Date in the last 30 days; Property Type is Residential (without it, closed rentals mix in) |

Filter rules: values in one box are OR'd, different filters AND'd; min and max are inclusive ("Bedrooms min 3" includes 3). Text fields such as List Agent Mls Id match "contains", so use the full ID and check for other agents' listings.

**The agent's MLS ID and profile.** The template has no MLS ID field. Ask the agent for their full MLS agent ID (from their MLS account or the office roster), then check it in the CRM: a List Agent Mls Id search should return only their listings. To find "my profile", ask which Team member page is theirs (Team, `/team/<name>/`); don't guess from the signed-in user. A published profile is a live change (`04-approvals-and-live-saves.md` → "Changing a post that's already published").

## Check it, then flag it
After pasting the ID, open the page signed out (or its preview) and check: the count is plausible, and the sample listings match the place, status and type. Open "View all" to see the full search. The search page then rewrites its address without the city (seen 2026-12-03): reloading, sharing or bookmarking that address shows the whole market, so never copy it into a field, menu or ad (`27-site-and-crm-map.md` → "Before trusting the CRM").

Community and school district pages have a **Listings check** field (Not checked, Checked, Needs review, Needs setup) and a **Listings check note**:
- **Checked:** count plausible, samples match. Say what was checked in the note's place in your report.
- **Needs review:** 0 listings, far more than the place could hold, several samples outside the place, a guessed value (subdivision spelling), or the rules shown by "View all" differ from what was intended. Write in the note what's wrong, which search (name and SS ID), its filters, and what to do, ending "then set Listings check to Checked". A new page with Needs review stays a draft.
- **Needs setup:** no search could be built (no CRM access, no filter can express the area). Leave the ID empty and write the CRM filter settings in the note.
Never unpublish a published page because of a flag; tell the client.

## Edit an existing saved search
1. List where it's used first ("Where a search is used", below) and show the client which pages and alerts will change.
2. In **Listings → Saved Searches**, open the row with **View in Search**. Older searches can open without their rules: one stored as "Bedrooms>4" opened in View in Search and Edit with no bedroom filter, and saving it would likely overwrite the stored rule (seen in a GGMS test account, 2026-12-03). If the filters shown don't match the search's name or card count, don't save it: build a new search and move the pages to it.
3. Change the filters, keeping Standard Status and Property Type set; check the count, map and cards.
4. Save it. Whether this updates the same search (same `SS-` ID) or makes a new one is `Pending verification`: read the `SS-` ID after saving. If it's new, the pages still show the old search until each page's field gets the new ID (a live save per page), and alerts stay on the old one; don't delete the old search until nothing uses it.
5. Check each page that uses it signed out.

## Where a search is used
Before editing or retiring a search, list its uses:
1. **Pages:** every field in the table under "Where saved search IDs go", including Home page → Listings tabs (`home_listings_saved_search_id` and Tabs 2–4) and Office pages (`office_saved_search_id`). Read the post lists signed in (`02-connections.md` → Pathways) with the saved search fields for each type: `community` (`community_saved_search_id`), places, features, builders, school districts (term fields), `team_member` (`team_saved_search_id`, `team_sold_saved_search_id`), `market_report` (`mr_saved_search_id`), `service` (`svc_saved_search_id`), posts (`post_saved_search_id`), `listing_story` (`ls_saved_search`). Match both the `SS-` ID and the 24-character `_id`. The CRM's Saved Searches list shows only the `SS-` ID (seen 2026-12-01), so a page holding an `_id` can't be matched by ID from the list. Match it by its results instead: open the page's "View all" link and the CRM row's **View in Search**, and compare the filters (area, status, types, price). If two searches could match, or the filters differ, say the link is unproven and ask GGMS support which search the `_id` belongs to. Never assume an `_id` page is unaffected.
2. **Listing alerts:** the saved search's row or the contact's Listing Alerts tab shows alerts on it (screen names `Pending verification`).
3. **Workflows:** Automation steps that apply a listing alert from it.
Show the list to the client before any change.

**Reading the list safely:** each saved search row has a one-click **Delete saved search** button next to the read buttons (2026-12-01). Use View in Search and the row's details only; never click Delete outside a typed-confirmation deletion (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities"). The row shows a second count beside the listing count (probably listing alerts: `Pending verification`); don't report it as alerts until confirmed.

## City searches include similar names
A city search matches every city whose name contains the word: a "Clearwater" search also returns Clearwater Beach (website `/search/city/…` addresses, seen 2026-11-26). The CRM's City / Town filter did the same in a GGMS test account (2026-12-03: a Clearwater search returned a Clearwater Beach listing), and its city list has entries that differ only by capitals. For a page that must show one city only, check the listings' cities in the preview and narrow the search (a ZIP code list or the MLS area) if others appear.

## If there's no CRM access
Give the client the exact filters (screen labels, is or is not, values) from the recipes, ask them to save the search and paste back the SS ID, then fill the field and check the page.

## Don't
- Don't put a CRM Collection's ID in a Saved search ID field: only saved searches have an SS- ID.
- Don't recommend or set up CRM Areas: they're legacy and going away.
- Don't invent or reuse an ID from another site, including the template's samples.
- Don't fill both Saved search ID and Search filters.
- **Before deleting saved searches, offer a softer step first:** for searches with no listing alerts, and with the client's OK, rename the candidates with a "To delete – " prefix (alert emails may show a search's name to leads: `Pending verification`, so never rename one an alert uses) (a CRM change, recorded in the undo log), wait a week or so for anyone who still uses them to speak up, then delete only the ones nobody needs.
- Delete a saved search only with a typed confirmation typed by the CRM account Owner (`01-rules.md` → "Who approves"), after showing where it's used (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities"); a search still used on a page or alert isn't deleted until the client moves those first. Don't rename one without asking: listing alerts may use it. The CRM's "Unused" label is unreliable (it misses pages using the 24-character `_id`).
