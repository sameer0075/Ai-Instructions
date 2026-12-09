# GGMS Platform Knowledge — verified baseline and unknowns
GGMS uses WordPress multisite + Elementor + GGMS IDX custom widgets, Rank Math, existing ACF dynamic fields, Presto Player, and CRM integrations. Site-specific configurations vary. WordPress MCP Adapter and Elementor MCP must be connected independently; run capability discovery and prefer the authoritative editor for each object. ACF still supports website/community content; dedicated Site Intelligence CPT/ACF registry is NOT required.
## Boundaries
- Developer-owned GGMS IDX: listing data, property JSON-LD, query/widget semantics. Never overwrite, duplicate or infer an undocumented parameter.
- Rank Math: SEO metadata and schema ownership where configured. Verify exact read/write capabilities.
- Elementor: page content/templates; global changes may affect many pages, so check every page that uses them before any change.
- GGMS CRM: contacts, forms, saved searches, workflows and lead routing live in the client's CRM. Registration: when the site's GGMS IDX registration is two-step, the visitor's email is captured as a CRM contact as soon as they enter it in the first step, before they finish registering. So a contact can exist without a completed registration: count the two separately. FUB/other integrations are tenant-specific.
- Live registration, IDX search, schema, widget APIs, capabilities and template inheritance require GGMS-provided evidence before production claims.

## GGMS standard template sites
A site with Site Settings (Checklist, Business, Compliance, Website, Home page) is cloned from the GGMS standard website template (`../references/ggms-template/00-how-the-template-works.md` → "Is this a template site?"). On these sites:
- `../specialties/template-buildout.md` owns every write and reads `../references/ggms-template/01-rules.md` first.
- Design: the client has full control, but use Site Settings and the GGMS IDX settings first. A change no setting controls is a fork: tell the client the element leaves the template's path, get their yes, build a copy or an Additional CSS override (never edit the template's original, the header and footer may be copied as acknowledged forks on current template versions, keeping the shared site-scripts global widget), and record it in Website → Customizations.
- Off-limits even with approval: the template's `ggms_` field groups, post types and taxonomies, GGMS IDX internals, plugins.
- Every form is a GGMS CRM form placed with the GGMS CRM Form widget, with a follow-up workflow; never Elementor's Form widget, a plugin or HTML.
- WordPress admin opens from the CRM (Settings → Websites → the site's "Edit in WordPress" button). Never ask for a WordPress password.
- Which route for which job (WordPress MCP, browser, Elementor MCP, the coming GGMS CRM MCP): `../references/ggms-template/02-connections.md` → "Pathways". CRM work is in the browser until the CRM MCP is connected; never the CRM API with keys.
- The template's CRM is a GGMS test account: nothing in it is copied to clients. Check the client's own CRM.
- Only saved searches have an SS- ID (a CRM Collection isn't a saved search). CRM Areas are legacy: never recommend them.
- GGMS help changes often: check the live help center and changelog before step-by-step product help (`../references/ggms-template/80-ggms-resources.md`).

## Field verification register
Capture `component`, `verified_site`, `version`, `source`, `expected_behavior`, `allowed_read`, `allowed_draft_write`, `allowed_live_save`, `unknowns` for every proprietary module. Do not treat examples as a spec. Completed component records (`component-documentation.md`) are the preferred source for expanding platform references after verification; never promote provisional assertions into confirmed GGMS product behavior.
