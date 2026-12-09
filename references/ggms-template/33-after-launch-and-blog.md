# Checklist After launch: blog author, blog categories and ongoing blogging

Field names verified on the GGMS template (v1.59.0) against a live ACF export, 2026-12-01, except where marked `Pending verification`. Do this after the site is live, then keep the blog going month by month.

## Goal
Credit blog posts to real people, keep the blog category addresses working, and add useful posts and market reports on a steady rhythm, each linked to the community pages it covers.

## The Checklist rows
| Row | What it checks | Where to fix |
|---|---|---|
| Google Search Console | Info only: connect it to see searches | `12-get-found.md` covers it. Don't repeat it here |
| Community reviews | Nothing. The item was removed in v1.15.1 with the community "Next review" date fields, so the row no longer shows | No action. See "Community reviews" below |
| Data connections (v1.62.0+) | Shows whether Google Analytics and the Facebook Pixel IDs are added (Website → Connections), reminds the client to connect Search Console in Rank Math (it can't see that) and to set up the monthly review | `70-performance.md` → "The data loop" |
| Blog author | Counts posts whose author is "Editorial Team". Any such post makes the row Check | Posts → each post → Author (`edit.php`). The starter posts may still be credited to the template's GGMS account: with the client's OK, move them to the client's own user (a named list of posts, approved as a list: `04-approvals-and-live-saves.md` → "Status changes to a list of posts"; Posts → Bulk actions → Bulk edit → Author) |
| Blog categories ("Blog category addresses") | Info only: Buy, Sell, Communities and every community page link to the `buying`, `selling` and `neighborhoods` category addresses | Posts → Categories (`edit-tags.php?taxonomy=category`) |

## Ask the client
| Fact | Notes |
|---|---|
| Name on posts | Business name, the writer's name, or no name |
| Who writes | Each writer needs their own WordPress login and a team profile |
| Topics | Questions their buyers and sellers ask |
| Photos | Their own or licensed, one per post |
| Market figures | From their MLS data, with the period and the MLS's source line |

## Where it lives
| Screen → tab | Field (label on screen) | Field name |
|---|---|---|
| Site Settings → Website → Pages | Blog posts › Name on blog posts | `blog_byline` (`business` default, `author` Writer's name, `none` No name) |
| Site Settings → Website → Layout | Layout › Blog (post cards outside the Blog page) | `home_blog_layout` (`cards`, `featured`, `list`, `tiles`) |
| Users → Profile | Website (the writer's full team profile address) | WordPress user field, not ACF |
| Post edit screen → Related communities | Related communities | `post_related_communities` (group `group_ggms_post_communities`; two-way with the community's `community_related_posts`) |
| Post edit screen → Homes on this post | Saved search ID, Search filters, Heading above the homes | `post_saved_search_id`, `post_search_params`, `post_listings_heading` (group `group_ggms_post_homes`) |
| Market reports post type | Community, Period, Number 1–4 and labels, Source line, Listings saved search ID, Video link | `mr_community`, `mr_period`, `mr_stat_1`…`mr_stat_4`, `mr_stat_1_label`…`mr_stat_4_label`, `mr_source`, `mr_saved_search_id`, `mr_video_url` (group `group_ggms_market_report`) |

Site Settings saves and category (term) saves go live at once: follow `04-approvals-and-live-saves.md` → "Saves that go live at once".

## Bylines and writer links
- Name on blog posts sets the name beside the date on posts and cards. Writer's name uses the author's "Display name publicly as"; No name also hides the post's author box.
- With Writer's name, the byline and author box link to the writer's Users → Profile → Website. Use the **full** team profile address (`https://<site>/team/<name>/`): Rank Math copies it into the author's `sameAs`, which needs one.
- Leave Website empty on the shared GGMS staff account: WordPress users are shared across the network, so a value would show on every clone.
- The client or GGMS creates writers' logins. SI never creates accounts or handles passwords. Steps to give the client: Users → **Add New User**, the writer's own email, role **Author** (writes and publishes their own posts) or **Editor** (edits everyone's posts and pages); never Administrator for an agent or writer. WordPress emails them a link to set their own password.
- **Which user is the client's own?** Check Users (name and role only; don't copy emails into notes). The template's posts are by the template's own author account (user ID 195 on the template, 2026-12-01), which is copied to every clone with the posts: on a client site it's GGMS's, never the client's, even when it's the only user. The CRM's Edit in WordPress button may sign the client in as that same shared account (`Pending verification` on a client clone): if the signed-in user isn't in the client's own name, the client or GGMS creates the client's login before posts are credited to them.
- **Changing Name on blog posts is site-wide.** It changes the byline on every post and card, including the six starter posts. Show that before the save, and move the starter posts' author to the client's user first (or keep them on Business name) so they don't show the shared account's name.

## Blog categories
- The template's categories: Buying, Selling, Neighborhoods, Financing and Homeownership. Market updates was deleted: market numbers now go in Market reports.
- Names and descriptions can change (the description shows under the category page headline). Keep the `buying`, `selling` and `neighborhoods` addresses (slugs). Neighborhoods posts feed the spotlights on the Communities page and community pages.
- The category links on `/blog/` list real categories with published posts, so a new category shows once it has one.

## Write a blog post
**Often missed:** a post may reuse its community page's saved search; "one page per search" is about pages, not posts.

1. Pick a topic from the client's questions or a Search Console gap (`60-buildout-strategy.md` → section 3). One post answers one question the site doesn't already answer.
2. Create a **draft** in the browser: Posts → Add New (there's no MCP ability for blog posts; `elementor/create-page` would make it an Elementor page, which the blog templates don't expect). Write from the client's notes, answer first. No invented figures, quotes or first-hand experience; describe places, never who they suit.
3. Pick one or two categories, write a short excerpt (it feeds cards and the meta description), and set a featured image with alt text. Without one, cards show a coloured panel: a fallback, not a choice.
4. Set the author to the agent who wrote it.
5. Related communities: pick the communities the post covers, and link their pages in the text with words that name the place.
6. Homes on this post (optional): fill **Saved search ID** (`20-crm-saved-searches.md`; a post may reuse its community page's saved search: "one page per search" in `31-your-areas.md` is about pages competing for the same search, and a post's 6 homes don't) or **Search filters** (the address from `/search/` onward), and optionally the heading. The post then gets the "Show homes" tag (`show-homes`) and the "Blog Post with homes" layout with 6 homes; clearing both fields reverts it. The edit-screen script sets the tag. After an ability save, check the tag; if missing, open the post in the block editor and update once (`Pending verification`: whether an ability save adds it).
7. Set the post's Rank Math title and description (`12-get-found.md` → Rules).
8. Publish only with the client's approval (`04-approvals-and-live-saves.md` → "Publishing with approval").

**How many posts:** a steady rhythm the client can review, usually one or two a week. Each post answers a real question, uses the client's notes and facts, and is read by the client before it's published. Don't draft 20 posts at once or publish AI drafts unread; publishing more than 10 in one request, even in batches, needs the typed confirmation, and a pile of similar posts is scaled content (`31-your-areas.md` → "Page count and quality").

**Overlapping posts already on the site:** follow "Competing posts" below.

## Market reports, not market update posts
Local market figures go in a **Market report** (`acf/create-market-report`, `/market-reports/<name>/`), not a blog post. Reports show on `/market-reports/` and in the "Latest market report" section of the community in `mr_community`. Figures come from MLS data with their period; `mr_source` holds the MLS's source line. The draft "[City Name]" starter report shows the structure; never publish its sample words.

**Before writing one:**
- **Period:** a report covers the **last complete calendar month** (on 1 December, November), by close date. Counts of homes for sale need their own "as of" date. Put both in `mr_period` and `mr_source`.
- **One post per period:** a new report each month (or quarter), with a dated address such as `clearwater-housing-market-report-november-2026`. Never overwrite last month's: older reports stay published as the archive.
- **The community:** check `mr_community` is the client's own page, not a sample. The template's sample Clearwater City page (`/communities/clearwater/`, or `/communities/city-name/` on older clones), a community at a sample address, or one with sample words is sample content until the client says it's theirs (`04-approvals-and-live-saves.md` → "Sample or the client's?"); ask before attaching a report to it.
- **The numbers**, in this order:
  1. **The client's MLS market statistics** (an export or screenshot from their MLS's stats tool), with the MLS's own source line. Preferred: they're the MLS's official figures.
  2. **The site's own public search pages**, read signed out, only if the client asks SI to work them out. Each search returns up to 120 listings, so split by home type and price until every part is under 120 and the parts add up to the site's total; pace the requests (`../../shared/efficiency.md`). Label list-to-close time **"Median days to sell (list to close)"**, never "days on market" (that's the MLS's list-to-contract measure). Say which cities a search included (a city search also matches names that contain it). Never use the listings API with a key.
  3. The CRM's Settings → MLS Feeds: whether it offers statistics is `Unknown`. GGMS's CRM API has no market statistics.
  The template's sample reports were built with GGMS's own data script, which SI doesn't have.
- **No figures yet:** don't write or publish a report. Offer to wait for the MLS figures, or to work them out from the site's search pages if the client asks; a draft with empty stats is fine to start. Publish only with at least the stats the `acf/create-market-report` ability marks required (fewer than four is fine if they aren't) and every figure sourced.
- **The text** may use only the report's sourced figures, each with its period, plus facts with their own source. No forecasts ("prices will rise"), no "good time to buy or sell", no figures without a source. Hand market wording questions to `../../shared/realtor-research-intelligence.md`.

## Competing posts
Several live posts (or a post and a page) on one topic compete for the same searches. Don't leave them as they are, and don't trash the extras. Propose:
1. **One home:** read Search Console for each (clicks, queries, links in). The address that already gets the clicks usually becomes the home; when the topic is a place, it's often the community page.
2. **Fold in:** move each other post's unique facts into the home (a live edit, with approval) and rewrite it into one stronger page.
3. **Draft and 301:** set each other post to Draft, not Trash, and add a 301 from its address to the home. Every one gets a 301: published posts may have searches or links you can't see, and a 301 costs nothing when they don't (`35-site-migration.md` section 0 → **Condense**; redirect rules in `01-rules.md`).

The client approves the plan as a whole. Starter posts are noindex samples: replace them, don't merge into them. Pages still on the client's **old** site during a move are planned in `35-site-migration.md` section 0 (Condense); this section is for posts already live on this site. Both end the same way: one home, a 301 from each of the others.

## Starter blog posts
Six starter posts (3 Buying, 3 Selling) ship on every clone with the same text, so each is `noindex` in Rank Math. Keep them as they are, or, if the client rewrites one with their own local detail, the client may turn indexing on for that post (Rank Math → Advanced → Robots Meta). Move their author from the shared account to a real person.

## Community reviews
The removed row listed community pages past a hand-typed "Next review" date. The template dropped those dates: a stale date costs more trust than none. Keep community pages current through the monthly rhythm and the Listings checks row. Client reviews are Testimonials on `/reviews/`: add new ones word for word, with permission (`30-replace-samples.md`).

## Monthly rhythm
Monthly, or on the client's next review date (`70-performance.md`):
1. Read Search Console and GA4: searches with no page, pages that dropped, pages with traffic but no leads.
2. Re-run the gap check (`60-buildout-strategy.md` → section 3).
3. Propose posts that answer real questions, a market report per core city (monthly or quarterly), new reviews, and fixes to pages that dropped.
4. Build each as a draft and publish with approval.

## Content and compliance sweep
Part of the monthly review (`70-performance.md`), one area at a time so it stays small. Read-only first; each fix gets its own approval.
- **Every quarter:** vendor offers and builder incentives past their end date; filled positions still open (`34-services-and-careers.md`); landing pages for old campaigns; open houses and Listing stories for homes that sold or left; market reports up to date; community facts that may have changed (new schools, closed amenities).
- **Every year:** license numbers and expiry on Team member pages and the footer; legal pages (privacy, terms, accessibility) reviewed by the client's lawyer; the MLS disclaimer and logo rules with the broker (`11-broker-mls.md`); the brokerage details; the Vendors disclaimer with the broker; photo licenses that expire (`08-when-things-go-wrong.md` → "Photos and files").
- Record what was checked and what changed in the session report, and the date of the sweep in the profile's `buildout.baselines`.

## Done when
- The Blog author row is OK.
- `/category/buying/`, `/category/selling/` and `/category/neighborhoods/` still open.
- With Writer's name, a signed-out post's byline links to the writer's team profile.
- The client has a monthly plan and a next review date.

## Don't
- Don't change the `buying`, `selling` or `neighborhoods` slugs. Delete a category only with a typed confirmation (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities"), after moving its posts to another category.
- Don't put market figures in blog posts.
- Don't add the Show homes tag to a post with no search: the listings widget then shows default homes.
- Don't write reviews, quotes or first-hand stories for the client.
- Don't edit the blog templates or chips: look changes start with Website → Layout (`40-extending.md` → section 5).
