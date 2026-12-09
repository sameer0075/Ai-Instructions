# GGMS Site Intelligence v2.0.0

**Product:** one client-facing Skill: **20** coordinated specialties, **17** shared components, structured templates, and **46** reference files for sites cloned from the GGMS standard website template (`references/ggms-template/`). Two internal source specialties stay outside the client ZIP.

**What it does:** onboarding, audits, SEO and AI visibility, content and copy, conversion, IDX listings, CRM lead flow, maintenance, performance, compliance, and, on GGMS template sites, step-by-step buildout through the site's own Checklist (business details, broker and MLS, CRM forms and follow-up, saved searches, lead routing, sample replacement, community levels, what to build next, what's working).

**What it doesn't do:** install or authorize MCP servers, browser access or connectors; schedule jobs; store the client profile by itself; send email; publish on its own. It drafts, and publishes or saves only with the client's approval as `SKILL.md` allows.

## Layout
- `SKILL.md`: routing, safeguards and what to load when.
- `specialties/`: one procedure per specialty. `shared/`: rules every specialty uses. `templates/`: reports, plans, the client profile and the session report.
- `references/`: the prompt catalog (500 prompts) and `ggms-template/`.
- `setup/`: client install and optional connectors.

## Verified, and not yet
Template facts were checked on the GGMS template and test CRM (2026-11-18 to 2026-12-01). Not yet verified: SI running these tasks end to end, the Skill's behaviour in each AI product after install, and data connectors on a real client. GGMS runs its acceptance tests (kept outside the client Skill) before claiming a capability works for a client. Version history: `CHANGELOG.md`.
