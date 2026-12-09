# Site migration: moving a client's old website into the template

Not a Checklist step. Field and ability names come from `10-business.md`, `30-replace-samples.md`, `31-your-areas.md` and `33-after-launch-and-blog.md`; Rank Math abilities and redirect rules verified on the GGMS template, 2026-12-01. Domain switch and old-host redirects (2026-12-02), not yet rehearsed end to end.

## At a glance
1. **Permission:** the client owns the old content and gives its address; read politely, on an approved list of pages.
2. **Search Console first** (if they have it): which old pages bring visitors, so those keep their traffic.
3. **Inventory and map:** each old page → its template home (a community, a service, a post) or "leave behind".
4. **Fill and build:** facts the client confirms, written fresh; drafts first.
5. **Redirects:** a 301 for each old address that had traffic or links; staged before launch day.
6. **Launch day:** switch the domain only after redirects and email are checked; keep the old host until the checks pass.
7. **After:** read the 404 log weekly for a month.

## Goal
With the client's permission, read their old website, decide what matters, fill the template from it, and keep its search traffic and links working with 301 redirects. The old site is a source of facts and files the client confirms, not text to copy across.

## Permission and scope
Before reading anything:
1. The client confirms they own the old site's content, or have the right to reuse it.
2. The client gives the old site's address, or its sitemap address.
3. Read it read-only and politely (`../../shared/efficiency.md`): the sitemap first, then only the pages on the approved list, 1 to 2 seconds apart, in batches of 3 to 6. Set a page budget (for example 30 pages) and tell the client. Never crawl the old site wholesale, never sign in to it, and never fill or submit its forms.

## Ask the client
| Fact | Notes |
|---|---|
| Old site address and sitemap | Usually `/sitemap.xml` or `/sitemap_index.xml` |
| Same domain or a new one | Decides where redirects live (see "301 redirects") |
| Traffic data | The old site's Search Console property (section 0), or its own analytics export |
| Photo and review rights | Which photos they own or license; each review's permission and source |

## 0. Search Console triage (recommended)
Do this before the inventory whenever the old site has a Search Console property with data. It shows which old pages actually earn search traffic and links, so the migration moves what matters and leaves the rest behind instead of rebuilding everything. Skip it only when there's no property and no analytics; then the inventory ranks by business value alone, and say so.

