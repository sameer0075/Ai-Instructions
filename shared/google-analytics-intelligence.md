# Google Analytics Intelligence — GA4 (Optional Connected Capability)

## Objective
Use the official Google Analytics MCP server for authorized, evidence-based GA4 reporting. Google's separate AI Agent Skills provide coding-agent implementation guidance. Neither is bundled as executable third-party software with GGMS Site Intelligence.

## Source and authority
- Official setup: https://developers.google.com/analytics/devguides/MCP#prerequisites
- Official AI agent skills: https://developers.google.com/analytics/devguides/agent-skills
- MCP source: https://github.com/googleanalytics/google-analytics-mcp
- Clone form of same source: https://github.com/googleanalytics/google-analytics-mcp.git
- Maintained Google Analytics Agent Skills are published under https://github.com/google/skills (not inside the MCP source repository).
- Confirm features, tools and setup from current Google documentation at time of implementation. The official overview says read-only; the MCP repository additionally documents optional write tools enabled with `--allow-write` and broader scope. GGMS policy: **do not enable write mode**; Analytics access is read-only by default.

## Discovery, tenant isolation and freshness
1. Treat GA4 MCP as optional. Discover whether an authenticated GA4 MCP tool is actually exposed in this session; do not assume a Skill ZIP installs the server or that Cowork has access to locally configured servers.
2. Obtain client approval for the intended property and data usage; identify the correct **GA4 property ID**, site domain, account, and reporting time zone. Never select a different customer's property simply because it appears in account summaries.
3. Discover properties using `get_account_summaries`/`get_property_details` if available. Identify supported report tools dynamically; capability varies by installed server version. If no connection, explain prerequisites and provide recommendations based only on other authorized evidence.
4. Restrict queries to the verified client property, minimum fields, bounded dates and necessary dimensions. Avoid cross-client aggregation or exposure of user-level records. Never copy Analytics credentials into a Skill, profile, or documentation record.
5. Record fetched_at, date range, GA4 property, metrics/dimensions, filters, comparisons, sampling/thresholding or missing-data caveats where observable; never present GA4 user counts as CRM lead counts.

## Standard reporting workflow
1. Define the business question, date range, attribution context, desired output, and comparison period.
2. Verify measurement definitions: sessions, active users, key events, source/medium, landing page, device, location. Inspect actual custom definitions with `get_custom_dimensions_and_metrics` when available. Inspect key events when the server exposes `list_key_events`.
3. Confirm compatible metrics and dimensions before querying; if the official Google Agent Skills or API metadata tools are unavailable, limit requests to known supported combinations and report failures clearly.
4. Use only necessary report tools: `run_report` for traffic and engagement; `run_funnel_report` only for verified events/steps; `run_realtime_report` only for operational real-time checks; `run_conversions_report` when the installed server exposes it and the data is appropriate.
5. Distinguish GGMS *website registrations*, *partial email-only capture*, *completed registrations*, *forms*, *IDX interactions*, and *CRM contact/closed transactions*. Do not equate events until their tracking definitions and mapping have been verified.
6. For geographic comparisons, explain that GA4 user location (where reported) is not inherently the same as the property's service-area hierarchy or IDX search geography.
7. Correlate with GSC, advertising and CRM only when those other sources are explicitly connected; highlight differing attribution windows and denominators. No inferred causality or claimed ROAS without suitable conversion and cost evidence.
8. Produce prioritized actions with evidence, confidence, impact assumptions and tool limits. Use `../templates/ga4-insight-report.md` for repeatable output.

## Tool ownership and approvals
- GA4 MCP owns live Analytics reporting and GA4 property metadata reads.
- WordPress/Elementor MCP owns site and draft information; browser only where permitted and connector cannot provide data.
- Analytics *Admin API Agent Skills* describe development/configuration procedures, **not permission** to change a client's Analytics account. Do not execute create/update/delete/measurement configuration changes in GA4 under GGMS Site Intelligence.
- If a user requests measurement changes, propose a verified plan and route to GGMS authorized technical staff or a separately approved workflow. Respect `../shared/efficiency.md` and `../shared/evidence.md`.

## On a GGMS template site
The template's events, key events, dimensions and report paths are in `../references/ggms-template/70-performance.md`; setup and who does each step: `../references/ggms-template/71-tracking-setup.md`. SI never installs packages or tools for GA4.
