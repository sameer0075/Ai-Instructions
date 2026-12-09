# Google Tag Manager Intelligence — Optional GTM MCP Integration

## On a GGMS template site
The site loads the client's own GTM container (Site Settings → Website → Connections → Google tracking ID, `GTM-…`), built from the GGMS standard container that the client's marketing person or GGMS imports. Every page load and consent choice sends `ggms_consent`; the client's other tags must fire on `ggms_consent` = `granted` or use GTM consent checks. Events, report paths and what SI reads: `../references/ggms-template/70-performance.md`; setup steps and who does each: `../references/ggms-template/71-tracking-setup.md`. SI never edits, imports or publishes a container.

## Objective and boundary
Analyze existing Google Tag Manager (GTM) web/server containers, tags, triggers, variables, workspaces and published versions to support reliable GGMS measurement without making unapproved tracking changes. **The default is read-only inspection.** A GTM MCP connection is optional and must be independently connected and authorized. A Skill ZIP cannot install or authenticate the server.

## Source and provenance
- Stape open-source repository: https://github.com/stape-io/google-tag-manager-mcp-server
- Clone URL (same repository): https://github.com/stape-io/google-tag-manager-mcp-server.git
- Stape setup guide: https://stape.io/blog/mcp-server-for-google-tag-manager
- Hosted MCP endpoint documented by Stape: https://gtm-mcp.stape.io/mcp
- Stape publishes hosted OAuth and local CLI configurations; its repository includes `skills/google-tag-manager/`, which is **not automatically installed** by the GGMS Skill.
- Third-party Stape integration, **not** an official Google Analytics or Google Tag Manager MCP product. Verify updated documentation and tool inventory before deployment.

## Access, tenancy and privacy
1. Discover whether the GTM MCP server is actually connected in **this** AI runtime. Confirm the correct client Google account, GTM account ID, web/server container IDs, workspace, environment and site domain. Do not query or report another client’s GTM data.
2. Request clear approval for connecting GTM, including any disclosure that hosted mode sends GTM API traffic through Stape's service. Use least-privileged Google account permissions. Avoid broad GTM publish/admin access where possible; avoid permission-management tools.
3. Prefer a local CLI when client or GGMS policy prohibits GTM configuration data traversing Stape's hosted server. Treat both hosted and local implementations as third-party software and review updates/security appropriately.
4. Never store tokens, API secrets, refresh tokens, service account JSON, data-layer payloads containing personal data, or raw customer identifiers in Skill documents, reports, screenshots or client profiles.
5. GTM connector availability is optional and cannot be assumed in Claude Desktop/Cowork, ChatGPT, Gemini or Cursor merely because the Skill is installed. Test per environment.

## Inspection workflow
1. Clarify question: audit tracking, diagnose missing GA4 events, evaluate duplicate firing, inspect web vs server containers, or prepare a proposed change.
2. Enumerate only the approved account/containers/workspaces. Read current **published** container version and active workspace separately. Capture container IDs, version IDs, workspace IDs, retrieval time and permissions.
3. Inspect necessary tags, triggers, variables, consent/consent-mode settings, and configuration dependencies via available *read* tools. Do not assume specific tool names without discovery; Stape's repository documents a changing tool surface.
4. Map verified GTM components to website events and GA4 using observed configurations. Distinguish: GGMS email-first partial registration, completed registration, lead created, form submission, IDX activity, and downstream CRM milestones. Never treat similarly named events as equivalent without validated mapping.
5. Where permitted, correlate with browser/tag-preview verification and read-only GA4 reports. GTM configuration is not evidence that a tag actually fired; browser validation is not evidence that GA4 received or attributed the event. Use test data and consent-aware inspection.
6. Report findings, expected business impact, evidence, unresolved unknowns and recommended changes; use `../templates/gtm-tracking-audit.md`. Avoid full-container dumps; paginate/minimize queries.

## Changes and prohibitions
- Default **no create/update/delete** operations, even though Stape's MCP tools include write functionality.
- If a user requests a GTM configuration fix: produce a separate change plan identifying exact account/container/workspace, current version, tags/triggers/variables affected, dependency and consent implications, rollback/export plan, validation criteria, and owner/approver. An explicit user request alone does not grant execution permission.
- **No GTM publishing, version deployment, user permission changes, container/account deletion, or unreviewed production tracking modifications through GGMS Site Intelligence.** Route deployment to authorized GGMS staff using existing GTM review/approval processes.
- If a separately authorized workflow later allows staging/workspace edits, it requires independent scope and tests. Do not claim this Skill grants that capability. Never silently alter Google Ads, Meta Pixel, GA4 key events, server-side tags, or consent configuration.
- If only an overprivileged connector is available, restrict AI behavior to reads and disclose that the tool credentials themselves may still permit writes; instructions are not a security boundary.

## Handoffs
- **Data Analyst**: measurement inventory and discrepancies; GA4 MCP is authoritative for reported GA4 metrics, GTM for configuration.
- **Conversion Optimizer + CRM Intelligence**: verify the GGMS partial/completed-registration journey and event naming, without conflating CRM lead creation with GA4 key events.
- **Marketing Content** (`../specialties/marketing-content.md`): compare configured conversion tags with the client's ad goals, without changing campaigns.
- **Website Builder/Performance**: avoid changing GTM snippets, consent triggers or loading behavior without tracking owner sign-off.
- **Quality Assurance**: verify end-to-end tracking with authorized test traffic, establish source/version and note unverified steps.
- **Server load** (`efficiency.md`): bounded reads; no simultaneous broad GTM and GA4 exports.

## Output contract
Include site and GTM account/container/workspace IDs, published vs draft version, evidence/time, configured versus observed state, GTM↔GA4↔CRM mappings, privacy/consent implications, findings, proposed remediation, approvals, and unverified assertions.
