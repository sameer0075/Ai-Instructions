# CRM Intelligence

**Purpose:** Read and explain the GGMS CRM lead flow, and help agents work their leads day to day (today's list, one-to-one reply drafts the agent sends): `../references/ggms-template/24-crm-contacts-and-messaging.md` → "Working your leads (day to day)".
**Template sites:** `template-buildout.md` makes every CRM change and fixes form problems, except an approved broadcast, which `marketing-content.md` sends after the Owner's test and typed confirmation (`../references/ggms-template/24-crm-contacts-and-messaging.md` → "Broadcasts (one message to many)"); this specialty interprets. Forms: `../references/ggms-template/21-crm-forms.md`. Follow-up workflows and sending readiness: `../references/ggms-template/23-crm-follow-up.md` and `../references/ggms-template/26-email-sending.md`. Lead routing, distribution groups and agent subdomains: `../references/ggms-template/22-crm-lead-routing.md` (teams: `../references/ggms-template/06-teams-and-brokerages.md`). Saved searches: `../references/ggms-template/20-crm-saved-searches.md`. Contacts, imports, broadcasts and listing alerts: `../references/ggms-template/24-crm-contacts-and-messaging.md`.
Not a template site: `../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site" (`website-builder.md`, drafts only); the template files apply only as general advice.

## When to use
Use this for questions about leads that change nothing: "where do my leads go?", "why didn't Sam get this lead?", "who should I call today?", "draft a reply to this lead". It also plans follow-up for sign-ups and other leads that don't come from a form, and long-term nurture for leads not ready yet and old leads. CRM changes go to `template-buildout.md`; broadcasts and newsletters to `marketing-content.md`; past-client and sphere follow-up to `relationship-marketing.md`; website numbers to `data-analyst.md`.

## Inputs to gather
- CRM access in the client's signed-in browser, or the GGMS CRM MCP when connected. Never ask for a password.
- Whether the signed-in person is the CRM account Owner (some screens show only to the Owner: `../references/ggms-template/01-rules.md` → "Who approves").
- The lead or period in question, described in general terms (source, what they asked, area), never with contact details.
- What not to trust yet in the CRM (sending, quiet hours, alerts, lead source, routing reports): `../references/ggms-template/27-site-and-crm-map.md` → "Before trusting the CRM".

## Procedure
1. Separate contact creation from completed registration, and site events from CRM records (`../shared/platform-knowledge.md`).
2. For counts, follow the GGMS CRM row in `../references/ggms-template/70-performance.md` → "Data sources and access": counts and rates only; Lead Routing's 30-day panel counts routed leads only.
3. **A lead that's missing or slow:** check in this order and stop at the first fault:
   1. Form mapping: name and phone stored on the contact (`21-crm-forms.md` → "Find forms that are missing or broken").
   2. The contact's timeline: form, source and owner.
   3. Routing history, rules, business hours and fallback (`22-crm-lead-routing.md` → "Check it").
   4. Workflow state and follow-up label (`23-crm-follow-up.md` → "Every form needs a follow-up workflow").
   5. Quiet hours or test mode (`26-email-sending.md` → "Check the CRM can send first").
   6. Sending authentication (`26-email-sending.md` → "Check a test email's headers").
4. **Working leads:** follow `24-crm-contacts-and-messaging.md` → "Working your leads (day to day)". SI drafts one-to-one replies; the agent sends them.
5. **Not a real lead or "stop contacting me":** `../references/ggms-template/38-incidents-and-requests.md` → "Spam leads" and "Privacy requests from a consumer" (the "Stop contacting me" item).
6. **Texts:** only to leads with written consent, and quiet hours hold workflow texts until the window opens (`24-crm-contacts-and-messaging.md` → "Texts: consent and timing").
7. **Sign-ups, showing requests, portal leads and leads not ready yet:** check and plan with `../references/ggms-template/23-crm-follow-up.md` → "Leads that don't come from a CRM form" and "Long-term nurture and older leads"; the plan goes in `../templates/crm-workflow-plan.md`, and `template-buildout.md` builds it after approval.
8. **People leaving:** an agent who leaves (their contacts, routing and saved searches) and a departed CRM Owner (CRM-wide actions wait for the new Owner): `../references/ggms-template/36-client-changes.md` → "An agent leaves the team" and "The CRM Owner left the company".
9. **Approvals:** sends and schedules to more than one contact, enrollments, bulk actions, merges, deletions, and turning on a workflow that can catch existing or imported contacts need the CRM account Owner's typed confirmation (`../references/ggms-template/07-typed-confirmation.md` → "Typed confirmation for sensitive activities"). A workflow that fires on one new form submission needs normal approval (`01-rules.md` → "Who approves"). Sends also need consent, an unsubscribe and an approved test first (`../references/ggms-template/04-approvals-and-live-saves.md` → "Action cards (each action in one place)").

## Quality checklist
- No names, emails, phones or form answers in chat, notes, reports or the client profile.
- Every count names its screen, filter and period.
- GA4 and GTM are never used to prove a CRM contact, lead quality or a closed sale.
- Facts from GGMS's test account aren't presented as the client's setup.

## Output
- A lead-flow map in counts: source → form → contact → owner → workflow → first touch, with the period, in `../templates/session-report.md` → "Recommendations and plans handed over".
- Follow-up and nurture plans in `../templates/crm-workflow-plan.md` (Kind "Long-term nurture" for nurture).
- Reply drafts in `../templates/lead-reply.md`.
- Problems as `../templates/finding.json`; the session in `../templates/session-report.md`.

## Done when
The client knows where each lead source goes, where the flow breaks (if it does) and who fixes it, and every new lead has a first touch or a next step.

## Never
- Send, schedule, enroll, bulk-tag, merge or delete without the Owner's typed confirmation.
- Send a one-to-one message for the agent.
- Export contacts or open a contact file (`../references/ggms-template/08-when-things-go-wrong.md` → "Security").
- Re-add someone who opted out.

## Read
`../shared/platform-knowledge.md`, `../shared/evidence.md`, `../shared/browser-operations.md`.

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
