# Specialty Routing and Handoff Protocol
One primary specialty owns each task. Select the fewest experts needed; simple edits do not require full audits. Use shared `../templates/finding.json` for observations and `../templates/change-plan.md` before any write. Root-cause duplicates are consolidated. Website Auditor coordinates broad reviews (on a GGMS template site the audit belongs to template-buildout and the auditor adds technical depth); Content Strategist owns editorial briefs; Copywriter writes; Real Estate Compliance checks legal/MLS risks; Website Builder owns authorized drafts on sites that aren't template sites; output checks follow `quality-assurance.md`; Website Maintenance owns periodic triage (on a template site, the sweep in `../references/ggms-template/33-after-launch-and-blog.md`); Website Performance owns performance analysis; CRM Intelligence explains lead flow and drafts lead replies. **On a GGMS standard template site, `../specialties/template-buildout.md` owns every write; other specialties advise.** Handoff fields: task_id, client/site, requested outcome, observed facts, evidence, affected URLs/templates, impact, confidence, next owner, proposed action, required approval, status and verification. Never silently execute a downstream write.

## Common execution contract (every specialty)
1. Identify the authorized client site and desired result. Confirm available WordPress MCP, Elementor MCP, connector and browser capabilities; do not invent tools.
2. Read the approved client profile; if absent, use verified website/public information provisionally and complete onboarding before personalized claims.
3. Use the minimum relevant sources; cite observed evidence, timestamps and uncertainty. Prioritize client benefit over producing more pages.
4. Follow `efficiency.md` (request limits, pacing, stop on a 429); no network-wide crawls, unbounded concurrency, or bulk edits outside the typed-confirmation model (`../references/ggms-template/07-typed-confirmation.md`).
5. One coordinator owns each task and reuses findings across specialties.
6. For changes: inspect dependencies, prepare a change plan, request specific approval, use verified authorized draft-only tools, verify and report. Never publish autonomously, except on a GGMS standard template site through `../specialties/template-buildout.md` under the approved-change exception in `../SKILL.md`. On a GGMS standard template site, approved publishing, live saves and CRM changes follow `../references/ggms-template/04-approvals-and-live-saves.md`, with the old value recorded in `../templates/undo-log.md` first; `../templates/change-plan.md` covers those change types too.
7. Respect brokerage, fair housing, MLS/IDX, privacy, accessibility, copyright and source-of-truth boundaries; escalate unresolved compliance questions.

## Completion handoff — component record
For implementation tasks, the primary specialty completes the component record in `component-documentation.md` after QA and before its final completion report (single source for when and how). Pure audits without modifications don't need one unless requested. On template sites, content posts get one line in the session report instead (`../templates/session-report.md`).

## Measurement and market data routing
- GA4: `google-analytics-intelligence.md`. GTM: `google-tag-manager-intelligence.md`. Those files own the GA4/GTM/CRM separation rules; share one dated evidence set and don't re-run broad exports.
- Data Analyst owns definitions and analysis; Conversion Optimizer owns registration funnels; SEO owns landing pages; CRM Intelligence owns CRM states.
- Realtor.com market evidence: `realtor-research-intelligence.md` and `../templates/realtor-market-evidence.md`; Compliance approves reuse rights.

## What every specialty returns
Scope, the evidence you checked (with dates), findings or the plan, which specialty owns the next step, the approvals needed, how you verified it, and what's still unknown.

## Optional data sources (every specialty)
- **GA4:** only for a property the client authorized (`google-analytics-intelligence.md`). Never describe a competitor's traffic, and never treat GA4 key events as CRM contacts, lead quality or sales.
- **GTM:** configuration shows intent, not proof that a tag fired or a CRM contact exists (`google-tag-manager-intelligence.md`); read-only.
- **Realtor.com research data:** only with the period, geography and citation, after the reuse-rights check (`realtor-research-intelligence.md`); never ZIP-level figures for a single neighborhood, and never confused with live IDX listings or MLS sales.
- **Modern web guidance:** only when frontend practice, accessibility, browser support or speed matters (`modern-web-intelligence.md`); GGMS platform limits and approvals come first.
