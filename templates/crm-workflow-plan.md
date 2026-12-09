# CRM workflow plan

One record per workflow SI plans or builds in the client's GGMS CRM: a form follow-up, a past-client or sphere workflow, or a broadcast. Fill it in before building and finish it after the first sends. Use it with `../references/ggms-template/23-crm-follow-up.md`, `../references/ggms-template/24-crm-contacts-and-messaging.md` → "Broadcasts (one message to many)" and `../references/ggms-template/25-crm-past-clients-and-sphere.md`. Counts, tags and filters only: never contact details, form answers or recipients by name.

**Site:** <address> · **Workflow name:** <for example "Form Submission: <form name>"> · **Date:** <date>

## The workflow
| Item | Value |
|---|---|
| Kind | <Form follow-up / Long-term nurture / Date or tag workflow / Contact Created workflow / Broadcast> |
| Trigger | <Form Submitted / Contact Created / Date & Time / Tag Added / Manual Enrollment / none (broadcast)> |
| By lead source | <Form Submitted's **Advanced settings** limited to one website or UTM source / started by a Lead Routing rule that matches Source Name ("What happens next" → a follow-up workflow) / not by source>. Whether an Automation trigger can match lead source on its own is `Pending verification`. |
| Forms covered (trigger → **Edit trigger → Forms**) | <form names, or "Not applicable"> |
| **Advanced settings** | <limited to one website or UTM source, or "none"> |
| Settings → **Who can enter** | <for example "Skip contacts already in another workflow"> |
| Settings → **When it ends** | <for example "They reply on any channel"> |
| Settings → **Workflow owner** | <name> |
| Conversion goal (**Track a conversion goal**, read on the workflow's Performance tab) | <the goal, or "none">. The goals the CRM offers are `Pending verification`. |

A trigger that can catch existing contacts (Contact Created, Tag Added, Date & Time, list enrollment) needs the Owner's typed phrase before **Activate**: `../references/ggms-template/07-typed-confirmation.md` → "Typed confirmation for sensitive activities".

## Steps
Each Send email or Send text step sends one template picked at random from its tag group: approve every template in the group.
| # | Step type (Create task, Send email, Send text, Delay) | Day | Tag group | Template approved (yes/no) |
|---|---|---|---|---|
| 1 | | | | |

## The CRM can send
| Check | Result |
|---|---|
| Sender (email): Settings → Communication → **Sender Identities** | <verified sender listed / none> |
| Phone number (texts): Settings → Communication → **Phone Numbers** | <assigned to <agent> / none / no text steps> |
| Company → **Test mode** | <off / on: the client's to change> |
| Company → **Regional & quiet hours** | <on, <window> / off> |
| Compliance → "We send text messages" | <Yes / No> |
| Text consent: written consent line on the form, or Consent status for the audience | <present / no text steps> |

## Audience (date and tag workflows, broadcasts)
- **Count or filter:** <for example "312 contacts tagged `past-client`, consent recorded, opt-outs left out">
- **Every email has** the business's postal address: <yes / no> · a working unsubscribe: <yes / no>
- **Test send approved by:** <name and role, as stated>, on <date>. For a send to many, only the CRM account Owner approves, after a test to their own address or phone.

## Approval and build
| Item | Value |
|---|---|
| Built paused (a Draft workflow, or steps **Paused**) | <yes / no> |
| Typed phrase (`../references/ggms-template/07-typed-confirmation.md`) | <the phrase, or "none": a Form Submitted trigger that catches only new submissions needs none> |
| Typed by (name and role, as they stated it) | <name, role> |
| Undo log ID | <U<n>> |
| Automation → **Run History** checked | <date; Failed runs and "Needs attention" count> |
| Follow-up label (form follow-ups) | <Followed up / Agent task only / Can't send yet / Paused follow-up / No follow-up / Workflow for a missing form> |

## Open items
<anything `Pending verification`, for example what a Date & Time trigger enrolls, or whether a broadcast waits for quiet hours>
