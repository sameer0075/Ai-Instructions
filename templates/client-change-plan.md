# Client change plan

One plan for a multi-step change to the client's business: an agent joins or leaves, the client switches brokerages or MLS, a new broker of record, or a change of CRM account Owner. Use it with `../references/ggms-template/36-client-changes.md` and `../references/ggms-template/06-teams-and-brokerages.md`. Plan lead routing changes in `routing-plan.md` and record every save in `undo-log.md`. Names and roles of agents, brokers and Owners only: never a contact's name, email, phone or form answers.

**Site:** <address> · **Date:** <date> · **Plan written by:** SI for <site admin's name>

## The change
- **Change type:** <agent joins / agent leaves / brokerage switch / MLS switch / new broker of record / CRM account Owner change>
- **Effective date:** <date>. Nothing changes on the site or in the CRM before it (`../references/ggms-template/36-client-changes.md` → "The client switches brokerages").
- **Who:** <the agent, broker or Owner, by name and role as the client states them>

## Questions for the client and broker first
Ask these before planning any step. Record each answer and who gave it.
| Question | Asked of | Answer | Date |
|---|---|---|---|
| Agent leaves: what goes with the agent (leads, contacts, listings, reviews)? | Client and broker | | |
| Agent joins: will they get leads, own an area or write posts? | Client | | |
| Brokerage switch: the new broker's name and the effective date of the license transfer? | Client | | |
| New broker of record: does any line on the site change (license line, legal pages, Vendors disclaimer)? | New broker | | |
| MLS switch: has GGMS connected the new feed, and when? | Client, who asks GGMS | | |
| Owner change: has GGMS support started the ownership change? | Client | | |
| Who owns an agent's leads when they leave, and is a requested agent honoured? | Client and broker (`../references/ggms-template/22-crm-lead-routing.md` → "Recommended starting setups (propose, then build with the client's approval)") | | |

SI asks; it doesn't decide lead ownership for a team or brokerage.

## Every place affected
Read each place live and record what it shows now. Mark any place not checked yet `Pending verification`.
| Place | Site or CRM | What it shows now | Changes? (yes/no) |
|---|---|---|---|
| Compliance → Brokerage (name, website, license number, licensed in) | Site | | |
| Footer license line and header brokerage logo setting | Site | | |
| MLS disclaimer and logo (`../references/ggms-template/11-broker-mls.md` → "When the client's MLS changes") | Site | | |
| Pages with saved searches built on the old MLS | Site | | |
| Vendors disclaimer and each vendor's relationship wording | Site | | |
| Team member profiles: license lines, position, Agent subdomain field, saved search IDs | Site | | |
| Legal pages | Site | | |
| Posts and bylines by the agent | Site | | |
| Listing stories naming the agent | Site | | |
| Landing pages with the agent as the Agent | Site | | |
| Reviews naming the agent | Site | | |
| Agent subdomain | CRM | | |
| CRM user | CRM | | |
| Lead routing: distribution groups, rules, fallback | CRM | | |
| Contacts and open tasks owned by the agent | CRM (counts only) | | |
| Saved searches used by the agent's pages or listing alerts | CRM | | |
| Sender identities, phone numbers, texting registration | CRM (GGMS onboarding's) | | |
| Google Business Profile, social profiles, ads | Outside the site (the client updates them) | | |

## Steps, in order
One row per step. Each step has its own approval. Who approves follows `../references/ggms-template/01-rules.md` → "Who approves"; phrases follow `../references/ggms-template/07-typed-confirmation.md` → "Typed confirmation for sensitive activities" (the "Building the phrase" rules). Record the old value in the undo log before each live save, publish or CRM change.
| # | Step | Site or CRM | Who approves (name and role, as stated) | Typed phrase with count, or "none: normal approval" | Undo log ID | Done (date) |
|---|---|---|---|---|---|---|
| 1 | | | | | <U<n>> | |

Common phrases for these changes:
- Reassigning a departing agent's contacts: `ASSIGN <n> CONTACTS TO <NAME>`, typed by the CRM account Owner.
- Turning on, reordering or deleting routing rules, or changing a rule's priority: `ACTIVATE <n> ROUTING RULES`; the fallback: `CHANGE ROUTING FALLBACK TO <NAME>`. Changing a group's members is the Owner's normal approval.
- Setting more than 10 posts to Draft in one request: `DRAFT <n> POSTS`, one phrase per post type's screen.

Order that matters:
- **Agent leaves:** remove them from routing **before** their CRM user is turned off, so no new lead lands with them (`../references/ggms-template/36-client-changes.md` → "An agent leaves the team"). Set their profile to Draft, not Trash. Change their posts' author; never delete posts.
- **Agent joins:** the CRM user comes first: a rule can't send leads to an agent who isn't a CRM user (`../references/ggms-template/22-crm-lead-routing.md` → "Routing to a specific agent").
- **Brokerage switch:** save on the effective date, one screen at a time, and check a signed-out page's footer.
- **MLS switch:** keep the old wording until the new feed is live; then recheck every page with a search.
- **Owner change:** CRM-wide actions that need the Owner wait until the transfer is done. Never use a departed person's login or rely on their earlier approvals (`../references/ggms-template/36-client-changes.md` → "The CRM Owner left the company").

## Broker wording, as sent
Paste each value exactly as the broker sent it (the email text, not "my broker said it's fine"). SI never writes, paraphrases or shortens it (`../references/ggms-template/11-broker-mls.md` → "Don't").
| Field (name on screen) | Field name | Wording as sent | Sent by | Date |
|---|---|---|---|---|
| | | | | |

Vendors approved by the old broker are re-approved by the new one or set to Draft.

## Hand-offs
SI doesn't do these; it drafts the request or tells the client who does.
| Item | Who does it | Request drafted (date) | Status |
|---|---|---|---|
| Adding a CRM user (may change billing) | The CRM account Owner | | |
| Turning off a CRM user or removing a WordPress login | The Owner and the site admin | | |
| Creating a WordPress login | The site admin or GGMS | | |
| Agent subdomain: create, remove or point elsewhere | GGMS or the CRM account Owner (`Pending verification`: the exact CRM steps) | | |
| Connecting a new MLS feed | GGMS (`ggms-request.md`) | | |
| Changing the CRM account Owner | GGMS support (`Pending verification`: the route) | | |
| Sender identities, phone numbers, texting registration | GGMS onboarding | | |
| Business Profile, social profiles, ads | The client | | |

## Pending verification
<each item not yet confirmed, and who will confirm it, for example whether the departing agent's open follow-up tasks go with the contact reassignment>

## Done when
- [ ] Nothing changed before the effective date.
- [ ] Every compliance value came from the right broker, word for word, and the signed-out footer shows it.
- [ ] Agent leaves: no routing rule, group or fallback names them; their profile is a draft; their posts have a new author; their subdomain is removed or the request is with GGMS.
- [ ] Agent joins: their profile is published with approval, and routing sends them leads only after **Test rules** passes.
- [ ] MLS switch: every page with a search was rechecked, and Listings check is set to Needs review where it fails.
- [ ] Every step has its approval, any typed phrase and an undo log ID.
- [ ] The session report records the change.
