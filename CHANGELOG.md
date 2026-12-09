## 2.0.0 — 2026-12-03
- First major release (developed and tested as 1.6.0): everything below, hardened by blind tests 24–28 (361 acceptance tests and owner evals; 97.0% passed, no fails, in test 28) and five gap checks that added the marketing post, client change plan and incident record templates and a 500-prompt library.
- Design control: settings first (Site Settings, GGMS IDX settings), then an acknowledged fork (copy or Additional CSS override) recorded in Website → Customizations; header and footer layouts change only through an acknowledged `Client – Header` or `Client – Footer` copy; `ggms_` structure, IDX internals and plugins stay off-limits. CRM sign-in button is now Settings → Marketing → Websites → pencil (Edit in WordPress).
- Review fixes: template-site ownership in Dispatch and `shared/platform-knowledge.md`; the execution contract kept once in `shared/coordination.md`; one server-load source (`shared/efficiency.md`); slimmer `SKILL.md` with a load-on-demand table; new `11-broker-mls.md`, `12-get-found.md`, `23-crm-follow-up.md` and `templates/session-report.md`; approver, undo, reload-before-save and photo rules; "Done when" checks; internal GGMS files moved out of the client Skill.
- Added specialty `template-buildout.md` (17 client-facing specialties) and reference folder `references/ggms-template/` for sites cloned from the GGMS standard website template (v1.56.0 and later): template map, rules, connection check (WordPress admin through the CRM), Business setup, saved searches, forms and follow-up workflows, lead routing and distribution groups, Replace the samples, extending the site, server load, buildout strategy (ideal client, service area, community levels, gap check), performance (Search Console, Bing, GA4, GTM, Ads, Meta, CRM), GGMS resources with a check-latest rule, glossary, next-step hints.
- Draft-only policy: one exception for template sites (approved publishing by page, approved live-at-once Site Settings and term saves, approved `client_` additions and acknowledged design forks). The template's originals are never edited in place; `ggms_` structure, GGMS IDX internals and plugins stay off-limits.
- Every form is a GGMS CRM form with a follow-up workflow; SI finds missing or broken forms and checks sending readiness.
- Client profile `buildout` section; onboarding, CRM, listing, analytics, conversion and content specialties point to the template files; capability matrix, acceptance tests and prompts 251–500 added (271–500: 230 template and CRM workflow prompts in 17 topics).
- No new required connector, WordPress plugin, CPT or server workload.
- Gap review (2026-12-03): new specialties Support and troubleshooting and Marketing content (19 in all); generic specialties rewritten with template pointers and no repeated boilerplate; dispatch routes every template topic to one file; rules split into `01-rules.md` (index), `04-approvals-and-live-saves.md`, `07-typed-confirmation.md` and `08-when-things-go-wrong.md`; performance split into `70`, `71-tracking-setup.md` and `72-give-ggms-access.md`; new references on teams and brokerages, AI search, launch, email sending, landing pages and guides, the monthly review (with `templates/monthly-report.md`) and sales, billing and escalation; shared files that contradicted the template fixed; often-missed rules moved to the top of their sections; decision numbers removed from client text; the acceptance tests moved out of the client Skill.
- Architecture fixes: contradictions removed (redirect batches count the whole request, vendor disclosures under RESPA, display-condition confirmations, FAQ counts, one off-limits list); template references win on template sites; profile and session-report templates match what the references record; prompt index by ID; generic specialties point to the template files; internal positioning and an outdated workflows file moved out of the client Skill.

## 1.5.7 — 2026-11-17
- Expanded living prompt catalog from 100 to 250 entries; retained original IDs 001–100.
- Added 25 featured quick starts, 100 core and 125 advanced workflows, with prerequisite and expected-outcome metadata.
- Only the on-demand prompt reference changed; no new required connector or server-side service.
- Package-only validation; no live integrations tested.

## 1.5.6 — Neighborhood & Lifestyle + 100 Prompt Library (2026-11-17)
- Added shared component #15: Neighborhood & Lifestyle Intelligence.
- Added optional school/walkability setup and evidence template.
- Expanded prompt library from 70 to 100 across 13 categories.
- Maintained 16 client-facing specialties; no new mandatory integration.
- Provider-license checks and live integration validation remain outstanding.

## v1.5.5 — Realtor.com Market Research Data
Added optional, rights-gated Realtor.com Research Data shared component #14, source instructions, evidence template, and cross-Skill routing. No automatic downloader or publishing.

## 1.5.4 — Google Analytics and Tag Manager Intelligence (2026-11-17)
- Added optional read-only GA4 MCP integration guide, GA4 shared intelligence workflow, and standardized insight report.
- Enhanced Data Analyst, Conversion Optimizer, SEO, CRM, Website Auditor, Competitive Intelligence, Onboarding and Coordination handoffs.
- Documented Google Analytics official Agent Skills as optional for supported coding agents, not a dependency of standard Claude Desktop/Cowork import.
- No API credentials, bundled third-party Google binaries, new WordPress plugins, or mandatory GA4 setup.
- Offline package validation only; GA4 live connectivity and account permissions not tested.
- Added optional third-party Stape Google Tag Manager MCP integration, shared read-only GTM guidance, client setup, event mapping audit, and QA/handoff updates. No changes to the 16 specialties.

## v1.5.2 — 2026-11-16
- Added provider-neutral, mandatory component-completion documentation workflow to all supported AI environments.
- Added stable Markdown component-record template covering five requested areas, source/evidence status, editing boundaries and dependencies.
- Wired documentation completion into Skill entry point, coordination, QA, platform knowledge and implementation specialties.
- Preserved low-impact access, authorized storage and clear export-only fallback when persistent writes are unavailable.
- No new WordPress plugin, CPT, external integration or server workload requirement.

## v1.5.1 — 2026-11-16
- Added `shared/modern-web-intelligence.md` as shared component #11.
- Added selective routing in 7 client specialties, master Skill and QA.
- Documented official Chrome source (`modern-web-guidance-src`) vs distributable (`modern-web-guidance`) GitHub repositories and platform-specific installation limitations.
- No additional required AI tool installation, server infrastructure, access permission, or WordPress CPT.

## v1.5.0 — Starter build (2026-11-11)
- Rebuilt one-upload Skill entry point into concise router with 16 focused client specialties (14 baseline + compliance + performance).
- Added all 10 approved shared intelligence and operation components, with dedicated portable client-profile contract.
- Added source-evidence format, client profile schema, capability matrix, content brief, audit report and draft-change plan.
- Added browser fallback policy and low-impact server-efficiency guidance.
- Added transparent first-activation/notification design using existing GGMS authenticated account/CRM process; **not a functioning email sender**.
- Included optional Media/Video, Reputation/Authority, Content Migration, Ad/Campaign and Experimentation workflows without increasing installed specialties.
- Clearly separated pilot tests from production-verified behavior and listed GGMS proprietary implementation inputs outstanding.
