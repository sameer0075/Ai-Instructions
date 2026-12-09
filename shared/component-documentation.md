# Component Documentation Protocol — Required on Component Completion

**Applies to:** any AI product that runs GGMS Site Intelligence; saving files depends on the tools the session has.

**Template sites:** write a component record only for a site-only addition, a fork (`../references/ggms-template/40-extending.md`), or a new form with its workflow (`../references/ggms-template/21-crm-forms.md`); content posts, settings saves and CRM changes go in `../templates/session-report.md` and the undo log instead.

## Trigger and scope
Whenever an AI finishes **building, configuring, materially changing, integrating, or validating a website component**, it must create or update that component's documentation before declaring the work complete. A component may be an Elementor page/template/section, widget, ACF field group, GGMS IDX integration, registration form/flow, WordPress configuration, reusable design element, or a related website feature. For small changes, update the existing component record rather than generating a duplicate. Read-only audit findings that make no change do not need a new component record, unless the user requests documentation.

## Required record — five categories
1. **What was built:** component name, purpose, user-visible behavior, scope, date, affected page(s), and what was actually changed.
2. **Implementation mapping:** Elementor templates and widget names/IDs, ACF field groups/field names, GGMS IDX widgets/functions/parameters, WordPress objects and other integrations **only when actually used or verified**. Mark absent/unknown explicitly; never invent identifiers.
3. **Locations and dependencies:** relevant URL(s) and path(s), settings and configurations, upstream/downstream dependencies, source-of-truth ownership, template inheritance, and the **tested** supported editing method (WordPress MCP, Elementor MCP, browser, manual). Avoid secrets/tokens and private customer data.
4. **AI edit boundaries:** classify as `safe_draft_edit`, `approval_required`, `protected`, or `unknown` (on a template site also `approved_live_save`: a live save the client approves under `../references/ggms-template/04-approvals-and-live-saves.md`, old value in the undo log first); give the reason. These labels are guidance only and do not supersede actual WordPress authorization. Global templates, IDX logic/schema, authentication and production settings are protected absent explicit verified authorization and workflow.
5. **Validation and uncertainty:** exact tests conducted, date, environment, result and evidence reference; distinguish `verified`, `observed_not_tested`, `inferred`, `pending`, and `failed`. Never call a feature tested simply because it was saved or visually described.

## Procedure
1. Inspect current site context using existing authorized tools, without excessive or repeated requests. Prefer an existing component record if available.
2. Record the five sections with the template at `../templates/component-record.md`. Use exact identifiers gathered from live configuration; do not guess.
3. Link to related component records, dependent templates and relevant existing QA findings. Cross-link without duplicating entire page snapshots.
4. Write/update the record to the project's **designated documentation repository or directory**, if a reliable file-writing tool and destination exist. Prefer human-readable Markdown, with a stable unique component ID, revision and `updated_at` date. Do **not** silently claim a persistent record if the AI environment cannot save files.
5. If persistent write is unavailable, output the full record in Markdown for the user to save/import; report `documentation_status: export_only` and the missing capability. Do not treat memory or conversation history as the only permanent archive.
6. Before concluding, provide a short component summary, location of saved file (or exported text), test status, unknowns, and any documentation gaps requiring GGMS review.
7. Subsequent modification must update the existing record, retain a change summary and avoid contradicting previous verified findings without new evidence.

## Source-of-truth and safety
- Actual WordPress, Elementor, ACF and GGMS IDX configuration remains authoritative. Documentation records what was observed; it does not change the source of truth.
- Comply with `efficiency.md` for bounded reads and `quality-assurance.md` for editing/verification.
- Do not download proprietary code, expose credentials, or publish private materials as a side effect of documentation.
- Treat GGMS IDX functionality, integration behavior and template inheritance as unverified until evidenced in the actual environment.
- Apply this procedure on **component completion**, not on every chat message. It should not trigger full-site inventories, mass auditing or repeated scans.
