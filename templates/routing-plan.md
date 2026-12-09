# Routing plan

One record per lead routing change in the client's GGMS CRM: a first setup, a change to an existing one, or an agent who joins or leaves the team (`../references/ggms-template/36-client-changes.md` → "An agent joins the team", "An agent leaves the team"). Use it with `../references/ggms-template/22-crm-lead-routing.md`. Fill in the current setup and the answers first, then the proposal. Names of agents and groups only: never a lead's name, email, phone or form answers.

**Site:** <address> · **Date:** <date> · **Reason:** <first setup / change / agent joins / agent leaves>

## Current setup (as read)
Lead Routing is in CRM **Settings → Leads & data → Lead Routing**, which only the account **Owner** can see. If the signed-in person isn't the Owner, ask the Owner to open it.
| Item | As read on <date> |
|---|---|
| Distribution groups | <names, strategy and members, or "none"> |
| Routing rules (in list order) | <name, what it matches, where it goes, Active or Paused, or "none"> |
| Fallback | <as shown, for example "When no rule matches → Contact owner"> |
| Business hours | <days and times> |
| Routing in Automation | <any Contact Created or Form Submitted workflow that assigns an owner, or "none found"> |
| Which one is in use (routing workflow or Lead Routing) | <the client's or GGMS's answer> |

Don't add rules on top of a routing workflow until the client decides which one stays: a lead could be assigned twice (`Pending verification`: how the two interact).

## Questions to ask first
- How many agents get leads? Each one must be a CRM user first.
- Who handles sellers and home value requests?
- Who handles portal leads (Zillow, Realtor.com, Homes.com)?
- What are the office hours?
- Who gets a lead that nobody accepts in time?
- Brokerages: who owns an agent's leads when the agent leaves, and is a requested agent honoured? Agree it with the broker.

## Distribution groups
Create groups first: rules send leads to a group.
| Group name | Strategy (Round-robin / Top-down priority / Load-balanced / First to claim / Random) | Members | Weights (×1, ×2, ×3) | Paused members | Group manager |
|---|---|---|---|---|---|
| | | | | | |

## Routing rules (top to bottom: the first match wins)
Name each rule for what it does. Build every new rule with **Start paused** ticked.
| Priority | Rule name | What it matches (conditions, Match all or Match any) | Where it goes (group or agent) | Accept within | First-touch task | Notify (In-app, Push, SMS, Email) | Escalation if not accepted | Start paused |
|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | yes |

## Fallback
- **When no rule matches or nobody accepts:** <an agent by name>. Never "Contact owner": a new website lead has no owner, so it stays unassigned.
- **After hours:** <assign as usual and set the first call for the morning, or the client's choice>

## Test rules
Run **Test rules** with a sample lead for each source before any rule is turned on, and show the client the results.
| Lead source | Expected rule and agent | Test rules result | Pass (yes/no) |
|---|---|---|---|
| Contact page and service forms | | | |
| Home value form | | | |
| Sign-up pop-up ("Website Registration") | | | |
| Landing pages with an Agent | | | |
| An agent's subdomain | The subdomain's owner (automatic, no rule) | | |
| "Ask about <place>" links (Contact page, message filled in) | Not by page: the Contact page form's rule, or the lead's area | | |
| IDX inquiries from property pages | | | |
| Portals and ads | | | |

## Follow-up for each source
Pair each routed source with a follow-up workflow (`../references/ggms-template/23-crm-follow-up.md`), so the agent gets a task and the lead gets a reply. Plan each workflow in `crm-workflow-plan.md`.
| Lead source | Follow-up workflow | Follow-up label |
|---|---|---|
| | | |

## Alerts
- **Text alerts:** each agent who gets SMS alerts has verified their mobile number (Settings → Profile → Verify phone): <yes / no, per agent>

## Approvals and undo
Who approves follows `../references/ggms-template/01-rules.md` → "Who approves"; phrases follow `../references/ggms-template/07-typed-confirmation.md`.
| Change | Approved by (the CRM account Owner, name and role as stated) | Typed phrase | Undo log ID |
|---|---|---|---|
| New rules built paused; a group's members; pausing a member | | none: normal approval | <U<n>> |
| Turning rules on, reordering, deleting, or changing a rule's priority | | <for example `ACTIVATE <n> ROUTING RULES`> | <U<n>> |
| Changing the fallback | | <`CHANGE ROUTING FALLBACK TO <name>`> | <U<n>> |

Record each rule's conditions, target and order in the undo log (`undo-log.md`) before any change: routing changes are live at once (`../references/ggms-template/04-approvals-and-live-saves.md` → "CRM changes that go live at once"). Pause a rule or group rather than delete it.

## After launch
- **Routing history and acceptance rate checked:** <date; leads on the fallback, which often means a missing rule>

## Open items
<anything `Pending verification`, for example which conditions the client's New rule form offers for a whole landing page campaign>
