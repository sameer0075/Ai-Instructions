# Lead routing, distribution groups and agent subdomains

Sources: GGMS help "Set up lead routing" (updated 2026-11-13), the GGMS blog post on team lead routing, and the Lead Routing screen in GGMS's test CRM account (2026-12-01). GGMS updates its help often: check the live article (`80-ggms-resources.md` → "Always check the latest GGMS information") before giving step-by-step help.


**Often missed:** every routing setup needs an accept window (for example, accept within 30 minutes) and a fallback that names an agent; "Contact owner" leaves new website leads unassigned. Distribution groups share leads by their strategy (round-robin, top-down priority or load-balanced).
## How it works
Lead routing decides which agent gets each new lead. It lives in CRM **Settings → Leads & data → Lead Routing**, which only the account **Owner** can see. It has:
- **Distribution groups:** a named set of agents and how leads are shared among them. Strategies: **Round-robin** (in turn), **Top-down priority** (first available in order), **Load-balanced** (whoever has the fewest), **First to claim** (everyone is alerted; the first to accept gets it) and **Random**. Members can have weights (×1, ×2, ×3) and can be paused (vacation). A group can have a **Group manager**. **Create groups first**: rules send leads to a group.
- **Routing rules:** "What it matches" (for example **Source Name**, with Add condition and Match all or Match any), "Where it goes" (**a distribution group** or **a specific agent**), **Accept within** (how long the agent has to accept before the lead moves to the next person), and "What happens next" (alerts by In-app, Push, SMS or Email; a first-touch task; alert the group manager; an initial text; a listing alert; or a follow-up workflow). Rules run **top to bottom; the first match wins**.
- **Questions only** (how leads are routed, why an agent didn't get one): answer through `../../specialties/crm-intelligence.md` with this file's facts; changes go through `template-buildout.md`.
- **Fallback:** where a lead goes when no rule matches or nobody accepts in time (the test account shows "Fallback: When no rule matches → Contact owner").
- **Business hours:** checked before any rule runs (the test account shows Mon–Fri 08:00–18:00).
- **Test rules** and **Routing history** show what would happen and what did; the screen shows leads routed, average speed-to-lead and acceptance rate for the last 30 days.
- Text alerts reach an agent only after they verify their mobile number (Settings → Profile → Verify phone).

Don't assume any rule or group exists in a client's CRM: GGMS onboarding sets up the client's users and routing, and the test account's setup isn't copied.

## Where website leads come from
| Website source | What the CRM sees | Route it by |
|---|---|---|
| Contact page, service pages, careers, guides, home value | The CRM form's submission. In a GGMS test account (2026-12-02) a real contact-form lead arrived with no lead source and no origins, so a Source rule may not match it (`27-site-and-crm-map.md` → "Before trusting the CRM") | Form name, until a test lead shows a source; home value requests usually to a listing specialist |
| Community, place, school, builder and feature pages ("Ask about <place>") | No form of their own: the link opens the Contact page with the message filled in ("about Dunedin") | **Not by page.** No rule condition matches a page or address (New rule conditions checked 2026-12-01). Whether the topic reaches a field a rule can match is `Unknown`. To route one page's leads: these pages can't hold a form widget of their own (`21-crm-forms.md` → "Where a new form goes"), so send that page's visitors to a landing page (`/lp/…`) with its own CRM form, follow-up workflow and Agent field, and add a rule on Form name or the landing page's campaign; a fork of the page's template is the heavier route. Or route by the lead's area (below) |
| Sign-up and sign-in pop-up (GGMS IDX registration) | "Website Registration" (the test account also gave it to contacts made through the API, 2026-12-02, so it doesn't prove a sign-up) | Source |
| Landing pages with an Agent (`/lp/…`) | `utm_content=agent-<team member page name>`; whether the CRM stores it is `Pending verification` | A rule on Marketing campaigns › Content (see `21-crm-forms.md`), after one approved test |
| An agent's own subdomain (`jane.example.com`) | The subdomain's owner | Automatic (below) |
| Showings and listing questions from property pages | The IDX inquiry | Source; often the listing agent or on-duty agents |
| Portals and ads (Zillow, Realtor.com, Homes.com, Facebook, Google) | Their lead source | Source |

## Routing to a specific agent
The agent must be a **CRM user** first: a website team member alone can't receive leads. The Owner adds them in Settings → Team → Send Invite; an extra user may change what the account costs (Plans & Billing or GGMS support). SI doesn't send invites. Until then, say the rule can't be built yet.

The **Geographic farm** play matches the lead's own city or ZIP code on the contact, not the page they asked about. A lead from the Dunedin page who lives elsewhere, or who left no address, won't match it. Say so when a client asks for "leads from my <place> page".

## Agent subdomains (teams and brokerages)
- **Screen check first:** on 2026-12-01 the test CRM's Websites screen (site still on staging, "Not configured") showed only **+ Add website**, with no Create Subdomain button. Whether it appears after the domain is connected, or moved, is `Pending verification`: check GGMS help ("Access your website and create subdomains") and, if the screen differs, ask GGMS support. Never use + Add website to make a subdomain.
- CRM **Settings (the gear) → Marketing → Websites → + Create Subdomain** (as GGMS help describes it) gives an agent their own address on the site (for example `jane.example.com`). Leads that come in through a subdomain are assigned to that subdomain's owner automatically, and the agent shows as the agent on listing pages there.
- On the website, set the team member's **Agent subdomain** field (`team_agent_subdomain`, Team member → Position tab) to the same name, so Meet the Team on that subdomain shows only that agent. The field only filters the page; the CRM creates and connects the subdomain.
- Each team member's own listings and sold homes use their own saved searches (`20-crm-saved-searches.md`).

## Recommended starting setups (propose, then build with the client's approval)
**Start from what's there.** GGMS onboarding usually sets up users and basic routing. Open the client's Lead Routing first and read its groups, rules and fallback; propose changes to that setup, and build from scratch only when there's none. Don't replace a working setup without the client asking. Changing an existing rule or group is live at once (turning on, reordering, changing priority or the fallback, and deleting also need a typed confirmation, `07-typed-confirmation.md`): follow `04-approvals-and-live-saves.md` → "CRM changes that go live at once" (record the rule's conditions, target and order first). Pause a rule or group rather than delete it; deleting one needs a typed confirmation (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities").

**Routing may run in Automation instead.** A CRM can route leads with an Automation workflow (for example "Lead Routing Rules", triggered by Contact Created, with many steps) while Lead Routing shows 0 rules and only the fallback. Before proposing rules, read Automation for Contact Created and Form Submitted workflows that assign an owner, and ask the client (or GGMS) which one is in use. Don't add Lead Routing rules on top of a routing workflow until the client decides: a lead could be assigned twice (in a GGMS test account on 2026-12-02 both acted on the same lead within a second). The same test found Contact Created fired only for contacts made through the API, not for website-form leads, so a Contact Created routing workflow may miss website leads (`27-site-and-crm-map.md` → "Before trusting the CRM").

Ask first: how many agents, who handles sellers, who handles portal leads, office hours, and who should get a lead nobody accepts. Then propose one of these and adjust, in `../../templates/routing-plan.md` (groups, rules in order, fallback, test results).

**Solo agent:** usually no rules. Set the fallback to the agent by name (a fallback change needs the typed confirmation, `07-typed-confirmation.md`): "Contact owner" doesn't reach anyone for a new website lead, because a new form contact has no owner (test account, 2026-12-02: the Home Value test lead showed "No agent assigned"). Then check the agent's alerts are on, with a verified phone for text alerts.

**Team (about 2 to 10 agents)**, from GGMS's recommended plan:
1. Groups: "Buyer agents" (Round-robin), "On duty" (First to claim), and a listing specialist as a specific agent.
2. Rules, in this order: portal leads (Zillow, Realtor.com, Homes.com) → On duty, First to claim, accept within 30 minutes; home value and seller requests → the listing specialist; website sign-ups and forms → Buyer agents, Round-robin; ad leads → Round-robin, plus a long-term nurture workflow; agent landing pages and subdomains → that agent.
3. Fallback: the team lead. After hours: assign as usual and set the first call for the morning.

**Brokerage:** groups per office or specialty; leads from an agent's subdomain or landing page go to that agent; general website leads to an on-duty or office group; fallback to the managing broker or office manager. Agree with the broker on lead ownership when an agent leaves and whether a requested agent is honoured.

**Multi-office brokerage:** as Brokerage, with one group per office and rules that match each office's area or source; each office page's form can carry the office in its message.

**Before turning any rule on:** create each rule with **Start paused** ticked (a checkbox at the bottom of the New routing rule form), run **Test rules** with a sample lead for each source, show the client the results, and set the rules Active only after they type the confirmation (`ACTIVATE <n> ROUTING RULES`, `07-typed-confirmation.md` → "Typed confirmation for sensitive activities"). The rule list filters All rules, Active and Paused.

**Building a rule** (screen as of 2026-12-01): **New rule** offers ready-made plays (Speed-to-lead, Geographic farm, Seller valuations, High-value buyers, After-hours catch) or Start from scratch. The form has: 1 What it matches (conditions such as Source Name, Match all or Match any; "Only during business hours"); 2 Where it goes (a distribution group or a specific agent; Accept within); 3 What happens next (Create a first-touch task; Notify the assignee by In-app, Push, SMS, Email; Escalation if not accepted); Priority (where it sits in the list). Start from a play when one fits, then adjust.

Common mistakes to warn about: no fallback owner; routing to agents on vacation (pause them in the group); one rule for every source; rules nobody can explain (name each rule for what it does).

**All landing-page leads to one group or agent:** landing page forms send campaign details (`utm_…`); per-agent routing uses the landing page's Agent field and a rule on the campaign content (`agent-<name>`). Whether a rule can match a whole campaign (for example every `utm_campaign` starting `lp-`) depends on the conditions the client's Lead Routing form offers: open **New rule → What it matches** and check (`Pending verification`). If it can't, route by the form instead (each landing page form is its own CRM form).

## Check it
- **Why didn't the agent get the lead?** Read in order: the contact's timeline (form, owner), Routing history, the rule list and business hours, the fallback ("Contact owner" with no owner leaves it unassigned), the agent's alert settings and verified phone, quiet hours, and Settings → System → **Event Logs** (the CRM's audit trail: events filterable by user and date, with errors and warnings; seen 2026-12-02).
- Use **Test rules** with a sample lead per source before turning rules on.
- Read the owner on the lead's contact record too: Routing history may miss owners set by a routing workflow or a fallback, and the Run lead routing step has its own fallback (seen 2026-12-02).
- After launch, look at **Routing history** and the acceptance rate; leads landing on the fallback often mean a missing rule.
- Pair each routed source with a follow-up workflow (`23-crm-follow-up.md`), so the agent gets a task and the lead gets a reply.

## Done when
- Every website lead source has a rule, or deliberately goes to the fallback.
- **Test rules** passes with a sample lead for each source.
- A distribution group, an accept window and a fallback naming an agent are set ("Contact owner" leaves new website leads unassigned).
- The CRM account Owner approved the rules before they were turned on (`01-rules.md` → "Who approves").

## Don't
- Don't change routing while leads are coming in without telling the client; a wrong first rule can send every lead to one person.
- Don't turn on SMS alerts or texts unless the agent's phone is verified and the client's texting is approved.
- Don't decide lead-ownership policy for a team or brokerage: ask.
