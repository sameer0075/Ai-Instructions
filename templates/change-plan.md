# Change Plan
- Client/site / verified authorization:
- Page, current revision, and template dependency:
- Specific requested change and reason:
- Change type (draft / publish / live save / CRM change / fork):
- Old value and new value (each changed field, setting or CRM item):
- Typed phrase, if one is needed (the row in `../references/ggms-template/07-typed-confirmation.md`), or "none":
- Sources/evidence and compliance risk:
- WordPress vs Elementor MCP owner / available capabilities:
- Expected effect and preview location:
- Rollback/recovery method:
- Undo log ID (`undo-log.md`, recorded before a live save, publish, CRM change or fork):
- Client approval identity/time and exact scope:
- Approver name and role, as they stated it:
- Execution status and tool evidence:
- QA results (published page unchanged, desktop/mobile, links/forms, IDX/schema):
- Remaining uncertainty / GGMS support escalation:

## Fork (only for a fork)
From `../references/ggms-template/40-extending.md` → "5. Custom design changes: settings first, then a fork" and `../references/ggms-template/04-approvals-and-live-saves.md`.
- Element and where it shows:
- Settings checked first, and why none of them does it:
- Settings that stop controlling the element:
- Client acknowledgment (their words) and date:
- Route (`Client – ` copy, or Additional CSS override) and its phrase from the route table, or "none":
- Compliance elements kept (brokerage name, license line, MLS disclaimer and logo, Equal Housing, legal and privacy links), or "none in this element":
- Preview signed out at 375 px and 1440 px, no sideways scroll:
- Website → Customizations line (date, element, copy or Additional CSS, settings that no longer apply, approved by, how to switch back, undo log ID):
- Change request also offered (if every client could use it):

## Site-only addition (only for a site-only addition)
From `../references/ggms-template/40-extending.md` → "4. Site-only additions: the rules" and "Done when".
- Purpose, and who uses it (the client's words):
- Closest existing feature (`../references/ggms-template/40-extending.md` → "1. First, check what already exists") and why it isn't enough:
- Change request to GGMS offered (if every client could use it), and the client's answer:
- Names, all `client_…` (post type and its key, taxonomy, field group key `group_client_…`, field keys `field_client_…`):
- Page address, and checked free (opens a 404, not on the reserved list in "Names"):
- Fields, in fill-out order (label, field name, help text with an example, required or not):
- Page design from the site's `ggms-…` classes and `--ggms-…` variables only (no typed-in colours or fonts):
- FAQ (FAQ component, FAQ schema on), or "none":
- Rank Math values for the client to set (Titles & Meta, Sitemap Settings), or "none":
- Outside services (for example a map key the client owns) and privacy policy or consent impact, or "none":
- Menu change (only with the client's approval), or "none":
- Approved by (name and role, as stated) and date:
- Website → Customizations line (`<date> · site-only addition · <name> (client_ key) · <address> · what it's for · approved by <admin> · undo U<n>`):
- Undo log ID (`undo-log.md`, listing what was created):
- Component record link (`component-record.md`):

## Bulk change (only for a bulk change)
From `../references/ggms-template/07-typed-confirmation.md` → "Typed confirmation for sensitive activities" (the "Building the phrase" rules) and `../references/ggms-template/08-when-things-go-wrong.md` → "When something goes wrong".
- Items listed by name or ID (contacts: the count and the filter or tag only), with the count:
- Typed phrase built from that count (one per screen or post type), and who typed it (name and role, as stated):
- GGMS backup asked about before a typed-confirmation activity on many items (`../references/ggms-template/08-when-things-go-wrong.md` → "Security"), and the answer:
- Count rechecked after the change (reload, then compare with the list):
- If the batch stopped partway: which items succeeded (IDs), the failed item re-read, and where it continues (never re-run from the start):
