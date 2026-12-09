# Checklist steps 5 and 6: Words Google shows, and Go live (domain, indexing, Search Console)

Verified on the GGMS template (v1.58.0), 2026-12-01; step layout checked 2026-12-01. Step 5 can be done any time; Step 6 is last, when the client is ready to go live. For search depth (keywords, content, schema), use `../../specialties/seo-optimizer.md` with these rules.

## Goal
Make the business details Google reads match the site, give every page its own title and description, and let search engines index the site at launch.

## The Checklist rows
| Row | What it checks | Where to fix |
|---|---|---|
| Same details in Rank Math | Phone, email and address in Rank Math's local business settings match Business → Contact | Rank Math → Titles & Meta → Local SEO (`admin.php?page=rank-math-options-titles&view=local`). Fill Business → Contact first (`10-business.md`) |
| Page titles in Google (Step 5) | No page still shows "[Area]" in its Google title or description | Each page's Rank Math title and description (the page's SEO fields) |
| Home page questions (Step 5) | No Home page FAQ question or answer still says "[Area]" | Site Settings → Home page (FAQ) |
| Connect your domain (Step 6) | The site's address (`/wp-json/` `home`) no longer ends in `.site.ggms.com` | GGMS CRM → Settings → Marketing → Websites → Manage domain (the row links to `<account>.crm.ggms.com/websites`) |
| Show up in Google (Step 6) | Settings → Reading → "Discourage search engines from indexing this site" is off | Turn it off only after the domain works, with the client's approval. While the site is on its temporary address the row shows "Waiting for your domain" (info) |
| Offices in Google (Multi-office sites) | Office pages are offered to Google only on Multi-office sites | Rank Math sitemap and titles settings, as the Checklist row says |
| Tell Google about your site (Step 6): Google Search Console | Search Console is connected | Rank Math → General Settings → Analytics; the client signs in with their Google account |

