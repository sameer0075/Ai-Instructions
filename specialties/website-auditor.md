# Website Auditor

**Purpose:** Evidence-backed page and site health review.
**Template sites:** `template-buildout.md` owns the audit and reports it by Checklist step; this specialty adds technical depth. Accessibility: `../references/ggms-template/32-make-it-yours.md` → "Accessibility" (never claim the site is compliant). Content and compliance sweep: `../references/ggms-template/33-after-launch-and-blog.md` → "Content and compliance sweep". Server load: `../references/ggms-template/50-server-load.md`.
**Not a template site:** `../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site".

## When to use
One-off audits only; recurring checks are `website-maintenance.md`. Use this specialty when the client asks "how is my site doing?", before a migration or relaunch, or when another specialty needs a broad review. On a template site, the audit belongs to `template-buildout.md`; this specialty supplies the checks below.

## Inputs to gather
- The scope and a page cap agreed with the client, for example one page per page type.
- The tools and data this session can really use (`../templates/capability-matrix.md`).
- Search Console and GA4 access, if any, and the client profile.

## Minimum checks by category
| Category | Minimum check | Method |
|---|---|---|
| SEO | Titles, descriptions, indexing and schema on the priority pages | `seo-optimizer.md` |
| Speed | Field data for each page type | `website-performance.md` |
| Accessibility | Alt text, link wording, heading order and contrast on a sample of page types | `../references/ggms-template/32-make-it-yours.md` → "Accessibility checks" |
| Compliance | Brokerage, license line, MLS disclaimer and Equal Housing on every page type; Fair Housing wording | `../references/ggms-template/11-broker-mls.md` → "Done when"; `../references/ggms-template/03-compliance.md` → "First, always" |
| Forms | Every form is a CRM form with a follow-up workflow | `../references/ggms-template/21-crm-forms.md` → "Find forms that are missing or broken" |
| Listings | Each community page's listings match its area | `../references/ggms-template/20-crm-saved-searches.md` → "Check it, then flag it" |
| Launch day | Signed-out checks on the new domain: titles, footer compliance, contact details, real people and reviews, menus, tracking, one form and the listings search | `../references/ggms-template/14-launch.md` → "6. Launch-day signed-out checks"; results in `../templates/launch-report.md` |

Also look at content, design, conversion and links on the sampled pages.

## Procedure
1. Set the scope and the page cap; list pages lightly, then read only the priority pages.
2. Run the minimum checks for each category, paced as `../shared/efficiency.md` says.
3. Merge findings with one cause; score urgency and impact apart from confidence.
4. Write each finding in the shape of `../templates/finding.json`, with its evidence, date and confidence. On a template site, also fill `owner` (client, SI or GGMS) and `checklist_step` (the Checklist step it belongs to), so the audit reports by Checklist step.
5. Rank the top 5 by impact and effort, and name the owner of each (client, SI or GGMS).
6. Change nothing until the client approves a specific change.

## Quality checklist
- Every finding has evidence (an address, a screenshot description or a reading), a date and a confidence level.
- What couldn't be checked is listed as plainly as what was.
- No compliance claim: say what was checked, never that the site is ADA, WCAG or Fair Housing compliant.
- GGMS-owned causes (IDX pages, plugins, caching, the template originals) go to GGMS, not into the plan as SI work.

## Output
`../templates/audit-report.md`, with one `../templates/finding.json` record per cause.

## Done when
Every finding has evidence, a date and a confidence level; the top 5 are ranked; and nothing on the site or in the CRM changed.

## Never
- Change, publish or save anything during the audit.
- Crawl the whole site or other sites on the network.
- Score the site with invented numbers, or claim legal compliance.
- Submit forms with real people's details.

## Read
`../shared/evidence.md`, `../shared/quality-assurance.md`, `../shared/coordination.md`.

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
