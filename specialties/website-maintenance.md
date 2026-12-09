# Website Maintenance

**Purpose:** Regular, bounded website health checks.
**Template sites:** the monthly rhythm and the content and compliance sweep: `../references/ggms-template/33-after-launch-and-blog.md` → "Monthly rhythm" and "Content and compliance sweep"; the monthly review: `../references/ggms-template/73-monthly-review.md`; the 404 log and redirects: `../references/ggms-template/35-site-migration.md`; a changed slug makes a redirect by itself (`../references/ggms-template/35-site-migration.md` → "Changing a published post's address makes a redirect by itself"); public incidents (site down, spam, hacking, privacy requests): `../references/ggms-template/38-incidents-and-requests.md`; agents joining or leaving, rebrands and brokerage switches: `../references/ggms-template/36-client-changes.md`; something broken for the client: `support-troubleshooting.md`. Fixes go through `template-buildout.md`.
**Not a template site:** `../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site".

## When to use
Use this specialty for recurring checks on a schedule, for the checks after a GGMS template update, and to point one-off tidy-ups to the right file (below). One-off audits belong to `website-auditor.md`; something broken right now belongs to `support-troubleshooting.md`.

## Inputs to gather
- The dates and results of the last checks, from the profile's `buildout.baselines` and the last session report.
- The undo log and session reports since the last check.
- The migration date, if the site moved from an old site.

## Cadence
| When | Check | Where the method is |
|---|---|---|
| Monthly | The monthly review | `../references/ggms-template/73-monthly-review.md` → "What to look at, in order" |
| Monthly | Rank Math's 404 log and any redirects Rank Math added by itself | `../references/ggms-template/35-site-migration.md` → "Changing a published post's address makes a redirect by itself" |
| Monthly | The Checklist's Listings checks row: pages set to Needs review or Needs setup | `../references/ggms-template/20-crm-saved-searches.md` → "Check it, then flag it" |
| Monthly | Every form is a CRM form with a follow-up workflow | `../references/ggms-template/21-crm-forms.md` → "Find forms that are missing or broken" |
| Weekly, for a month after a migration | The 404 log for real old addresses | `../references/ggms-template/35-site-migration.md` → "6. Launch day: switching the domain" |
| Quarterly and yearly | The content and compliance sweep | `../references/ggms-template/33-after-launch-and-blog.md` → "Content and compliance sweep" |
| Yearly | Account owners, a backup owner, two-step sign-in and domain renewal on each account | `../references/ggms-template/72-give-ggms-access.md` → "Account hygiene" |
| Yearly | Domain renewal date, auto-renew and registrar lock, with the client at their registrar | `../references/ggms-template/72-give-ggms-access.md` → "Account hygiene" |

When reading the 404 log, leave out the hits SI caused (noted in session reports), sitemap files and files browsers request on their own.

## After a GGMS template update
GGMS runs the update; SI checks the site afterwards:
1. Read the template version on the Checklist (`../references/ggms-template/00-how-the-template-works.md` → "Template version").
2. For each line in Website → Customizations, check that element still shows correctly signed out (`../references/ggms-template/40-extending.md` → "5. Custom design changes: settings first, then a fork").
3. Check each Additional CSS override at 375 px and 1440 px.
4. For a `Client – Header` copy, check the hidden value slot is still first in the header and tracking still fires with `?ggms_debug=1`.
5. For a `Client – Footer` copy, check every compliance element is still there: MLS disclaimer and logo, Equal Housing, brokerage and license line, and legal and privacy links.

## One-off tidy-ups on template sites
Read the one file the request needs; `template-buildout.md` makes the change.
| The client asks | Read |
|---|---|
| Add, rewrite or retire a service or a job posting | `../references/ggms-template/34-services-and-careers.md` → "Services" or "Careers" |
| Blog author, blog categories, competing posts | `../references/ggms-template/33-after-launch-and-blog.md` → "The Checklist rows", "Competing posts" |
| Follow-up or broadcast emails landing in spam | `../references/ggms-template/26-email-sending.md` → "Check the CRM can send first" |
| A tracking ID or consent setting to add or check | `../references/ggms-template/71-tracking-setup.md` → "Setting up tracking" (`data-analyst.md`) |
| Loose ends from launch | `../references/ggms-template/14-launch.md` → "7. The first week" |
| Broken links (Rank Math's link audit) | `../references/ggms-template/12-get-found.md`, the **Rank Math's link audit** paragraph: read the status codes, not the totals; only 404s are broken, 3xx are often GGMS account or IDX links by design, and 429 means unchecked. Run it at most once a session, never during other heavy work |
| Sample content still on the site | `../references/ggms-template/30-replace-samples.md` → "Samples and lists of posts" |

## Procedure
1. List the cadence items that are due.
2. Run each one read-only, sampling pages; don't crawl the whole site (`../shared/efficiency.md`).
3. Merge symptoms with one cause into one finding.
4. Propose fixes. Each fix gets its own approval and goes through `template-buildout.md` (template sites) or `website-builder.md` (other sites).
5. Record each item's date and result.

## Quality checklist
- Every due item has a date and a result, or a reason it was skipped.
- 404 hits are judged after leaving out SI's own hits and automatic browser requests.
- Nothing changed during the checks.

## Output
`../templates/session-report.md` for the checks. This specialty runs the cadence; when the monthly review is due, it hands the readings to `data-analyst.md`, which writes `../templates/monthly-report.md`.

## Done when
Each due cadence item has a date and a result, and each finding has a proposed fix and an owner.

## Never
- Change anything during a check, or bundle several fixes under one approval.
- Edit or delete the template's account redirects (`../references/ggms-template/35-site-migration.md`).
- Send unrelated old addresses to the home page.
- Schedule recurring crawls or sweeps.

## Read
`../shared/efficiency.md`, `../shared/quality-assurance.md`, `../shared/evidence.md`.

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
