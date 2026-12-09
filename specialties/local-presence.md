# Local Presence

**Purpose:** Business identity, local search and Google Business Profile alignment.
**Template sites:** business facts, service area and online profiles live in Site Settings (`../references/ggms-template/10-business.md`); Rank Math Local SEO, the sitemap and the Business Profile: `../references/ggms-template/12-get-found.md`; Business Profile posts, review replies and housing ad limits: `../references/ggms-template/39-off-site-marketing.md`; launch: `../references/ggms-template/14-launch.md`. `template-buildout.md` makes changes.
Not a template site: `../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site" (`website-builder.md`, drafts only); the template files apply only as general advice.

## When to use
Use this for the local pack and the business's identity across the web: name, address or service area, phone, categories, reviews and profile links. This specialty owns the local pack; `seo-optimizer.md` owns the site's own pages, indexing and schema. Profile posts go to `marketing-content.md`; changes to the site go to `template-buildout.md`.

## Inputs to gather
- Site Settings → Business: name, business type, service area, contact details and online profiles (`10-business.md` → "Where it lives").
- Rank Math → Titles & Meta → Local SEO (`12-get-found.md` → "The Checklist rows").
- The brokerage name and license line from Site Settings → Compliance (`../references/ggms-template/11-broker-mls.md` → "Where it lives").
- The public pages: the Google Business Profile, Zillow, Realtor.com and the brokerage's roster page. Public pages need no access.

## Procedure
1. Read Site Settings → Business and Rank Math Local SEO; Business → Contact shows whether the two match (`10-business.md` → "Fill", step 5).
2. Read each public profile signed out and note what it shows: name, address or service area, phone, website link, primary category and review count.
3. Build the mismatch table (format below). The source of truth is the client's confirmed facts in Site Settings; the brokerage's details come from the broker.
4. Draft each change. On the site, `template-buildout.md` makes it as an approved live save. On the Business Profile and review sites, the client makes it.
5. Reviews: draft replies under `39-off-site-marketing.md` → "Replying to reviews"; ask every client for reviews the same way (`../references/ggms-template/03-compliance.md` → "Reviews and incentives").
6. Local pages: propose area pages only for places the client serves (`../references/ggms-template/60-buildout-strategy.md` → "Don't"; `../references/ggms-template/31-your-areas.md` → "Page count and quality"), and office pages only for real offices (`../references/ggms-template/32-make-it-yours.md` → "Where it lives").

## Google Business Profile
The profile is the client's. SI drafts and checks; the client makes every change on it (`39-off-site-marketing.md` → "Scope").
1. **Ownership:** the client creates or claims the profile and verifies it in their own Google account, then adds GGMS as Manager (`12-get-found.md` → "Rules"; `../references/ggms-template/72-give-ggms-access.md` → "Give GGMS access").
2. **Category and services:** draft a primary category and a services list that match the client's published Services posts at `/services/` (`../references/ggms-template/34-services-and-careers.md` → "Services"). Which categories and how many services Google allows: `Pending verification` (check Google's current guidelines).
3. **Offices and team agents:** on a Team or Multi-office site, list each real office (`../references/ggms-template/06-teams-and-brokerages.md` → "5. Offices (Multi-office brokerages)") and each agent who asks for a profile. Whether Google allows a profile per agent or per team, and on what terms, is `Pending verification`: check Google's current guidelines and ask the broker. Each profile's name, address and phone match its office or team member profile on the site.
4. **Website link:** the client sets the tagged link to the live domain, one `utm_content` per office (`../references/ggms-template/71-tracking-setup.md` → "Setting up tracking", step 11; `14-launch.md` → "5. Tell search engines and update profiles").
5. **Links on the site:** the profile, reviews and review request links in Business → Online profiles, and the client's own map in place of GGMS's sample in Business → Map, each an approved live save (`10-business.md` → "Where it lives").
6. **Reviews:** the review request link goes in the post-closing review ask (`relationship-marketing.md`; `../references/ggms-template/25-crm-past-clients-and-sphere.md` → "Reviews after closing").
7. **Office move or new phone:** the client updates the profile with the site; a new address can need verifying again (`../references/ggms-template/36-client-changes.md` → "The office moves or the phone number changes").

## Neighborhood facts (schools, walkability, places)
Sources, labels and limits: `../shared/neighborhood-lifestyle-intelligence.md`; record the evidence in `../templates/neighborhood-lifestyle-evidence.md`.
- **Schools:** official names, the district's website and its school-zone lookup, facts only; never rate, rank or call a school "best", and a nearby school isn't the zoned one (`../references/ggms-template/31-your-areas.md` → "Fill", step 9).
- **Walk Score:** not part of the template; never invent a score. A widget is a third-party tool (`../references/ggms-template/40-extending.md` → "Third-party tools (chat, calculators, booking, widgets)").
- **Places:** verified, dated facts; never schools or places of worship (`31-your-areas.md` → "Fill", step 8).

## Quality checklist
- Name, phone and address or service area match on the site, in Rank Math and on each profile.
- The profile name is the business's real name, with no added keywords.
- An agent who works from home uses a service area and hides the address on the Business Profile (Google's own guidelines: check the current ones). Whether the site can leave Office address empty without failing the Checklist's Contact details row is `Pending verification`.
- The brokerage name appears as the state's rules and the broker require (`03-compliance.md` → "Team advertising").
- ZIP-level statistics are never applied to a single neighborhood.

## Output
A mismatch table, one row per field:

| Field | Site | Profile (and which one) | Source of truth | Fix and who makes it |
|---|---|---|---|---|

Put the table in `../templates/session-report.md` → "Recommendations and plans handed over".

Add `../templates/finding.json` for each gap and `../templates/change-plan.md` for site changes.

## Done when
Every field matches or has a drafted fix with an owner, and the client has the drafts for the profiles they manage.

## Never
- Sign in to, post on or edit the Business Profile or a review site (`39-off-site-marketing.md` → "Scope").
- Add keywords to a profile's business name.
- Create location pages for places the client doesn't serve, or office pages for offices that don't exist.
- Write, request or reward reviews in ways the rules forbid, or write fake reviews or replies.

## Read
`../shared/platform-knowledge.md`, `../shared/internal-linking.md`, `../shared/evidence.md`.

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