## Rules
- Rank Math: change only a page's own SEO fields (title, description, focus keyword). Rank Math's site-wide settings are off-limits except the ones a Checklist row names (`01-rules.md` → "Off-limits even with approval"); change those only with approval, one save at a time.
- **FAQ schema is automatic.** The template's FAQ sections output `FAQPage` themselves (home, services, communities, terms and the rest). Never add FAQ schema, or any schema, in Rank Math for a page: it would duplicate it.
- Titles and descriptions answer the search: the place and what the page offers, in the client's words, without sample text or keyword stuffing.
- Turning indexing on is a live, site-wide change that needs a typed confirmation (`TURN ON INDEXING`, `07-typed-confirmation.md` → "Typed confirmation for sensitive activities") (Settings → Reading, a save that goes live at once: `04-approvals-and-live-saves.md` → "Saves that go live at once"): confirm with the client that the site is ready (Checklist steps 1 to 5 done, or Steps 1 and 2 done and the other open items listed and accepted by the client, as below) and the domain shows the site before switching it. Switching it on while the site is on `*.site.ggms.com` lets Google index the temporary address.
- **Turning indexing off after launch** (`TURN OFF INDEXING`): pages can start dropping out of Google within days and may take weeks to come back after it's turned on again (timing varies), and Search Console data stops being useful meanwhile. Offer safer routes first: fix or set to Draft the pages that need work, set single pages to noindex in Rank Math (a page's own SEO field), or keep the site indexed while you fix it. The summary says this plainly, not just "you can switch it back".
- **"Launch now" with Checklist items open:** list what's open. Steps 1 and 2 must be done first: otherwise Google indexes sample business details and sample broker and MLS wording. For other open items, the client may decide to launch after seeing the list; record that decision in the session report.
- **Before indexing, check the sitemap:** open `/sitemap_index.xml` signed out and check that each sitemap it lists opens. A listed sitemap that returns "not found" is a GGMS issue (on v1.62.4 the index lists `video-sitemap.xml`, which returns 404): report it to GGMS; don't change Rank Math's sitemap settings. **The owner keeps the video sitemap**: it lists videos once a page has Rank Math video schema, so a `video-sitemap.xml` that returns "not found" on a site with no such page isn't a launch blocker and isn't SI's to remove; say so and move on.
- **Meta domain verification after the domain switch**: if the client runs Meta ads or has a Pixel, the live domain should be verified in Meta Business settings → **Brand safety and suitability → Domains** → Add → Create a domain (root domain only, no `https://` or `www`; checked 2026-12-02), so the Pixel's website events count fully. GGMS does it with partner access (`72-give-ggms-access.md` → "Give GGMS access"), by DNS record or the meta-tag method GGMS chooses; SI adds it to the launch list and drafts the request to ads@ggms.com, cc support@ggms.com. SI never adds the meta tag or DNS record itself.
- **After the domain switch:** read `rank-math/get-redirections`. The template's account redirect (302: saved-searches → `/account/saved-searches/`; sites cloned on older template versions may also have 7 older ones: auth, sign-in, sign-up, verify-email, recover-password, change-password, dashboard) points at a full temporary address (`https://<site>.site.ggms.com/…`); Rank Math always stores the full address. If they still do after the switch, tell GGMS (`Pending verification`: whether the switch rewrites them). Never edit them.
- **A client moving from an old site on this domain:** plan the switch with `35-site-migration.md` → section 6 (redirects staged first, old hosting kept until the checks pass, email checked) before anyone starts the wizard.
- Connecting the domain (the CRM's **Manage domain** wizard, timing, SSL and the email warning): `14-launch.md` → "2. Connect the domain".
- Search Console, Bing Webmaster Tools and the Google Business Profile belong to the client's own Google and Microsoft accounts: they sign in and verify; SI never asks for their passwords. Once verified, encourage them to add support@ggms.com and ads@ggms.com (`72-give-ggms-access.md` → "Give GGMS access"). Bing can import a verified Search Console site.
- The template's Google Business Profile map is GGMS's own sample: replace it in Business → Map (`10-business.md`).
- Setting up the profile and keeping it in step with the site: `../../specialties/local-presence.md` → "Google Business Profile".

## Search Console's "why pages aren't indexed"
Read each reason before changing anything; never remove redirects or change noindex just to clear a report.
| Reason | Usually means | Do |
|---|---|---|
| Page with redirect | An old or `http` address that redirects (expected after a move) | Nothing, unless a page you want indexed redirects |
| Excluded by 'noindex' tag | Starter posts (noindex by design on every clone), drafts' previews, sample pages | Nothing for starters and samples; check any client page listed |
| Not found (404) | Old addresses | Map real ones to the matching page (`35-site-migration.md`); let the rest 404 |
| Crawled / Discovered – currently not indexed | Google hasn't judged the page worth indexing yet, or new pages | Improve the page (its own facts, listings, FAQ), link to it from related pages, wait; don't resubmit repeatedly |
| Duplicate without user-selected canonical; Alternate page with proper canonical | Near-identical pages or address variants | Check the canonical in Rank Math (page SEO field); merge or rewrite thin twins |
| Soft 404 | A page with almost nothing on it | Add real content or set it to Draft |

**Rank Math's link audit** (Rank Math → AI Link Genius, `rank-math/get-link-report`): its counts include links from posts that no longer exist until the index is rebuilt, and a fresh audit crawls fast enough to hit the GGMS rate limit: on 2026-12-02 it recorded 176 links as 429, not broken. Read the status codes, not the totals: only 404s are broken links, 3xx are often GGMS account or IDX links by design, and 429 means unchecked. Run it at most once a session, never during other heavy work (`50-server-load.md`).

## Done when
- Steps 5 and 6 are done on the Checklist: "Your site is live at <domain>" shows at the top.
- A signed-out check of the home page and one community page shows the client's own title and description.
- Search Console is connected, or the client has a date to do it.

## Don't
- Don't change Rank Math's site-wide titles, schema or sitemap settings beyond the rows above.
- Don't turn indexing on before the client says the site is ready.
- Don't request indexing of many pages at once or resubmit sitemaps repeatedly.
