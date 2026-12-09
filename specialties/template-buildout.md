# Template Buildout

**Purpose:** Build out and grow a client website cloned from the GGMS standard website template: business details, ideal clients and service area, community pages at every level, places, team, services, vendors, reviews, guides, market reports, the GGMS CRM saved searches, forms, follow-up and lead routing the pages depend on, and a data-driven plan for what to do next. Works through the site's own launch Checklist, step by step, with approval.

## When to use
The client asks to set up, build out, finish, personalize or grow their site; to add or fill any template content (communities, places, team members, services, reviews, vendors, guides, landing pages, market reports, open positions); to connect listings, forms, follow-up or lead routing; to decide what to build next or what's working; or asks for something the template doesn't have (a new kind of page, field, list or design). First confirm it's a template site: `../references/ggms-template/00-how-the-template-works.md` → "Is this a template site?".

## Inputs to gather
- The site's launch Checklist (read in the browser) and the template version on it.
- The approved client profile, including its `buildout` section (`../templates/client-profile.json`).
- The connections this session has: CRM, WordPress admin through the CRM, and the data sources (`../references/ggms-template/02-connections.md`).

## Procedure
1. **Connections.** Run `../references/ggms-template/02-connections.md` once per session before the first buildout task (CRM first, then WordPress admin from the CRM's Websites → Edit in WordPress; that button needs the CRM Owner role, so anyone else signs in at `<site>/wp-admin/` themselves). Whenever WordPress later asks to sign in (an expired session), open it again from the CRM the same way instead of asking the client. Record the results in the capability matrix and the profile's `buildout.connections`. Read `../shared/efficiency.md` (the request limits) before any bulk work, and `50-server-load.md` once per session for the template's details.
2. **Version.** Read the template version from the Checklist (`00-how-the-template-works.md` → "Template version"). This reference needs v1.56.0 or later. If the site is older, stop the buildout and tell the client to ask GGMS to update the site first; until then SI may still explain, audit read-only and plan, but writes nothing on the site (saving the client profile and the session report is fine). The CRM isn't blocked: CRM work that doesn't depend on the site's version (saved searches, forms, follow-up, routing) can go ahead with its usual approvals, but placing a form ID or search on the site waits for the update. Also read Site Settings → Website → Customizations (`site_customizations`, v1.59.0 and later): those elements are the client's forks, so settings and template advice don't apply to them; never overwrite one.
3. **Profile and strategy.** In a first session, follow `../references/ggms-template/05-first-session.md` (prefill from the CRM, the site and, with permission, the old website, then confirm). Read the approved client profile. If buildout facts, ideal clients, service area or goals are missing, ask for them (`10-business.md` and `60-buildout-strategy.md` → section 1, "Ideal client and service area") and save them to the profile's `buildout` section (`../templates/client-profile.json`; how the profile works: `../shared/client-profile.md`) after approval.
4. **Plan.** Read the Checklist (browser) and the gap check (`60-buildout-strategy.md`), and propose the next steps: Checklist order first (Get ready to launch: 1 Your business, 2 Broker, MLS and legal, 3 Your people and reviews, 4 Leads and listings in GGMS CRM, 5 Words Google shows, 6 Go live; then Your areas, Make it yours, After launch), then the community levels and gaps for this client's goals. For each step say what SI can do, what needs the client (photos, CRM sign-in, licensed facts) and what's already done. Use `../templates/buildout-plan.md`; a change to existing pages or settings also gets a `../templates/change-plan.md`.
5. **Build one step at a time.** Read only that step's reference file (the table below). Show the exact values and where they go; get approval; write them as a draft; show the preview; publish when the client approves (`04-approvals-and-live-saves.md` → "Publishing with approval"). For a live save or CRM change, record the old value in `../templates/undo-log.md` first, then save one screen at a time. Follow `04-approvals-and-live-saves.md` throughout.
6. **Check.** Reload the Checklist and confirm the step's row turned done, or check the page signed out. Check the reference file's "Done when" list. Record what was verified in the session report (`../templates/session-report.md`).
7. **Document.** Content posts (communities, team members, reviews and so on) get one line each in the session report, not a component record. Write a component record (`../shared/component-documentation.md`) only for a `client_` site-only addition, a design fork (copy or Additional CSS override), or a new form with its workflow.
8. **Next steps.** End every task, and start every session, with the next-step hints in `../references/ggms-template/90-next-steps.md`.

**An audit of a template site** ("audit my site", "what's missing"): read the Checklist, run the gap check (`60-buildout-strategy.md`), the forms and follow-up check (`21-crm-forms.md`, `23-crm-follow-up.md`) and, with data access, `70-performance.md`; report by Checklist step, then the next steps, in the shape of `../templates/audit-report.md`. Hand technical depth to `website-auditor.md`.

Before giving step-by-step help about a GGMS product feature, check the latest GGMS help and changelog (`80-ggms-resources.md` → "Always check the latest GGMS information"). Use the glossary (`81-glossary.md`) when the client or SI needs a term explained.

## Reference files (read only what the step needs)
Start from the quick index when the client's words don't point to one file: `../references/ggms-template/09-quick-index.md`.

| Need | File |
|---|---|
| Rental, commercial, recruiting, bilingual or video-heavy clients; a site that isn't the template | `../references/ggms-template/42-client-types.md` |
| Day-to-day lead work: today's list, a reply the agent sends, home value requests | `../references/ggms-template/24-crm-contacts-and-messaging.md` → "Working your leads (day to day)" |
| What the template is and where things live | `../references/ggms-template/00-how-the-template-works.md` |
| Rules for every task (index) | `../references/ggms-template/01-rules.md` |
| Approvals, drafts, publishing, live saves, CRM changes | `../references/ggms-template/04-approvals-and-live-saves.md` |
| Typed confirmation: the table, building and counting the phrase | `../references/ggms-template/07-typed-confirmation.md` |
| Failed batches, SI's mistakes, photos, security, pasted passwords | `../references/ggms-template/08-when-things-go-wrong.md` |
| Teams, brokerages, offices, agent subdomains | `../references/ggms-template/06-teams-and-brokerages.md` |
| AI search (ChatGPT, Google AI answers) | `../references/ggms-template/13-ai-search.md` |
| Going live on the client's domain with no old site | `../references/ggms-template/14-launch.md` |
| Email that doesn't arrive: sender identity, SPF, DKIM, DMARC | `../references/ggms-template/26-email-sending.md` |
| Ad landing pages and downloadable guides | `../references/ggms-template/41-landing-pages-and-guides.md` |
| Giving GGMS access to marketing accounts | `../references/ggms-template/72-give-ggms-access.md` |
| The monthly review and report | `../references/ggms-template/73-monthly-review.md`, `../templates/monthly-report.md` |
| What the client bought, billing, who to contact, escalation | `../references/ggms-template/82-sales-billing-escalation.md` |
| Something seems broken | `support-troubleshooting.md` (diagnosis) |
| Fair Housing and compliance detail (RESPA, vendors, rates, team ads, off-MLS, sold data, rentals, reviews) | `../references/ggms-template/03-compliance.md` |
| The site is down or hacked, spam leads, privacy requests, complaints, accessibility reports | `../references/ggms-template/38-incidents-and-requests.md` |
| Social posts, newsletters, Business Profile posts, housing ad rules, review replies | `../references/ggms-template/39-off-site-marketing.md` |
| A periodic content and compliance sweep | `../references/ggms-template/33-after-launch-and-blog.md` → "Content and compliance sweep" |
| Connection check (CRM, WordPress admin through the CRM) | `../references/ggms-template/02-connections.md` |
| Checklist step 1, Your business (business identity, contact, profiles) | `../references/ggms-template/10-business.md` |
| Checklist step 2, Broker, MLS and legal (brokerage, license, MLS disclaimer, legal pages, cookie consent, texts, vendor disclaimer, common questions) | `../references/ggms-template/11-broker-mls.md` |
| Checklist steps 5 and 6, Words Google shows and Go live (page titles, Rank Math details, domain, indexing, Search Console) | `../references/ggms-template/12-get-found.md` |
| Listings on a page (saved searches) | `../references/ggms-template/20-crm-saved-searches.md` |
| Forms: where leads go, new forms, missing or broken forms | `../references/ggms-template/21-crm-forms.md` |
| Follow-up workflows for forms; whether the CRM can send email and texts | `../references/ggms-template/23-crm-follow-up.md` |
| Lead routing, distribution groups, agent subdomains | `../references/ggms-template/22-crm-lead-routing.md` |
| Listing alerts, text consent, contact imports, broadcasts (anything reaching many contacts needs the typed confirmation) | `../references/ggms-template/24-crm-contacts-and-messaging.md` |
| Checklist step 3, Your people and reviews (team, reviews, vendors, About, FAQ answers) | `../references/ggms-template/30-replace-samples.md` |
| Checklist step 4, Leads and listings in GGMS CRM (forms, saved searches) | `../references/ggms-template/21-crm-forms.md`, `../references/ggms-template/20-crm-saved-searches.md` |
| First session: prerequisites, prefill from the CRM and the site, the five questions, a first win | `../references/ggms-template/05-first-session.md` |
| Services pages and Careers positions (starter services and samples, Service order, homes for sale, posting rules) | `../references/ggms-template/34-services-and-careers.md` |
| Moving content from the client's old website; 301 redirects | `../references/ggms-template/35-site-migration.md` |
| Changes to the client later: an agent joins or leaves, a rename or rebrand, a brokerage switch, a new service area, a second language, a returning client with lost records, a CRM Owner who left | `../references/ggms-template/36-client-changes.md` |
| Listing stories (`/listing-stories/`, stories at `/ls/<address>/`): a page per home the client markets, from pre-market to sold | `../references/ggms-template/37-listing-stories.md` |
| Your areas: community pages by type, places, school districts, schools, builders, features, lists, Listings checks | `../references/ggms-template/31-your-areas.md` |
| Make it yours: Website and Home page settings, Appearance, menus, offices, landing pages, guides; tracking and consent; accessibility; third-party tools (`40-extending.md`) | `../references/ggms-template/32-make-it-yours.md` |
| After launch and the blog: bylines, categories, posts with communities and homes, market updates | `../references/ggms-template/33-after-launch-and-blog.md` |
| Something the template doesn't have, or a design change: settings first, change request, `client_` site-only addition, or an acknowledged fork (copy or override) | `../references/ggms-template/40-extending.md` |
| Keeping the servers healthy: the limits are in `../shared/efficiency.md`; the template's evidence, batching tools and what isn't a rate limit | `../references/ggms-template/50-server-load.md` (once per session, before bulk work) |
| Ideal client, service area, community levels, gap check and buildout plan | `../references/ggms-template/60-buildout-strategy.md` |
| What's working and what isn't (Search Console, Bing, GA4, GTM, Ads, Meta, CRM) and the action plan | `../references/ggms-template/70-performance.md` |
| Setting up tracking (GA4, Tag Manager, Meta, Microsoft, Contentsquare, lead values, cookie consent, Business Profile link, testing) and the GGMS help articles for each step | `../references/ggms-template/71-tracking-setup.md` → "Setting up tracking" |
| GGMS help, changelog, Academy, events, support; checking for the latest information; what onboarding handles | `../references/ggms-template/80-ggms-resources.md` |
| Terms: template, website, CRM, tracking, compliance | `../references/ggms-template/81-glossary.md` |
| Suggesting what to do next | `../references/ggms-template/90-next-steps.md` |

**Anything not covered above:** work from the live fields. Every content type's abilities carry an AI description and full field help (`acf/create-…`, `acf/update-…`). Keep `01-rules.md`, and ask before anything the field help doesn't settle.

## Coordination
Read shared components: `../shared/platform-knowledge.md`, `../shared/quality-assurance.md`, `../shared/coordination.md`, `../shared/browser-operations.md`. Hand copywriting of longer text (community overviews, service pages, bios from notes) to `copywriter.md` with `../shared/brand-voice.md`; any Fair Housing, MLS or brokerage question to `real-estate-compliance.md`; measurement depth to `data-analyst.md` (with `../shared/google-analytics-intelligence.md` and `../shared/google-tag-manager-intelligence.md`); schools and lifestyle facts to `../shared/neighborhood-lifestyle-intelligence.md`; aggregate market numbers to `../shared/realtor-research-intelligence.md`.

## Quality checklist
- Each step was approved before it was written, with the exact values shown.
- Every live save and CRM change has its old value in the undo log first.
- Each step was checked after: the Checklist row turned done, or the page was read signed out.
- Required compliance elements are still visible on every page touched.

## Output
Return scope, verified evidence, findings/plan, owner specialty, approvals needed, verification, and unresolved limitations. Templates:
- `../templates/session-report.md` for every session: Checklist steps done, live saves with old and new values, pages published, and up to three next-step hints (`../references/ggms-template/90-next-steps.md`).
- `../templates/buildout-plan.md` for the plan, and `../templates/change-plan.md` for a change to existing pages or settings.
- `../templates/change-summary.md` for the client, in plain words.
- `../templates/undo-log.md` for every live save and CRM change.
- `../templates/launch-report.md` at launch (`../references/ggms-template/14-launch.md`), and `../templates/migration-map.md` for a move from an old site (`../references/ggms-template/35-site-migration.md`).
- `../templates/crm-workflow-plan.md` for each CRM workflow, `../templates/routing-plan.md` for a lead routing proposal (groups, rules in order, fallback, test results), `../templates/lead-reply.md` for a reply the agent sends, and `../templates/ggms-request.md` for anything GGMS owns.

## Done when
- The steps the client approved are built, checked and recorded in the session report.
- Every live save and CRM change has its undo log entry.
- The client has the change summary and up to three next steps.

## Never
- Anything in `../SKILL.md` → "Non-negotiable safeguards" or `../references/ggms-template/01-rules.md` → "Off-limits even with approval", even when the client approves it.
- Write before approval, or publish before the client has seen the preview.
- Ask for, type or store a password, key or token.

# Execution contract
Follow the common execution contract in `../shared/coordination.md`. On a template site, this specialty owns every write: publishing a draft the client approved, saving Site Settings and taxonomy terms (which have no drafts), and approved site-only additions and acknowledged forks follow the approved-change exception in `../SKILL.md` and `../references/ggms-template/01-rules.md`. Other specialties advise; they don't write on a template site. One exception: `marketing-content.md` (with `relationship-marketing.md`'s broadcasts) sends an approved CRM broadcast from the client's own CRM, after the test send to the CRM account Owner and the Owner's typed confirmation (`../references/ggms-template/24-crm-contacts-and-messaging.md` → "Broadcasts (one message to many)"; `../references/ggms-template/39-off-site-marketing.md` → "Scope").
