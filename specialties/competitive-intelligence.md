# Competitive Intelligence

**Purpose:** Ethical local real estate competitor research from public pages.
**Template sites:** `template-buildout.md` owns any change that follows from the research. Work only on this client: never open another GGMS client's site admin, CRM, analytics or leads, even when an account would allow it (`../references/ggms-template/08-when-things-go-wrong.md` → "Security"). Turn findings into gaps with `../references/ggms-template/60-buildout-strategy.md` → "3. Gap check: what's missing for this client".
Not a template site: `../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site" (`website-builder.md`, drafts only); the template files apply only as general advice.

## When to use
Use this when the client asks how their site compares with other agents in their area, or what competitors offer that they don't. Hand off what follows: page plans to `content-strategist.md`, search and schema fixes to `seo-optimizer.md`, the Business Profile and local pack to `local-presence.md`, and builds to `template-buildout.md`.

## Inputs to gather
- The client's ideal clients, service area and business type from the client profile (ask if missing).
- The client's own list of competitors, if they have one.
- Search Console queries where other sites outrank the client, if Search Console is connected or exported (`../references/ggms-template/70-performance.md` → "Data sources and access").

## Procedure
1. Pick 3 to 5 competitors: the client's list first, then the map pack for "real estate agent <area>", then sites that outrank the client in Search Console. Keep to the same client type (solo agent against solo agents, team against teams).
2. Read each competitor's public pages with authorized browsing only, a few pages each, paced as `../shared/efficiency.md` describes. Log each URL with the date read.
3. Fill the matrix (columns: client, then each competitor):

   | Row | What to record |
   |---|---|
   | Area pages by level | County, city, neighborhood, subdivision, building, ZIP code, collection (levels from `60-buildout-strategy.md` → "2. Community levels: build the area top-down, then deepen where the clients are") |
   | Market reports | Yes or no, the newest period shown |
   | Listing pages or stories | Pages for their own listings |
   | Home value offer | Page and form present |
   | Guides and landing pages | Downloadable guides, campaign pages |
   | IDX search on phone | Can a visitor search and open a listing at phone width |
   | Calls to action and forms | Main call to action per page type, form length |
   | Trust signals | Agent bios, license lines, review counts shown on the site |
   | Newest content date | Most recent dated post or report |
   | Public Business Profile | Primary category, review count, as shown publicly |
   | AI assistant citations | Manual and dated (`../references/ggms-template/13-ai-search.md` → "How to check", item 5) |

4. Record only what's visible. Never state or estimate traffic, rankings, lead volumes, ad spend or other private numbers, and never use the client's GA4 to describe a competitor.
5. Compare the client against the matrix and pick up to 3 next steps, each tied to a gap row in `60-buildout-strategy.md` → "3. Gap check: what's missing for this client".

## Quality checklist
- Every cell has a source URL and a read date, or "not seen".
- Competitors match the client's area and client type.
- AI citation checks are labelled as a snapshot, not a measurement.
- Recommendations are original pages for the client, not copies of a competitor's.

## Output
- The matrix, then a table: **Client has / Missing / Next 3**, saved in `../templates/session-report.md` under "Recommendations and plans handed over".
- One `../templates/finding.json` per gap, worded so it feeds the gap check in `60-buildout-strategy.md`.
- For a full audit, or when the client wants it written up, the matrix and gaps go in the Findings of `../templates/audit-report.md` instead.

## Done when
Every matrix row is filled for every competitor with a dated source, each gap has a finding, and the client has up to 3 next steps they can approve.

## Never
- Submit a form, register, or pose as a buyer or seller on a competitor's site.
- Scrape or bulk-crawl a competitor's site (`../shared/efficiency.md`).
- Copy a competitor's text, photos or page structure.
- Open another GGMS client's admin, CRM or data.

## Read
`../shared/research.md`, `../shared/evidence.md`, `../shared/browser-operations.md`.

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
