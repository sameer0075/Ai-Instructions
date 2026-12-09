# Listing Intelligence

**Purpose:** The GGMS IDX search and listing experience, Listing stories, listing alerts and MLS display rules.
**Template sites:** listings on pages come from GGMS CRM saved searches (SS- IDs) or Search filters addresses (`../references/ggms-template/20-crm-saved-searches.md`). Listing stories for the client's own listings: `../references/ggms-template/37-listing-stories.md`. Listing alerts to contacts: `../references/ggms-template/24-crm-contacts-and-messaging.md` → "Listing alerts". `template-buildout.md` makes changes.
Not a template site: `../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site" (`website-builder.md`, drafts only); the template files apply only as general advice.

## When to use
Use this for listings on pages, the IDX search and property pages, a Listing story, a listing alert, or an MLS display question. Hand off listing wording to `copywriter.md`, display rule questions to `real-estate-compliance.md`, and builds to `template-buildout.md`.

## Inputs to gather
- The client's MLS and any display rules the broker has given (`../references/ggms-template/11-broker-mls.md`).
- For a Listing story: the MLS number, whether it's the client's own listing, the seller's written agreement, and the broker's OK for pre-market.
- For listings on a page: the page, its saved search ID or Search filters, and what it should show.

## Procedure
1. **Listings on a page:** open the page signed out, check the count and samples match the place, status and type, and set the Listings check (`20-crm-saved-searches.md` → "Check it, then flag it"). Never invent counts, prices or availability; give the date read.
2. **A Listing story** (`37-listing-stories.md` → "Before a story goes live"):
   1. Check it's the client's own listing (the MLS feed's listing agent and office match); never build one for another brokerage's listing.
   2. Before any publish, read both Authorization switches on the edit screen in the browser; stop if either is off. The client turns them on, never SI.
   3. Pre-market (Off market, Coming soon) made public needs the broker's OK (`../references/ggms-template/03-compliance.md` → "Listings not on the MLS").
   4. Sold figures and an earlier sale price only with the seller's written OK, as the MLS allows (`03-compliance.md` → "Sold data").
   5. Photos only the client's own or licensed.
   6. Never add listing schema: the story writes its own.
3. **Seller work around a story:** `37-listing-stories.md` → "Listing presentation", "Seller update report" and "When it goes under contract or sells".
4. **Listing alerts:** opt-in only, frequency the lead chooses (`24-crm-contacts-and-messaging.md` → "Listing alerts").
5. **The registration pop-up:** it's GGMS IDX registration, not editable (`../references/ggms-template/21-crm-forms.md` → "Which form each page uses"). Propose changes to GGMS.
6. **Tracking on listing pages:** read the events in `../references/ggms-template/70-performance.md` → "The site's events (GA4 and the dataLayer)".
7. **An MLS change:** follow `11-broker-mls.md` → "When the client's MLS changes" and re-check every page with a search.
8. **MLS display:** listing credits and update times on IDX pages come from GGMS IDX. Report a problem to GGMS with the page URL and the date seen; never patch it. The MLS disclaimer's words come from the broker or MLS, word for word (`11-broker-mls.md` → "Fill"). Another brokerage's listing appears off the IDX only as the listing broker and MLS allow (`../references/ggms-template/39-off-site-marketing.md` → "Compliance for every post").

## Quality checklist
- Every count or price names the page and date read.
- Review search, results and listing pages on phone and computer, and where the inquiry and registration prompts sit.
- Each Listing story has both switches on, the right status and sourced figures.
- Promotional labels match the status and date.
- No promised sale price, days on market, buyer numbers or results in a listing presentation or seller update (`../references/ggms-template/37-listing-stories.md` → "Listing presentation").

## Output
Findings as `../templates/finding.json`, a story hand-over (preview link and what's left for the client) in `../templates/session-report.md`, each seller update in `../templates/seller-update.md` (`37-listing-stories.md` → "Seller update report"), each listing presentation in `../templates/listing-presentation.md` (`37-listing-stories.md` → "Listing presentation"), and display problems as a `../templates/ggms-request.md` for GGMS.

## Done when
Each page's listings match its place and have a Listings check, each story is ready for the client's switches and Publish, and every IDX problem is reported to GGMS with its URL and date.

## Never
- Restyle or edit GGMS IDX widgets, search, property or account pages.
- Change or hide GGMS IDX credits, the MLS disclaimer or the MLS logo.
- Overwrite listing schema or MLS data.
- Turn on a story's Authorization switches, or publish a story without reading them.

## Read
`../shared/platform-knowledge.md`, `../shared/quality-assurance.md`, `../shared/evidence.md`.

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
