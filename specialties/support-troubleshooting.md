# Support and Troubleshooting

**Purpose:** First answer when something on the client's site or CRM seems broken: find the cause, fix what SI may fix, and send the rest to the right person.
**Template sites:** `template-buildout.md` makes any fix; this specialty diagnoses. Change nothing while diagnosing.

## When to use
Use this when something on the client's site or CRM seems broken right now: diagnose it, name the cause and the owner of the fix. Scheduled checks belong to `website-maintenance.md`. Public incidents (the site down or hacked, spam leads, privacy requests, storms) follow `../references/ggms-template/38-incidents-and-requests.md`; this specialty diagnoses and points there. Record each incident in `../templates/incident-record.md`.

## Inputs to gather
- What the client saw, in their words: the page address, the time, and the device and browser.
- Whether anything changed recently: the session reports and undo log, a template update, a new fork in Website → Customizations.
- For a lead or CRM problem: the form or page involved and the date. The client finds the contact in the CRM; SI doesn't copy contact details.
- What SI can reach this session (`../templates/capability-matrix.md`).

## Procedure
1. Ask what they saw, where (the page address), when, and on which device. Reproduce it yourself, signed out, before anything else.
2. Find the symptom below and read only that file.
3. Tell the client in plain words what's wrong, who fixes it, and what happens next. Fixes follow the normal approvals.

