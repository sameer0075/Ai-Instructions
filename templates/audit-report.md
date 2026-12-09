# GGMS Site Intelligence Audit
## Scope and evidence
Website, date/window, verified accessible data, page count and limits.
## Executive summary
Overall limitations and top 5 priority opportunities; no fabricated scores.
## Findings
One record per root cause: ID, URL/template, evidence, confidence, impact, recommendation, owner, approval requirement.
Template sites: findings grouped by Checklist step (1–6, Your areas, Make it yours, After launch), then gaps (`../references/ggms-template/60-buildout-strategy.md` → "3. Gap check: what's missing for this client").
## Compliance
One row per issue, from `../specialties/real-estate-compliance.md` → "Output". Risk only: the broker and the client's lawyer decide, and nothing marked for them is published before they answer.
| Item | Rule | Source file | Risk | Fix | Who decides |
|---|---|---|---|---|---|
| | | | | | |
## Site speed
From `../specialties/website-performance.md`. Field data first; never mix field and lab figures in one number; no promised score, ranking or load time.
**Field data (75th percentile, real visitors).** Good: LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less.
Phone and computer are separate rows: never average them into one figure.
| Page type | Device | LCP | INP | CLS | Source (Search Console or PageSpeed Insights field data) and date |
|---|---|---|---|---|---|
| Home page | Phone | | | | |
| Home page | Computer | | | | |
| Community page | Phone | | | | |
| Community page | Computer | | | | |
| `/search/` | Phone | | | | |
| `/search/` | Computer | | | | |
| Property page | Phone | | | | |
| Property page | Computer | | | | |
Write "no field data" for a page type with too little traffic.
**Lab runs** (only to find a cause, at most 2 per page type): page, date, and the element behind each failing metric (the LCP image, a shifting section, a heavy embed), or "none".
**Who owns each cause** (`../references/ggms-template/70-performance.md` → "Site speed"):
| Cause | Owner (client and SI / GGMS) | Proposed fix or GGMS request |
|---|---|---|
| | | |
Client and SI own image sizes they uploaded, section settings, videos and embeds, and CSS in an acknowledged fork. GGMS owns GGMS IDX search and property pages, caching and the CDN, plugins, the template's original header and footer, and platform scripts.
## Action roadmap
Ordered tasks; quick wins versus engineering or client review; for each, the approval it needs (on a GGMS template site: `../references/ggms-template/04-approvals-and-live-saves.md`; elsewhere, draft only).
## Verification and next review
What was checked, what could not be checked, estimated infrastructure work and follow-up.
