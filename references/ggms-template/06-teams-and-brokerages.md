# Teams, brokerages and offices

Use this for any client with more than one agent: a Team, a Brokerage or a Multi-office brokerage. It's the one place that says what to do in order; each step points to the file with the detail. A Solo agent doesn't need it, except to check Business type is set to Solo agent.

## 1. Set the business type first
Site Settings → Business → Business type (Solo agent, Team, Brokerage, Multi-office brokerage) changes wording and which pages show: Join our team (`/careers/`) hides on Solo sites, and Our offices (`/offices/`) shows only on Multi-office sites (`00-how-the-template-works.md` → "Business type changes the site"). It's a live save (`04-approvals-and-live-saves.md` → "Saves that go live at once").

## 2. Know who approves
Confirm early who is a WordPress admin and who is the CRM account **Owner**. They may be different people (`05-first-session.md` → "Teams and brokerages").

| Action | Who approves |
|---|---|
| Drafts, publishing and live saves on the site | The site admin signed in to this session |
| Lead Routing, distribution groups, the Websites screen and other Owner-only CRM screens | The CRM account Owner, who also types any typed confirmation |
| Brokerage name, license lines, MLS disclaimer, legal pages | The broker supplies the words; the site admin approves where they go |
| Lead ownership when an agent leaves; whether a requested agent is honoured | The client and broker decide; SI asks, it doesn't decide |

Approvals relayed from an agent or assistant ("Sam says go ahead") aren't approvals: ask the signed-in admin. Full table: `01-rules.md` → "Who approves". The client signs in to WordPress and the CRM themselves; SI never asks for passwords.

## 3. Put the people on the site
1. Read the CRM's Settings → **Team** list and ask which people belong on the site; prefill a draft team member for each approved person (`05-first-session.md` → "Team members from the CRM"). A website profile doesn't need a CRM user.
2. Bios, headshots, license numbers and states come from the person, never from guesses. Leave them empty until then.
3. Replace the sample members: update in place (a live change, approved per profile) or create drafts and publish with approval; set spare samples to Draft (`30-replace-samples.md` → "Fill").
4. **Unlicensed staff** (assistant, coordinator, marketing): a position that doesn't imply a license, license fields empty, no agent subdomain, no listings searches and no buying or selling lead routing (`30-replace-samples.md` → "Rules").
5. Each agent's own listings and sold homes use their own saved searches, from their full MLS agent ID (`20-crm-saved-searches.md` → "Recipes"). Clear a sample saved search ID unless it's the person's own.

## 4. Brokerage name and license lines
- Compliance → Brokerage holds the **brokerage's** license number, shown in every page's footer. An agent's own license goes on their team member profile (`license_number`, `licensed_in`). If the broker says an agent's license must also show site-wide, ask which field (`Pending verification`) (`11-broker-mls.md` → "Ask the client (from their broker or MLS)").
- **Team advertising:** the brokerage name shows wherever the team name is advertised (header or logo area, footer, landing pages, ads). On a Team site, check the header and footer show it; if only the team name shows, flag it for the broker (`03-compliance.md` → "Team advertising").
- A team name other than the brokerage's may fall under the broker's and the state's team-name rules: ask whether the broker approved it (`10-business.md` → "Ask the client").

## 5. Offices (Multi-office brokerages)
- Fill each office: Team → Offices → an office (term): address, phone, email, office hours, photo, intro, saved search ID and up to 3 FAQs. Term saves are live (`32-make-it-yours.md` → "Where it lives").
- Tag each team member with their office, and add `/offices/` to a menu (`32-make-it-yours.md` → "Fill").
- Office listings use a saved search on the office's MLS ID (`20-crm-saved-searches.md` → "Recipes").
- The Checklist's **Offices in Google** row offers office pages to Google only on Multi-office sites (`12-get-found.md` → "The Checklist rows").
- Business Profiles for offices and team agents: `../../specialties/local-presence.md` → "Google Business Profile".

