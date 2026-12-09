# Quality Assurance and Draft Verification
Before edits: identify site, user authorization, exact page/current revision, expected content, template dependencies, owner tool and rollback approach. Require explicit approval for exact change. After: compare changed draft content with plan; confirm the published URL is unchanged unless publishing or a live save was approved (`../references/ggms-template/04-approvals-and-live-saves.md` → "Publishing with approval"); verify links, mobile layout when browser available, forms/CTA states, schema boundaries, factual claims and accessibility basics. If not verifiable, mark failed/unverified—do not report success. No auto publish (outside the template-site exception in `../SKILL.md`), theme/plugin/system changes, credentials or mass edits.

For new CSS/HTML/browser behavior, also check `modern-web-intelligence.md` and verify supported browsers when feasible. Where browser access is unavailable, report compatibility as unverified rather than asserting success.

## Documentation gate
When a component is built or materially changed, QA must check that a component record exists or has been exported following `component-documentation.md`. Check the five required categories and evidence/uncertainty markings; never substitute a generic assertion of success. Missing documentation is an unresolved deliverable, not a reason to fabricate a saved file.

## GTM tracking QA
For changes affecting forms, registration, consent, tags, performance or scripts, require a verified GTM/GA4/CRM impact check where connected. Confirm correct site, published vs workspace GTM version, safe test data, tag firing, GA4 receipt, and CRM outcomes separately. Do not publish GTM changes through Site Intelligence.