**Getting the data** (the old site's property, not this site's: before the switch, Rank Math here can't see it):
- The client's own Search Console connector in their AI product, if they have one, read-only; or
- Exports the client makes and shares, over the last 12 months (16 if they can, to catch seasonal pages): Performance → Pages, Performance → Queries, Links → Top linked pages (external), and Indexing → Pages (why pages aren't indexed).
- The client signs in themselves; SI never asks for their Google password. Keep the exports in the client's own files, and put only the triage table in the session report.

**Sort every old page into one group:**
| Group | What puts a page here | Plan |
|---|---|---|
| **Keep** | Among the pages that together bring about 90% of the site's search clicks, or has external links, or ranks on page one for a search the client wants | A new home and a one-to-one 301 |
| **Condense** | Several old pages that compete for the same searches (same queries in the Pages and Queries exports), or thin pages on one topic | One stronger new page; every old page 301s to it (posts already live on the new site follow the same rule: `33-after-launch-and-blog.md` → "Competing posts") |
| **Rewrite** | Many impressions but few clicks, or positions about 8 to 20 for a search the client wants | Move it, rewritten with this template's page (better title, description, facts, FAQ); a 301 |
| **Leave behind** | No clicks and no external links in the period, or already excluded from Google's index (Indexing → Pages), or old listing, tag, archive and expired event pages | Not rebuilt. With no links, let it 404; with links, 301 it to the closest page |
The 90% line is a starting point, not a rule: a small site may keep everything with any clicks, and a page the client needs for business (a service they sell) stays even without traffic.

**Also take from the data:**
- The searches that bring clicks become the targets for the new pages' titles, descriptions and community pages (`12-get-found.md`, `31-your-areas.md`), in the client's words.
- Brand searches (the business or agent's name) show how much traffic is name-driven; those visitors land on the home page and the About and team pages, so those must be ready at launch.
- Pages with Fair Housing problems (`01-rules.md`) are rewritten even when they rank: a ranking never justifies keeping the wording.
- A baseline for after launch: clicks, impressions and the top 20 pages and searches for the last 28 days, to compare with in the weekly 404 checks and the monthly review (`70-performance.md`). Expect a dip for a few weeks after a move; a lasting drop on a Keep page means a broken redirect or a missing page.

Show the triage table (old address, clicks, impressions, external links, group, new home) and a one-line summary (for example "Keep 18, condense 9 into 3, rewrite 6, leave behind 140"). It becomes the inventory below; the client approves the groups before anything is built.

## 1. Inventory
List the old pages from the sitemap (with the triage groups from section 0, when you have them) and rank them:
1. **Pages with traffic or links:** the Keep, Condense and Rewrite groups from section 0, or the analytics export's top pages. These need a home and a redirect.
2. **Business facts and people:** contact details, logo, About, agent bios and headshots, reviews.
3. **Content:** area pages, blog posts, guides.

Show the list as a table (old address, what it is, traffic or links, proposed action: move, rewrite, leave behind), kept in the migration map (`../../templates/migration-map.md`). Build nothing until the client approves the table.

## 2. Map old to new
| Old content | Template place | Notes |
|---|---|---|
| Contact details, social links, service area | Site Settings → Business (`10-business.md`) | Live at once |
| Logo, business name, tagline | Website → Branding (`10-business.md`) | Live at once |
| About | Home page → About and the About page fields (`30-replace-samples.md`) | Numbers only with a source |
| Agent bios and headshots | Team members (`acf/create-team-member`, `acf/update-team-member`) | Bio from the agent; headshot only if owned |
| Testimonials | Testimonials (`acf/create-testimonial`) | Word for word, with `testimonial_permission` and the real `testimonial_source` |
| Area and neighborhood pages | Community pages by Community type (`31-your-areas.md`) | Rewritten, not copied |
| Blog posts | Posts with categories and related communities (`33-after-launch-and-blog.md`) | Market figures go in a Market report |
| Listings, IDX and property pages | GGMS IDX search and community pages | Never copy listing data or photos |
| Legal pages, brokerage, license, MLS wording | Compliance and legal pages (`11-broker-mls.md`) | Only from the client's lawyer or broker, never the old site |
| Anything with no home | An existing feature first, then a `client_` addition, or leave it behind (`40-extending.md`) | Ask the client |

## 3. Auto-fill with confirmation
SI may propose these from the approved pages; the client confirms each before it's saved:
| Item | Confirm |
|---|---|
| Logo files | The client confirms it's the current logo and gives a white version if they have one |
| Headshots | The person in the photo, and that the client owns or licenses it |
| Bios | The agent reads and approves the text; SI may tidy it, not add to it |
| Review text | Word for word, the reviewer's name as they allow it, date, source and permission |
| Phone, email, address | Still current; text number only if it receives texts |
| Areas served | Matches the service area and the pages the client wants |
| Social and review links | Each link opens the client's own profile |
| Awards | Real, current, with a link where people can check them (`01-rules.md` → "Truth") |

Rules for everything moved:
- Photos only if the client owns or licenses them. Upload them by URL, at most 5 at a time, with alt text (`08-when-things-go-wrong.md` → "Photos and files").
- Rewrite thin or duplicate copy instead of copying it word for word, especially while the old site stays live on its own domain: two live copies of the same text compete in search.
- Apply Fair Housing to everything moved. Old copy often says who an area suits ("family-friendly", "safe"): rewrite it to describe places. Schools: district name and official link only.
- FAQs follow `01-rules.md` → "Writing": written for each page, never carried over as a block.

## 4. Build
Build through the usual routes and approvals (`01-rules.md`):
- New posts (communities, team members, testimonials, blog posts) as drafts; publish with approval.
- Site Settings screens and taxonomy terms are live saves: follow `04-approvals-and-live-saves.md` → "Saves that go live at once", one screen per save with all its approved changes.
- Work in batches (`../../shared/efficiency.md`): one content type at a time, one save per screen, media 5 at a time. Stop on a 429.

## 5. 301 redirects
Build a redirect map (old address → new address) for every old page with traffic or links, in the migration map (`../../templates/migration-map.md`). The client approves it as a table.

**Where they go** (decide this in the inventory, from "Same domain or a new one"):
- **Same domain** (the client's domain moves from the old site to this one): the redirects go in Rank Math on this site, staged before the switch (section 6).
- **New domain, old domain kept:** the redirects belong wherever the old domain points. First ask GGMS whether the old domain can also be connected to this site (`Pending verification`); if it can, the redirects go in Rank Math here as for the same domain. If not, they go on the old host (section 5b).
- **Old domain given up or expiring:** redirects can't be kept, and that domain's search traffic is lost. Say so before the client decides; keeping the domain registered for at least a year after the move is the safer choice.
- **A redirect that isn't from an old site** (a page on this site whose address changed after launch): same route, one approved row. An address that never existed on this domain needs none, and neither does a template sample address changed before launch.

**How:**
- Read existing redirects first (`rank-math/get-redirections`); no MCP ability creates one. Besides the template's account redirects (see below), expect 301s Rank Math made by itself when a published page's address changed (`04-approvals-and-live-saves.md` → "Changing a published post's address makes a redirect by itself"); compare them with the session reports. A redirect that is neither the client's nor an account redirect: show it to the client and ask; on a fresh clone, tell GGMS (the template ships only the saved-searches account redirect; older clones may also have the 7 listed below).
- The client, or SI in the client's signed-in browser, adds each one at Rank Math → Redirections → Add New: Source URL, 301 Permanent, Destination. A list can be imported on that screen. Each save is live at once: follow `04-approvals-and-live-saves.md` → "Saves that go live at once". Batches don't change the count: the whole map is one request.
- Never touch the template's account redirects: 302 for saved-searches, and on sites cloned on older template versions also auth, sign-in, sign-up, verify-email, recover-password, change-password and dashboard. Identify them by these sources, not by the count.
- **Never send unrelated old addresses to the home page** (Google treats that as a missing page). Map each old address to the page that covers the same thing; if none does, let it 404. More than 10 redirects in one request, whether added one by one, in batches or by import, needs a typed confirmation with the request's total (`07-typed-confirmation.md`).
- Don't map old IDX listing addresses one by one. Send old property and search addresses to `/search/` or the matching community page with a pattern only if Rank Math's redirect rules can express it; otherwise let them 404 and watch the log.

**SI's own checks write to this log.** Fetching an address that doesn't exist, signed out, adds a hit to Rank Math's 404 log. Fetch missing addresses only when the check needs it, note each in the session report, and leave those hits out when reading the log.

**Staging before the switch (same domain):** add the approved redirects in Rank Math while the site is still on its temporary address, so they work the moment the domain does. Sources are paths (`/old-page/`), not full addresses. Enter each destination as a path too (`/communities/clearwater/`), never a full `*.site.ggms.com` address: a full temporary address stops working after the switch. Test each signed out on the temporary address (`https://<site>.site.ggms.com/old-page/` must answer 301 to the new page). Whether Rank Math keeps a path destination as a path is `Pending verification` (migration rehearsal); if it stores the full temporary address, don't stage: prepare the import file and import it right after the domain shows this site, in the same sitting.

### Changing a published post's address makes a redirect by itself
- Rank Math adds a 301 from the old address to the new one, aimed at the site's full current address (seen 2026-12-01, for a slug change). Whether a Located in or parent change, and the pages inside a moved page, also get one is `Pending verification` (Rank Math → General Settings → Redirections → Auto Post Redirect, `admin.php?page=rank-math-options-general&view=redirections`: on for the template on 2026-12-02, off on 2026-11-17, so read it on each site; its help text covers slug changes of posts, pages, categories and custom post types). Never change the setting (Rank Math site-wide settings are off-limits). Don't rely on the setting: always read the redirects after an address change.
- After any change to a published post's slug or Located in, read `rank-math/get-redirections` and record the new redirect in the session report. Also search other posts' text for the old address and update those links (a live change).
- Before launch, on the temporary `*.site.ggms.com` address, that redirect points at an address that stops working after the domain switch, and an old sample address has no visitors: tell the client and, with their OK, move it to Rank Math's redirect trash; deleting it from the trash needs a typed confirmation (`DELETE 1 REDIRECT`).
- After launch, keep it: it's the 301 the move needs (section 5 above).

## 5b. Redirects on the old host
When the redirects can't live here, the client (or their old provider) adds them where the old domain points. SI never signs in to the old host. SI's part:
1. Ask what the old site runs on (the client often knows; the page source or the old provider can say).
2. Write the approved map in that platform's format, with full new addresses as destinations, and give it to the client as a file:
| Old platform | Where redirects go | File SI prepares |
|---|---|---|
| WordPress | A redirect plugin's import (Rank Math, Redirection, Yoast Premium), or the host's `.htaccess` | A CSV of source and destination, or `Redirect 301 /old-page/ https://newdomain.com/new-page/` lines |
| Apache host without WordPress | `.htaccess` at the site root | `Redirect 301` lines as above |
| Nginx host | The server configuration, through the host | `location = /old-page/ { return 301 https://newdomain.com/new-page/; }` lines for the host |
| Wix | Its SEO settings → URL redirect manager (CSV import) | A CSV of old path and new address |
| Squarespace | Settings → Developer tools → URL mappings | One line each: `/old-page -> https://newdomain.com/new-page 301` |
| A real estate website platform (for example a CRM's built-in site) | Ask the provider whether it supports one-to-one 301s | The map as a CSV, for the provider |
Screen names in other platforms change: tell the client to check that platform's current help page. A provider that can only forward the whole domain to one address: don't accept a forward to the new home page (the same problem as sending unrelated pages there); ask GGMS about connecting the old domain here instead.
3. The client keeps the old hosting and the domain until the redirects are in and tested; cancelling either first breaks them.
4. After they're set up, test every row signed out: the old address answers 301 straight to the new page (one hop, not through the old home page). Report each row as passed or failed.
5. On a new domain, the client also uses Search Console's **Change of address** tool (Settings, on the old domain's property) once the redirects work, and verifies the new domain's property. They sign in themselves.
6. The redirects stay for at least a year.

## 6. Launch day: switching the domain
Switching the domain is the moment the old site stops answering, so plan it so there's no gap.

**Who does what:** GGMS connects the domain (an onboarding item, `05-first-session.md`); the client signs in at their registrar and approves the timing; SI prepares and checks. The client and GGMS agree the date; SI doesn't set it or make DNS changes.

**Before the switch (about a week out):**
- Content: Checklist Steps 1 and 2 done, every inventory row built and published or consciously left behind, and the other open items listed and accepted (`12-get-found.md` → "Launch now").
- Redirects: approved and staged, or the import file ready (section 5).
- Email: does the client get email at this domain? Tell GGMS before any name server change (`12-get-found.md` → "Rules").
- Registrar access: suggest the client gives GGMS delegate access at their registrar (`72-give-ggms-access.md` → "Give GGMS access"), so GGMS can fix DNS during the switch without a password.
- Keep the old site: the client doesn't cancel the old hosting or change anything at the old host until the checks after the switch pass. During the 24–48 hours DNS takes, some visitors still reach the old site, and that is fine as long as it stays up.
- **An old site that stays live on its own domain** (during the move, or after it on a domain the client keeps): two live copies of the same text compete in search (section 3). Redirects to the new pages are the usual fix (section 5b). If the client wants the old site to keep showing, its copies need to stay out of search results, for example with noindex or a canonical that points to the new page. That work is done on the old site by the client or their old provider; SI never signs in to the old host. How to set it depends on the old platform: check that platform's help.
- A record of the old site: the approved inventory table (old addresses and traffic) is the list the 404 checks use later. The client keeps their own export of the old site's content if they want one.
- Pick the time: a quiet day with someone available afterwards, not just before a weekend or holiday.

**After the domain shows this site:**
1. The address opens this site over `https` (GGMS handles the certificate).
2. Read `rank-math/get-redirections`: the client's redirects are there, and the account redirects are checked as in `12-get-found.md` → "After the domain switch".
3. Test every redirect row signed out on the real domain, and fix or report each failure.
4. Check the sitemap, then turn indexing on with `TURN ON INDEXING` (`12-get-found.md`).
5. Search Console: same domain, the client's existing property carries on, so submit the new sitemap there; new domain, section 5b step 5.
6. Tell the client they can close the old hosting once these pass (the domain itself stays theirs).
7. If they run Meta ads or have a Pixel: ask GGMS to verify the domain in Meta (`12-get-found.md`).
8. Start the weekly 404 checks below.

**After launch:** read `rank-math/get-404-logs` weekly for a month. Add a redirect, with approval, for each real old address that still gets hits. Ignore hits on sitemap files (`…sitemap.xml`, including the empty `video-sitemap.xml` the owner keeps), files browsers request on their own (`apple-touch-icon.png`, `favicon.ico`, `browserconfig.xml`, `.well-known/…`) and hits from before launch.

**Record progress** in the profile's `buildout.migration` (old site, same domain or new, triage done, inventory approved, where the redirects live, redirects done, switch date, old hosting closed), so a later session picks up where this one stopped.

## Done when
- The client approved the Search Console triage groups (or it was skipped with a reason) and the inventory table.
- Every mapped item is built and published with approval, or consciously left behind.
- Redirects are in place, here or on the old host, and each one tested signed out: the old address opens the new page with one 301.
- The domain switch passed the checks in section 6, and only then did the client close the old hosting.
- The 404 log was checked weekly for a month after launch.

## Don't
- Don't read the old site before the client confirms they own or may reuse its content.
- Don't crawl the old site wholesale or submit its forms.
- Don't copy listing data, listing photos or photos the client doesn't own.
- Don't move a review without permission, or reword it.
- Don't move legal pages, licenses or MLS wording from the old site.
- Don't let the client cancel the old hosting or domain before the redirects are in and tested.
- Don't accept a whole-domain forward to the new home page as the redirect plan.
- Don't change the template's account redirects or add redirects for the template's own addresses.
- Don't edit template designs to match the old site's look: settings first, then a fork (`40-extending.md` → section 5).