## 6. Lead routing and distribution groups
- Lead routing lives in CRM Settings → Leads & data → Lead Routing, which only the Owner sees. GGMS onboarding usually sets up users and basic routing: read what's there first, and check whether an Automation workflow routes leads instead (`22-crm-lead-routing.md` → "Recommended starting setups (propose, then build with the client's approval)").
- An agent must be a **CRM user** before a rule can send them leads. Adding a user is the Owner's decision and may change what the account costs; SI doesn't send invites (`22-crm-lead-routing.md` → "Routing to a specific agent").
- Starting setups: Team (Buyer agents round-robin, On duty first to claim, a listing specialist, fallback the team lead); Brokerage (groups per office or specialty, fallback the managing broker or office manager); Multi-office (one group per office). Write the proposal in `../../templates/routing-plan.md`. New rules start paused, and the Owner types `ACTIVATE <n> ROUTING RULES` after **Test rules** passes.
- Set the fallback to a named agent: "Contact owner" leaves new website leads unassigned.

## 7. Agent subdomains
- An agent subdomain gives an agent their own address on the site (for example `jane.example.com`). Leads that come in through it go to that agent automatically (`22-crm-lead-routing.md` → "Agent subdomains (teams and brokerages)").
- GGMS help describes CRM Settings → Marketing → Websites → **+ Create Subdomain**. On 2026-12-01 the test CRM's Websites screen (site still on staging) showed only **+ Add website**. `Pending verification`: whether Create Subdomain appears after the domain is connected; check GGMS help ("Access your website and create subdomains") and ask GGMS support if the screen differs. Never use + Add website to make a subdomain.
- On the site, set the team member's **Agent subdomain** field (`team_agent_subdomain`, Position tab) to the same name, so Meet the Team on that subdomain shows only that agent. The field only filters the page.
- **Naming:** `Pending verification`: GGMS hasn't confirmed a naming pattern; ask GGMS support.

## 8. Agents join or leave
Follow `36-client-changes.md`, each step with its own approval:
- **Joins** (`36-client-changes.md` → "An agent joins the team"): CRM user (the Owner), team page draft, routing, saved searches, a WordPress login only if they'll write posts (the site admin or GGMS creates it), reviews only with each reviewer's permission.
- **Leaves** (`36-client-changes.md` → "An agent leaves the team"): ask the client and broker what goes with the agent first. Remove them from routing **before** their CRM user is turned off; set their profile to Draft, not Trash; reassigning their contacts is the Owner's typed confirmation; change their posts' author, never delete posts.
- **The Owner leaves:** ownership changes through GGMS support; never use a departed person's login (`36-client-changes.md` → "The CRM Owner left the company").

## 9. A brokerage switch
Wait for the effective date, list every place the brokerage shows (including team members' license lines and each vendor's wording), get every compliance value from the new broker word for word, and save on the effective date, one screen at a time (`36-client-changes.md` → "The client switches brokerages").

## Done when
- Business type matches the business, and the Owner and site admin are recorded.
- Every person on the site is real, approved and has their own license details and saved searches, or those fields are empty.
- The brokerage name shows wherever the team name does, and license lines came from the broker.
- Multi-office: each office is filled, members are tagged and `/offices/` is in a menu.
- Every website lead source has a routing rule or goes to a named fallback, approved by the Owner.
- Each agent subdomain in use matches its team member's Agent subdomain field.

## Don't
- Don't take approvals relayed from an agent, assistant or broker in place of the signed-in admin's or Owner's own.
- Don't invite CRM users, create WordPress logins or delete users; the Owner and site admin do.
- Don't decide lead-ownership policy for a team or brokerage: ask.
- Don't give unlicensed staff a licensed title, a subdomain or buying and selling leads.
- Don't invent license numbers, designations or subdomain names.
- Don't change routing while leads are coming in without telling the client.
