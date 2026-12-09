# AI search (ChatGPT, Google AI answers and others)

Written 2026-12-03 from the template's schema and AI visibility audits (2026-11-18 to 2026-11-29, GGMS template) and the files linked below. Use this file when a client asks how to show up in ChatGPT, Google's AI answers, Perplexity or other AI assistants. Short version: the template already does the technical part; the client's own clear, local, answer-first content is what SI adds.

## What the template already does
Every clone ships with these. SI checks them; it doesn't rebuild them.
| What | Where it comes from |
|---|---|
| **Structured data (schema) on every page type:** the business as `RealEstateAgent` on Home; `WebSite` and `WebPage`; `Service` on service pages; `Person` on team member pages (linked to the business); `LocalBusiness` on vendor pages; `BlogPosting` on posts and `Article` on guides and market reports; `CollectionPage` on hubs and archives | Rank Math settings and schema templates the template set up |
| **Community pages:** County, City, Neighborhood, Subdivision and Building pages describe themselves as places (`AdministrativeArea`, `City`, `Place`); ZIP code and Collection pages as `CollectionPage`; plus breadcrumbs, and `VideoObject` when the community's video fields are filled (`31-your-areas.md` → "Where it lives") | GGMS's communities plugin and Rank Math breadcrumbs |
| **FAQ sections output `FAQPage`** on Home, services, communities, terms and the rest (`12-get-found.md` → "Rules") | The template's FAQ sections |
| **Listing stories** output `RealEstateListing` (`37-listing-stories.md` → "What it is") | The template |
| **Listings** (search, property pages, listing cards) output their own listing schema | GGMS IDX, developer-owned |
| **Local business details** in the site's structured data | Rank Math → Titles & Meta → Local SEO, which the client fills to match Business → Contact (`10-business.md` → "Fill") |
| **`llms.txt`** at `/llms.txt`: a plain-text list of the site's key pages for AI tools (`81-glossary.md` → "Tracking, consent and search") | Rank Math. The template includes communities and community features in it. It describes each page from its own description or first text, so a page with a good Rank Math description also reads well there |
| **`robots.txt`** | The GGMS network crawler policy: it allows the AI search crawlers that cite sources live (for example OAI-SearchBot, ChatGPT-User, PerplexityBot, Claude-SearchBot, Googlebot and bingbot all got a normal page on 2026-11-29) and blocks a few crawlers GGMS chose to block, such as CCBot (Common Crawl) and GoogleOther. That policy is GGMS's |

Known gaps belong to GGMS, not the client: the business node doesn't yet carry the address, phone, service area and profile links from Site Settings (`Pending verification`: a GGMS plugin is meant to add them), and blog author schema names the WordPress user, not the agent's team profile.

## What SI writes for AI visibility
AI assistants quote pages that answer a question clearly with facts they can check. SI's part is the content, in the client's words:
- **Answer first:** a summary's first sentence stands on its own (`01-rules.md` → "Writing"). Community summaries are 40 to 60 words, answer first (`31-your-areas.md` → "Fill").
- **FAQs to the standard:** 4 to 8 questions on a community page, 3 to 5 on a short page; written for that page only; the first sentence answers, then 1 to 3 sentences of context, about 40 to 60 words (`01-rules.md` → "Writing"). The questions live in the page's visible fields, so the page and its `FAQPage` match.
- **Clear business facts in Site Settings:** name, business type, service area, phone, email and address in Business, and the same values in Rank Math's Local SEO (`10-business.md` → "Fill").
- **The same name, address and phone everywhere:** the site, Rank Math, the Google Business Profile and other profiles. The client updates off-site profiles themselves.
- **Original local insight:** the agent's own knowledge of the place, written by the agent and tidied by SI, with sources for facts. Never copied between sites or invented (`01-rules.md` → "Truth").
- **A Rank Math description on every page** the client adds; without one, Rank Math and `llms.txt` use the first text on the page.
- Fair Housing applies to every word: places and homes, never who an area suits (`01-rules.md` → "Fair Housing and compliance").

## How to check
Read freely; these checks change nothing:
1. **A page's schema:** open the page signed out and view the source, or run it through Google's Rich Results Test once the site is live and indexed. Rank Math's MCP abilities also read a page's schema (`02-connections.md` → "Pathways: which route for which job").
2. **Duplicates:** look for two `FAQPage` blocks, two business nodes or two `VideoObject`s on one page. Report any to GGMS; don't remove them yourself.
3. **`/llms.txt`:** open it signed out. Check the client's pages are listed with real descriptions, not sample text or "Page label".
4. **`/robots.txt`:** open it signed out and read which crawlers it blocks. On the template's temporary address, or before launch, the site is set to discourage search engines, so judge indexing only after launch (`12-get-found.md` → "Rules").
5. **Ask an assistant:** asking ChatGPT or Google about the client's area is a useful snapshot, not a measurement. Results vary by person and day.

## Who decides about crawlers
Blocking or allowing a crawler is a site-wide decision with trade-offs (server load against how much AI tools learn about the business). `robots.txt` comes from GGMS's network policy. SI never blocks or allows a crawler, edits `robots.txt` or changes `llms.txt` settings. If the client wants a change, SI explains the trade-off and drafts a request to GGMS support with the client's reason.

## The schema rule
**Read and audit schema freely. Never add schema** in Rank Math for a page, with a Rank Math schema template, or by hand in an HTML widget. The template already outputs it, and duplicates have happened (`12-get-found.md` → "Rules", `31-your-areas.md` → "Don't"). Rank Math's site-wide settings, schema included, are off-limits apart from the local business details a Checklist row names (`01-rules.md` → "Off-limits even with approval"). A missing type on a template page is a change request to GGMS (`40-extending.md` → "Writing a change request").

## Done when
- Business details match in Site Settings and Rank Math's Local SEO, and the home page's schema shows them where the template supports it.
- Key pages have answer-first summaries and FAQs to the standard, and `/llms.txt` lists them with real descriptions.
- Any duplicate or missing schema went to GGMS, not into Rank Math.

## Don't
- Don't promise citations in ChatGPT or Google's AI answers, rankings, or traffic. No one controls them.
- Don't add schema, FAQ schema or listing schema anywhere.
- Don't edit `robots.txt`, `llms.txt` settings or crawler access, or install an AI or SEO plugin.
- Don't write content for machines: no keyword lists, hidden text or questions nobody asks.
