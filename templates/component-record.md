# GGMS Component Record

> Complete after creating or materially updating a website component. Use `Unknown`, `Not applicable`, or `Pending verification` when necessary; never invent configuration details.

## Record metadata
- **Component ID:**
- **Component name / type:**
- **Client / authorized site / environment:**
- **Owner / AI platform:**
- **Created / updated (ISO date):**
- **Documentation revision:**
- **Change summary:**
- **Documentation status:** `saved` / `export_only`

## 1. Built component and purpose
- **Objective:**
- **What was built or changed:**
- **Visitor/business behavior:**
- **Affected pages or site areas:**
- **What was intentionally left unchanged:**

## 2. Implementation mapping
- **Elementor templates (names and IDs):**
- **Elementor widgets (names and IDs):**
- **ACF field groups / field names:**
- **GGMS IDX widgets, functions, query parameters:**
- **WordPress objects, plugins, external integrations:**
- **Confirmed source of truth for each dynamic element:**

## 3. URLs, settings, dependencies, editing
- **Public URL(s), draft URL(s), internal location(s):**
- **Relevant settings (non-secret only):**
- **Template inheritance and global dependencies:**
- **Inbound/outbound dependencies and related components:**
- **Tested editing tool / procedure:**
- **Editing methods not yet tested:**
- **Fork or site-only addition:** No / Fork by copy (`Client – <original name>`) / Fork by override (Additional CSS block) / Site-only addition (`client_…`)
- **Website → Customizations line (forks and site-only additions):** the line as saved in Site Settings → Website → Customizations, ending `· undo U<n>`
- **Undo log ID:** `U<n>` (the snapshot: the exact CSS block for an override; the original's name, ID and both templates' display conditions for a copy; what was created for an addition)
- **Original template and switch back:** the original's name and ID, which stays unchanged; how to switch back

## 4. AI edit boundaries
| Element or scope | Classification | Rationale / actual permission evidence |
| --- | --- | --- |
| | `safe_draft_edit` / `live_save_with_approval` / `approval_required` / `fork_copy` / `fork_override` / `template_original` / `protected` / `unknown` | |

- `safe_draft_edit`: a draft or unpublished revision; the published page doesn't change.
- `live_save_with_approval`: saves go live at once (Site Settings, terms, menus, published posts, display conditions, Rank Math page fields): old value in the undo log first, the admin's approval, checked after saving.
- `approval_required`: publishing, or any change that needs the admin's approval or a typed confirmation.
- `fork_copy` / `fork_override`: changed only through an acknowledged fork, a `Client – ` copy or a scoped Additional CSS override, recorded in Website → Customizations with its undo ID.
- `template_original`: a GGMS template original (Elementor templates and components, global classes, variables, kit settings, kit, header or footer Custom CSS). Never edit it in place; the one allowed change is switching its display conditions off for an approved copy.
- `protected`: off-limits even with approval (`../references/ggms-template/01-rules.md` → "Off-limits even with approval"): `ggms_` structure, GGMS IDX internals and widgets, the `GGMS site scripts` global widget, Rank Math site-wide settings, and hiding or weakening compliance elements.

## 5. Tests, evidence and unresolved questions
| Test / claim | Status | Evidence / source | Environment / date | Next action |
| --- | --- | --- | --- | --- |
| | `verified` / `observed_not_tested` / `inferred` / `pending` / `failed` | | | |

- **Known limitations:**
- **Assumptions requiring GGMS validation:**
- **Rollback / recovery notes, if edited:**
- **Related records / QA findings:**
- **GGMS review required:** Yes / No — details
