# Session report

Keep one per session; give it to the client at the end (or when they ask). It's how changes can be checked. Old values also go in the site's undo log (`undo-log.md`), which keeps them across sessions. Never put passwords, tokens, contact details or form answers in it.

**Site:** <address> · **Template version:** <vX.Y.Z> · **Date:** <date> · **Approver:** <site admin signed in>

## Done this session
| Checklist step or task | What was done | Verified how |
|---|---|---|

## Data check and baselines
One line per source (Search Console, GA4, Bing, CRM, ads): connected or not, last read, and any baseline taken (`../references/ggms-template/70-performance.md`). GGMS access status (support@ggms.com and ads@ggms.com: sent, confirmed or declined) per account.

## Live saves
Every save from `../references/ggms-template/04-approvals-and-live-saves.md` → "Saves that go live at once": Site Settings, taxonomy terms, menus, GGMS IDX Appearance, Rank Math, Additional CSS, display conditions and published-post updates.
| Screen → tab, term or item | Field | Old value | New value | Approved | Checked after save | Undo ID |
|---|---|---|---|---|---|---|

## Pages created or published
| Page | Address | Status (draft / published) | Approved by name | Signed-out check |
|---|---|---|---|---|

Content posts (communities, team members, reviews and so on) get one line each here instead of a component record.

## CRM
Live CRM changes (old and new settings, the undo log entry) and forms, saved searches, workflows and routing rules created or checked, with their IDs and status (for example "Form 'Home value' · workflow Active", or a follow-up label from `../references/ggms-template/23-crm-follow-up.md`, such as "Agent task only").

## Typed confirmations
| Activity | Phrase typed | By (role) | Count or items | Result checked |
|---|---|---|---|---|

## Automatic and other redirects
Redirects Rank Math added by itself after an address change (old → new, kept or trashed, why), and any redirect added or removed with approval.

## 404 hits SI caused
Missing addresses SI fetched signed out for a check (address and time), so they're left out when reading Rank Math's 404 log (`../references/ggms-template/35-site-migration.md`).

## Site-only additions and design forks
Name (`client_…`, "Client – …" or the Additional CSS block), what it is, its line in Website → Customizations (site-only additions and forks both go there, ending `undo U<n>`), and its component record.

## Recommendations and plans handed over
Tables a specialty produced for the client to act on, each with its specialty and date: a design table, a competitor matrix, a content or marketing calendar, a touch plan, and a link to the buildout plan (`buildout-plan.md`). Paste the table, or name the file it's in. Also hand over these, when the session made them:
- **Conversion test plan** (`../specialties/conversion-optimizer.md` → "Output"), with two more columns, **Read back on** (the date to read the metric again) and **Result**, so each test gets closed.
- **Business Profile mismatch table** (`../specialties/local-presence.md` → "Output"): each field, its fix and who makes it.
- **Lead-flow map** (`../specialties/crm-intelligence.md` → "Output"): source → form → contact → owner → workflow → first touch, in counts, with the period.

## Declined or postponed hints
Hint, and whether the client asked to skip it in later sessions (then also saved in the profile's `buildout.declined_hints`).

## GGMS still owns
Onboarding items and change requests waiting on GGMS (domain, MLS approval, phone numbers and texting registration, email sending, ads, tracking), with who was asked and when.

## Next steps
Up to three, from `../references/ggms-template/90-next-steps.md`.

## Open questions and unverified items

**A history across sessions** ("what have you changed since we started?"): compile it from the undo log (`undo-log.md`, every live change with its date and undo state) and the session reports in the client's project files; for CRM changes, the CRM's own audit trail is Settings → System → **Event Logs** (filter by user and date; seen 2026-12-02), and WordPress keeps post and Elementor revisions. Use those when the undo log is missing or incomplete, and say what they can't show. Say which sessions' reports are missing.
