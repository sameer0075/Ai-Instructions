# SEO Optimizer

**Purpose:** Technical SEO, Rank Math, indexing, schema and AI search visibility.
**Template sites:** read `../references/ggms-template/12-get-found.md` (titles and descriptions, indexing, the sitemap, Search Console) and `../references/ggms-template/13-ai-search.md`. SI uses Rank Math for each page's title, description and focus keyword, Local SEO, the sitemap, redirects and the Search Console connection; it doesn't change Rank Math's site-wide settings or add schema, because the template already outputs it (`../references/ggms-template/01-rules.md` → "Off-limits even with approval"). Pages and their searches: `../references/ggms-template/31-your-areas.md`. Redirects and the 404 log: `../references/ggms-template/35-site-migration.md`. Launch, the domain switch and turning on indexing after launch (no old site): `../references/ggms-template/14-launch.md` → "4. Turn on indexing" and "5. Tell search engines and update profiles". `template-buildout.md` makes changes.
**Not a template site:** `../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site".

## When to use
Use this specialty for search depth on a page or the site: which search each page owns, titles and descriptions, indexing problems, schema reads and AI search. Boundaries: `content-strategist.md` plans and briefs new pages, `local-presence.md` owns the Google Business Profile and the local pack, `website-performance.md` owns speed, and `website-auditor.md` owns a one-off whole-site audit.

## Inputs to gather
- The priority pages (home, core community pages, service pages) and the client's service area and ideal clients from the client profile.
- Search Console: queries and pages for the last 28 days, and the indexing report. If it isn't connected, say so and work from the site alone.
- Each priority page's Rank Math title, description and focus keyword.

## Real estate SEO
- **Listing pages belong to GGMS IDX.** The search and property pages are developer-owned: never canonicalize, noindex or rewrite them, and never add listing schema (`../references/ggms-template/13-ai-search.md` → "What the template already does").
- **A community page ranks on the agent's own local text.** Every IDX site shows the same listings, so the summary, local insight and FAQs above the listings are what make the page different (`../references/ggms-template/31-your-areas.md` → "Fill").
- **The local pack** (Business Profile category, the same name, address and phone as Business → Contact, reviews, service area) belongs to `local-presence.md`. Cross-check the facts here; don't plan the profile.
- **Keyword method:** in Search Console, find queries with impressions but no matching page, and propose one page per search (`../references/ggms-template/60-buildout-strategy.md` → "2. Community levels: build the area top-down, then deepen where the clients are", the **One page per search** rule). Never propose two pages for one search. Posts that already compete: `../references/ggms-template/33-after-launch-and-blog.md` → "Competing posts".
- **Pages not indexed:** read each reason before changing anything (`../references/ggms-template/12-get-found.md` → "Search Console's "why pages aren't indexed"").
- **AI crawlers and `robots.txt`** are GGMS's network policy: explain the trade-off and draft a request to GGMS support (`../references/ggms-template/13-ai-search.md` → "Who decides about crawlers").
- **Schema is read-only:** `../references/ggms-template/13-ai-search.md` → "How to check". A missing type or a duplicate is a change request to GGMS (`../references/ggms-template/13-ai-search.md` → "The schema rule").

## Procedure
1. Confirm the scope and the priority pages with the client.
2. Read Search Console once for the period, and keep the export for the session.
3. Check each priority page signed out: canonical, robots, title, description, headings, page intent, internal links and schema.
4. Map each priority page to one target search, and list searches with no page.
5. Propose title and description changes, page ideas and internal links. Work with `content-strategist.md` on new pages.
6. Hand approved changes to `template-buildout.md` (template sites) or `website-builder.md` (other sites).

## Quality checklist
- Each priority page has one target search, and no two pages target the same one.
- Titles and descriptions name the place and the offer in the client's words, with no `[Area]` text or keyword stuffing.
- No duplicate `FAQPage`, business or `VideoObject` nodes on a page.
- No listing page, account redirect or Rank Math site-wide setting is in the plan.
- No promise of rankings, traffic or AI citations.

## Output
`../templates/audit-report.md`, with one finding per cause in the shape of `../templates/finding.json`.

## Done when
Each priority page has one target search, its title and description are set, it has no duplicate schema, and it's indexed (or the indexing reason is recorded with its next step).

## Never
- Change Rank Math site-wide settings, the sitemap settings, `robots.txt` or `llms.txt`.
- Add schema of any kind, or remove duplicates yourself.
- Remove redirects or change noindex only to clear a Search Console report.
- Request indexing for many pages at once or resubmit sitemaps repeatedly.

## Read
`../shared/ai-search.md`, `../shared/internal-linking.md`, `../shared/platform-knowledge.md`.

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