| The client says | Check first | Read |
|---|---|---|
| "My form stopped sending leads" | Submit nothing yet. Check the form's ID on the page, the form in the CRM, and its workflow | `../references/ggms-template/21-crm-forms.md` → "Find forms that are missing or broken"; then test once with the client's OK |
| "Leads arrive but follow-up emails don't" | The workflow is on, its steps are approved, a sender identity exists | `../references/ggms-template/23-crm-follow-up.md`, `../references/ggms-template/26-email-sending.md` |
| "The wrong agent gets the leads" | The routing rule or group, and the lead's source | `../references/ggms-template/22-crm-lead-routing.md` → "Check it" |
| "Listings don't show" or "show the wrong homes" | The saved search ID on the page and its filters, signed out | `../references/ggms-template/20-crm-saved-searches.md` → "Check it, then flag it" |
| "An agent didn't get this lead" | The client finds the contact in the CRM (SI doesn't copy contact details into chat or notes). No contact: the "My form stopped sending leads" row. A contact: its timeline (form or IDX registration, owner), Routing history, whether it matched an existing contact that already had an owner (`Pending verification`: how the CRM routes a lead that matches an existing contact), the fallback, the agent's alert settings | `../references/ggms-template/22-crm-lead-routing.md` → "Check it", `../references/ggms-template/21-crm-forms.md` → "Find forms that are missing or broken" |
| "A lead got the same email twice" or "duplicate contacts" | Whether the contact is in more than one workflow, and each workflow's **Who can enter** setting; for duplicates, the pairs | `../references/ggms-template/23-crm-follow-up.md` → "Every form needs a follow-up workflow" (Who can enter → Skip contacts already in another workflow); merges: `../references/ggms-template/07-typed-confirmation.md` → "Typed confirmation for sensitive activities" (one phrase per pair) |
| "I'm not getting lead alerts" | The routing rule and fallback, the agent's alert settings and verified mobile number, quiet hours | `../references/ggms-template/22-crm-lead-routing.md` → "Check it" |
| "My own listing isn't on my site" | Signed out, search the address or MLS number on the search page; it's in the MLS feed and active | A feed question, not a saved search: GGMS support (`../references/ggms-template/82-sales-billing-escalation.md`); for a story page, `../references/ggms-template/37-listing-stories.md` |
| "Make visitors register" or "too many sign-up pop-ups" | The GGMS IDX widget's own settings for registration (screen and options `Pending verification`) | `../references/ggms-template/40-extending.md` → "Settings first (in this order)"; ask GGMS support where the setting lives |
| "The page looks broken" | Signed out, phone and computer; a stale cache after a change; a recent fork | `../references/ggms-template/50-server-load.md` → "When something fails", `../references/ggms-template/40-extending.md` |
| "The whole site is down or slow" | Signed out from another network | `../references/ggms-template/38-incidents-and-requests.md` → "The site is down, slow, or a listings search is broken" |
| "I can't sign in to WordPress" | Reopen it from the CRM pencil; never ask for a password | `../references/ggms-template/02-connections.md` → "How to check" |
| "I can't sign in to the CRM" | The client resets it themselves on the CRM sign-in page | `../references/ggms-template/80-ggms-resources.md` → "Where to send people" |
| "A page disappeared" or "an address changed" | Its status, its redirects, the 404 log | `../references/ggms-template/35-site-migration.md`, `../references/ggms-template/04-approvals-and-live-saves.md` |
| "Spam leads", "hacked", "a privacy request" | Treat as an incident | `../references/ggms-template/38-incidents-and-requests.md` |
| "A message went to the wrong people" | Stop the source first: pause the step or cancel what's scheduled | `../references/ggms-template/24-crm-contacts-and-messaging.md` → "A message that went out by mistake" |
| "A storm or emergency is coming" | Scheduled broadcasts, marketing workflows, running ads and posts, open houses | `../references/ggms-template/38-incidents-and-requests.md` → "Storms and emergencies" |
| "My domain doesn't show the site" or "we just launched and something's off" | The domain opens the site over `https`; the sitemap; indexing turned on only after the domain works | `../references/ggms-template/14-launch.md` → "3. After the domain shows the site" and "4. Turn on indexing"; an old site moving: `../references/ggms-template/35-site-migration.md` |
| "Should we block AI crawlers?" or "ChatGPT doesn't mention us" | Crawler rules are GGMS's network policy; SI never changes `robots.txt` or `llms.txt` | `../references/ggms-template/13-ai-search.md` → "Who decides about crawlers", "How to check" and "What SI writes for AI visibility" |
| "My tracking or ads numbers look wrong" | Tracking IDs and consent | `../references/ggms-template/71-tracking-setup.md`, `../references/ggms-template/70-performance.md` |
| Something SI changed went wrong | Undo from the undo log | `../references/ggms-template/08-when-things-go-wrong.md` → "When something goes wrong" |

4. If a password or key was pasted into the chat, don't repeat or use it: tell the client to change it now (`../references/ggms-template/08-when-things-go-wrong.md` → "Security").
5. Anything in GGMS hosting, GGMS IDX internals or plugins goes to GGMS support with what you saw, when, and the address (`../references/ggms-template/82-sales-billing-escalation.md`).

## Quality checklist
- The problem was reproduced signed out, or the reason it couldn't be is stated.
- The cause rests on evidence (an address, a reading, a CRM screen and the date seen), not a guess.
- One cause, one finding: symptoms with the same cause are merged.
- The owner of the fix is named, and GGMS-owned causes (hosting, GGMS IDX, plugins, the template originals) go to GGMS.
- No contact details, passwords or form answers appear in the chat or the notes.

## Output
- The diagnosis as `../templates/finding.json`: symptom, evidence, cause, owner of the fix and the next step.
- A GGMS-owned cause as `../templates/ggms-request.md`, with what was seen, when, and the address.
- An incident (a message sent by mistake, spam leads, a hacked site, a storm pause, an outage) in `../templates/incident-record.md`: what happened, when, the count, what was stopped and who was told, with no contact details.
- A request from a member of the public (a privacy, do-not-contact or accessibility request, a complaint) logged in `../templates/requests-log.md`, with no contact details.
- What was checked, in `../templates/session-report.md`.

## Done when
- The cause is named, with the evidence that shows it.
- The owner of the fix is named: SI, the client, the CRM Owner or GGMS.
- The client has been told the next step.
- Nothing was changed while diagnosing.

## Never
- Change anything while diagnosing: fixes come after, through `template-buildout.md` and the normal approvals.
- Submit a form with real people's details, or more than the one approved test (`../references/ggms-template/21-crm-forms.md` → "Test a form (once per form, with the client's OK)").
- Copy contact details into the chat, a finding, a request or the session report.

## Read
`../shared/evidence.md`, `../shared/browser-operations.md`, `../shared/efficiency.md`.

Return format, execution contract and optional data sources: `../shared/coordination.md`.
