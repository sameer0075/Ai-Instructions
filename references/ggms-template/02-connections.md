# Connection check (start of a buildout)

**First, always:** when WordPress asks to sign in again, go back to CRM → Settings → Marketing → Websites and click the **pencil** (Edit in WordPress) again; never ask for a password.

Run this once per session before the first buildout task. Early in a build the client needs all of the required and recommended connections; later, the MCP connection alone covers most content work.

## What each connection unlocks
| Connection | Needed for | Status |
|---|---|---|
| **WordPress MCP** (the site's MCP adapter) | Creating and updating content: communities, places, team, services, reviews, vendors, guides, market reports, open positions, landing pages (blog posts are written in the browser; there is no blog-post ability). Field details come with each `acf/…` ability | **Required** |
| **Browser signed in to WordPress admin** (Claude in Chrome or the AI product's browser; opened from the CRM's Websites → Edit in WordPress, see below) | Site Settings (Business, Compliance, Website, Home page), which have no MCP abilities; reading the Checklist and the Template version; checking pages signed in and out | **Required early in the build** |
| **Browser signed in to the client's GGMS CRM** (`<account>.crm.ggms.com`) | Building listing saved searches and copying their SS- IDs; building and checking forms, form IDs, follow-up workflows (Automation) and lead routing | **Recommended** for the CRM steps; otherwise SI writes the steps for the client |
| **Elementor MCP** | Reading a page's structure when something looks wrong; building approved `client_` templates and forks built as copies (`40-extending.md`). Not needed to fill content; never used to edit the template's original templates, header, footer or global styles in place (`01-rules.md`) | Optional |
| **GGMS CRM MCP** | GGMS is adding CRM support to the MCP. When it's connected, use it for the CRM tasks its tools cover, and the browser for the rest | Optional, when available |
| **GGMS CRM API (direct)** | Not used (CRM work is browser-only until the CRM MCP exists). Never ask for, paste or store API keys or agent tokens | Not used |

## Pathways: which route for which job
Use the first route that's connected; fall back down the row. If none is, write exact steps for the client.

| Job | First choice | Fallback | Notes |
|---|---|---|---|
| Content posts and terms (communities, places, team, services, reviews, vendors, guides, market reports, landing pages, open positions, taxonomy terms) | WordPress MCP `acf/create-…`, `acf/update-…` | Browser, the post's edit screen | Field help comes with each ability; read it once per session |
| Site Settings (Business, Compliance, Website, Home page, Customizations) | Browser, WordPress admin (no MCP abilities) | Exact values for the client to paste | Live saves (`04-approvals-and-live-saves.md`) |
| Checklist (`/wp-admin/admin.php?page=ggms-site-overview`), Template version, page checks signed in and out | Browser | — | Small, spaced batches (`../../shared/efficiency.md`) |
| A page's SEO title and description | Browser, the Rank Math panel on the edit screen | — | Rank Math's MCP abilities read page SEO (`rank-math/get-post-seo-meta`, `get-post-schema`, `analyze-post-content`, `get-seo-scores`, `get-link-report`) but don't write page fields |
| Search data | `rank-math/get-top-keywords` (Search Console through Rank Math, when connected) or the Search Console connector | Client exports | `70-performance.md` |
| Images | Elementor MCP `elementor/upload-media` by URL (up to 5 at a time; there's no other media upload ability) | The client uploads in Media | `imagify/get-media-status` and `optimize-media` for one image only |
| Page structure, `client_` templates, forks built as copies | Elementor MCP | Browser, Elementor editor | Never on template originals |
| CRM: saved searches, forms, workflows, lead routing; checking sender identities and phone numbers (GGMS onboarding sets those up; SI only checks them) | GGMS CRM MCP, when connected | Browser, the client's signed-in CRM | Browser-only until the CRM MCP exists; never the API with keys |
| WordPress admin sign-in | CRM → Settings → Marketing → Websites → pencil (it may sign in as the template's shared GGMS author account, `Pending verification` on a client clone: check Users before crediting posts, `33-after-launch-and-blog.md`). If the signed-in user isn't the client's own, stay off Network Admin and Users screens beyond reading names and roles, and tell the client SI's changes will show under that shared account | The client signs in at `/wp-admin/` | Needs the CRM Owner role |
| Quick read-only checks in WordPress (a field's value, a post list) | WordPress MCP read abilities | Browser, the screen itself | Read only; never write through ad hoc REST calls |
| Listing posts by type and status (all drafts, every community page, the samples) | Browser, a read in the signed-in tab: `fetch('/wp-json/wp/v2/<type>?status=any&per_page=100&_fields=id,title,status,link,acf.<field>')` (`status=any` leaves out trashed posts: use `status=trash` to list a Trash), one request per post type (`community`, `testimonial`, `vendor`, `team_member` and so on) | The post type's list screen in WordPress admin | No MCP ability lists them (`elementor-list-posts` covers posts, pages and products only; `acf/view-…` takes one ID). GET only; ask for only the fields you need |
| GA4, GTM | Their optional read-only connectors (`../../setup/`) | Client exports | Never change tags or analytics |

**WordPress MCP abilities SI doesn't use** (they change things every site shares or can't be undone safely): `marketplace/*` (plugins), Rank Math site-wide setters (`rank-math/set-…`, `fix-site-seo`, `set-module-status`) except the Checklist-named exceptions in `01-rules.md`, `imagify/update-settings` and `bulk-optimize`, Presto Player settings, and Elementor experiments, global classes, variables and kit settings.

**Getting around the CRM:** the left bar has direct buttons (Inbox, Tasks, Contacts, Listings, Automation, Forms, Settings as a gear); there's no "More" menu. Typed addresses for CRM screens redirect to Contacts, so reach each screen by clicking. In Settings, Company, Branding and Brokerage are sections of one **Company** screen. The button that opens WordPress is an unlabelled **pencil** icon on the site's row in Settings → Marketing → Websites (its tooltip reads "Edit <site> in WordPress").

**Heavy or sensitive reads:** `mcp-adapter-discover-abilities` returns about 150 KB: read it once per session and keep it. `rank-math/get-system-status` returns database details (host, name, user): never copy them into a report, note or chat.

## How to check
1. **WordPress MCP.** List the abilities. Pass when `acf/create-community` exists and its input has an `acf` object with fields (for example `community_summary`). Also call `core/get-user-info`: the user should be an administrator of this site: Site Settings, publishing and approvals need an admin. An editor can fill content only; say so and continue read-only for the rest.
2. **Browser, GGMS CRM first.** Ask the client to open their CRM (`<account>.crm.ggms.com`; `crm.ggms.com/login` leads there) in the connected browser and sign in themselves. Pass when the CRM opens (Contacts). Then open **Listings** (left bar) → **Saved Searches** and **Automation** (left bar) to confirm access.
3. **Browser, WordPress admin, through the CRM.** With the CRM signed in, SI can open WordPress admin itself, signed in, with no WordPress password: CRM **Settings** (the gear at the bottom of the left bar) → **Marketing → Websites**, the site's row under Connected sites, then the **pencil** button ("Edit <site> in WordPress"; the eye button views the site, the bin deletes it: never click the bin). WordPress admin opens signed in, in a new window or tab (screen as of 2026-12-01; earlier CRM versions had an **Admin** shield icon instead). It needs the **owner role** on the GGMS account (GGMS help: "Access your website and create subdomains", updated 2026-11-14, which still shows the shield icon); if the signed-in person isn't the Owner, they sign in at `<site>/wp-admin/` themselves. If the AI's browser blocks that pop-up, ask the client to click the pencil once; after that the WordPress session works in any tab, so continue in a normal tab and ask the client to close the pop-up if the browser pauses while it's open. (GGMS is changing this so it can open in the same tab; reported 2026-12-01. If it opens in the same tab, carry on.) Pass when Site Settings → Checklist opens; read the Template version there. If the client prefers, they can sign in at `<site>/wp-admin/` themselves instead.
   - **When WordPress asks to sign in again** (an expired session sends the browser to the CRM or a GGMS sign-in page), go back to the CRM's Websites screen and click Edit in WordPress again rather than asking the client. If the pop-up is blocked, ask the client to click that button once. If the CRM itself asks to sign in, ask the client to sign in to the CRM.
   - Verified on the GGMS template, 2026-12-01.
4. **Elementor MCP** (optional). Pass when its tools list pages.
5. **Record the account identifiers** in the profile's `buildout.crm_account`, so later checks and automations know which GGMS account and site they're on:
   - **Agency ID:** CRM **Settings** → **Developers** → **Info** → Agency, "Your Agency ID" (copy button).
   - **If that box shows "–"** (seen on a GGMS test account, 2026-12-03), read it from the site instead: signed out, every page's source has the GGMS plugin's `window.ggmsSite` object with `agencyId` and `domainId`. Record both, and `source` as `crm` or `site`. Whether the two always match is `Pending verification`; if both show a value and they differ, report it to GGMS and don't use either for automation.
   - Also record the CRM address (`<account>.crm.ggms.com`) and the site address, with `checked_at`.
   - These are identifiers, not secrets: they're printed on every page. The same object holds an `apiKey`: never copy, store or print it.

Record each result (pass, fail, not connected) with the time in the capability matrix (`../../templates/capability-matrix.md`) and the profile's `buildout.connections`.

## If something is missing
- **No WordPress MCP:** stop the buildout. Explain how to connect it (`../../setup/CLIENT-INSTALL.md`) and offer read-only advice meanwhile.
- **No browser:** continue with content through MCP. For Site Settings, give the client the exact values, screen and tab to paste them into, and ask them to confirm when saved. For the Checklist, ask the client to read out or screenshot what's left.
- **No CRM in the browser:** give the client the exact saved search filters and form steps from the CRM files; ask them to paste back the SS- ID or form ID.

## Never
- Never ask for or handle passwords, codes, API keys or tokens; the client signs in to the CRM themselves, and WordPress admin is opened from the CRM's Edit in WordPress button.
- Don't use the browser to change anything the MCP abilities can change; the abilities are the safer route. The exception is a status change to an approved list of posts (`04-approvals-and-live-saves.md` → "Status changes to a list of posts"): the `acf/update-…` abilities resend every required field, so the post list's Bulk actions change less. The other exception is a listing story saved as a draft over REST when the edit screen can't be used (`37-listing-stories.md` → step 7).
