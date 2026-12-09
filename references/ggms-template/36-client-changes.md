# Changes to the client later: brokerage, service area, language, lost records, a departed Owner

These are routes for big changes after the build. Each one follows `01-rules.md` (live saves, typed confirmation for sensitive activities, the undo log) and ends with a session report. Plan a multi-step change (an agent joining or leaving, a brokerage or MLS switch, a new broker of record, a new CRM Owner) in `../../templates/client-change-plan.md`.

## The client switches brokerages
1. **Wait for the effective date.** Nothing changes on the site before the license transfer is effective; ask for the date and the new broker's name.
2. **List every place the brokerage shows:** Compliance → Brokerage (name, website, license number, licensed in), the footer license line, the header brokerage logo setting, the MLS disclaimer and logo (if the MLS changes too: `11-broker-mls.md` → "When the client's MLS changes"), the Vendors disclaimer and each vendor's relationship wording, team members' license lines, legal pages, landing pages and ads, the Google Business Profile and other profiles (the client updates those).
3. **The new broker supplies and approves the wording** for every compliance value, word for word (`01-rules.md` → "Who approves"). Vendors approved by the old broker are re-approved or set to Draft.
4. Save on the effective date, one screen at a time, recording old values in the undo log; check a signed-out page's footer.
5. The CRM: lead routing, sender identities, phone numbers and texting registration may change with the brokerage; that's GGMS onboarding's (`80-ggms-resources.md`).

## A new broker of record at the same brokerage
The brokerage stays the same, so none of the brokerage switch steps apply. Compliance → Brokerage has no field for the broker's own name (`11-broker-mls.md` → "Where it lives"): ask the new broker whether any line on the site changes, such as the license line (`license_number`), a broker name in the legal pages or the Vendors disclaimer (`03-compliance.md`). Whether any template text names the broker of record is `Pending verification`. The new broker supplies each changed value word for word, and the site admin approves where it goes (`01-rules.md` → "Who approves"). Save each change as a live save with the old value recorded, and check a signed-out page's footer.

## A new or changed service area
1. Record the new area in the profile (`60-buildout-strategy.md` → section 1) after the client confirms it.
2. Business → service area (live save); regions and Located in for the new places; new City pages first, then their neighborhoods (`31-your-areas.md`), as drafts, with saved searches checked against the client's own MLS feed (a search for the new city should return listings; if it doesn't, the feed may not cover it: ask GGMS).
3. **The old area:** pages stay published unless the client asks; set them to Draft only with approval (more than 10: typed confirmation). Remove them from Featured and menus first. After launch, a page taken down for good needs a 301 to the closest page, or a 404 if none fits (`35-site-migration.md`).
4. Market reports: start a series for the new area; old reports stay as the archive (`33-after-launch-and-blog.md`).

## A second language (for example Spanish)
- First, fill Site Settings → Business → **Languages** (`business_languages`) with every language the business serves in; it shows on the Contact page, and team members and vendors have their own Languages field (`42-client-types.md` → "Bilingual sites (for example English and Spanish)").
- The template has no multilingual feature. Offer, in order: a change request to GGMS (recommended, since every client could use it); a few site-only pages in the second language for the most important topics (`40-extending.md`), with language tags set; never machine-translated pages published unread.
- Translation is done or reviewed by a fluent person the client trusts; Fair Housing and compliance wording is translated and approved by the broker too.
- GGMS IDX search and property pages stay in English. Don't promise hreflang or a language switcher unless GGMS builds it.
- Advertising in another language is allowed; targeting or excluding people by national origin isn't (`01-rules.md` → "Fair Housing and compliance").

## A returning client whose records are lost
When the profile, session reports or undo log can't be found:
1. Say so plainly, and rebuild what you can from the site itself: the Checklist, Template version, Website → Customizations (forks and site-only additions), Site Settings as they are now, recent posts and their revisions, Rank Math redirects, and the CRM's Settings → System → **Event Logs**.
2. Don't assume earlier approvals carry over: confirm the profile again (`05-first-session.md` → section 3 of the session script).
3. Start a new undo log from today and agree where the files live, so it doesn't happen again.

## The CRM Owner left the company
- Ownership of the CRM account is changed through GGMS support (no transfer control was seen in the CRM, 2026-12-02; the route is `Pending verification`), never by SI and never by sharing the old login. Never use a departed person's login or rely on their earlier approvals.
- Until the transfer: CRM-wide actions that need the Owner wait (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities").
- Check where leads go: rules, distribution groups and the fallback may still name the person who left (`22-crm-lead-routing.md`). Changing routing needs the new Owner.
- On the site: their team member page, their agent subdomain, landing pages with them as the Agent, Listing stories naming them, and author bylines. Each change follows the normal approvals; set their profile to Draft rather than deleting it.

## The client leaves GGMS
SI helps the client leave cleanly but doesn't move the site anywhere. Steps:
1. **Confirm it's their decision** and who signs: the site admin and, for CRM data, the CRM account Owner.
2. **Their own accounts stay theirs:** Search Console, GA4, Tag Manager, Google Ads, Bing, Business Profile and Meta. List GGMS's access recorded in `buildout.connections` and give the steps to remove it (`72-give-ggms-access.md` → "Give GGMS access", "Removing GGMS"). SI never removes users itself.
3. **The domain stays theirs** at their registrar. Pointing it elsewhere is a DNS change the client or their new provider makes. Until then the GGMS site keeps answering. Remove any registrar delegate access GGMS had.
4. **Website content, the CRM's contacts and history, and backups:** how GGMS hands these over (exports, timing, what's included) is `Unknown`: the client asks GGMS support (support@ggms.com). SI doesn't export the database, download the site or copy contacts (`08-when-things-go-wrong.md` → "Backups").
5. **Before anything goes dark:** the client's new site has its redirects ready, as in `35-site-migration.md` sections 5 and 6, with the roles reversed. SI can prepare the old→new map from this site's pages as a file for the new provider.
6. **Record it** in the session report, and don't change the site after the client says they're leaving unless they ask.

## An agent joins the team
In this order, each with its own approval:
1. **CRM user:** adding a CRM user is the CRM account Owner's decision and may change billing (Settings → Team). SI doesn't add it.
2. **Team page:** draft a Team member post from the details the agent gives (`30-replace-samples.md` → Team members; check the Team positions term exists). Publish with approval.
3. **Lead routing:** if the agent should get leads, the Owner adds them to a distribution group or rule (`22-crm-lead-routing.md`), recorded in `../../templates/routing-plan.md` (a group's members: the Owner's normal approval; turning on, reordering or deleting rules, or changing a rule's priority or the fallback: the typed confirmation in `07-typed-confirmation.md`; see `01-rules.md` → "Who approves").
4. **Saved searches and pages:** only if the agent owns an area; check no two pages share one saved search (`60-buildout-strategy.md`).
5. **WordPress login** (only if they'll write posts): the site admin or GGMS creates it; SI never creates accounts. Bylines: `33-after-launch-and-blog.md`.
6. **Reviews** naming the agent: only with each reviewer's permission, word for word.

## An agent leaves the team
Ask the client and broker first what goes with the agent (leads, listings, reviews). Then, each with its own approval:
1. **Team page:** set their Team member post to Draft (a live change), not Trash, until the client decides; remove them from any page or Collection that names them.
2. **Leads and contacts:** reassigning their contacts is a bulk action (`ASSIGN 40 CONTACTS TO SAM`, typed by the CRM Owner). Their open follow-up tasks go with the reassignment (`Pending verification`).
3. **Lead routing:** the Owner removes them from distribution groups and rules before their CRM user is turned off, so no new lead lands with them (record the change in `../../templates/routing-plan.md`; a group's members: the Owner's normal approval; turning on, reordering or deleting rules, or changing a rule's priority or the fallback: the typed confirmation in `07-typed-confirmation.md`; see `01-rules.md` → "Who approves"). Check the fallback.
4. **Posts they wrote:** change the author of the named list to the client's own user (`30-replace-samples.md` → "Samples and lists of posts", the "Status changes to a list of posts" item, step 4). Don't delete posts.
5. **Listing stories** of listings that left with them: set to Draft with the client's OK.
6. **Reviews naming them:** keep, set to Draft or Trash as the client and broker decide.
7. **WordPress login and CRM user:** the site admin and the Owner remove or change them; SI never deletes users.
8. **Agent subdomain:** if they have one (`06-teams-and-brokerages.md` → "7. Agent subdomains"), ask GGMS or the CRM Owner to remove it or point it elsewhere (`Pending verification`: the exact CRM steps), and clear their **Agent subdomain** field (`team_agent_subdomain`, Position tab). Until the subdomain is removed, leads that come in through it still go to them.
9. **Landing pages with them as the Agent** (`41-landing-pages-and-guides.md` → "Routing the leads"): change the Agent, or set the page to Draft with approval. The client pauses any ads that point there.
10. **Their saved searches:** clear the profile's `team_saved_search_id` and `team_sold_saved_search_id` when it goes to Draft, and check any page or listing alert that uses their searches (`20-crm-saved-searches.md` → "Where a search is used"). Ask before deleting a search.

## The office moves or the phone number changes
One change shows in many places; update them together, each as a live save with the old value recorded (`04-approvals-and-live-saves.md` → "Saves that go live at once"):
- Site Settings → Business: the address, phone and email in Contact, and the pin in Map (`10-business.md`).
- Business → Map → **Search map area**, if the service area moved (`32-make-it-yours.md`).
- Rank Math → Local SEO, if the site uses it (`12-get-found.md`).
- Offices (multi-office sites): the office's term fields (`06-teams-and-brokerages.md`).
- Outside the site, for the client: the CRM's company details, the Google Business Profile (a new address can need verifying again) and other directory listings, so the name, address and phone match everywhere.
- Check signed out afterwards: the footer, Contact page, Office pages and the business's structured data show the new details.

## The business is renamed or rebranded
Ask whether the broker has approved the new name (`10-business.md`). Then list every place the name shows and change them one screen at a time:
- Website → Branding (business name, logo, site icon) and Business → Contact (`10-business.md`); Rank Math's local business name (`12-get-found.md`).
- Pages, posts and FAQs that mention the old name (search the content; each change to a published post is a live save); the About page; landing pages.
- The footer's brokerage and license line only if the brokerage changed (the broker's wording: `11-broker-mls.md`, and "The client switches brokerages" above).
- CRM: sender name and email signature, form names shown to leads, message templates (the client or Owner approves each).
- Email signatures and business cards carry the brokerage name and license line as the broker requires (`03-compliance.md` → "Team advertising").
- Off the site (the client changes them): Google Business Profile, social profiles, review site profiles, ad accounts (`39-off-site-marketing.md`).
- A new domain is a migration: `35-site-migration.md`. An address change on the site makes a 301 (`35-site-migration.md` → "Changing a published post's address makes a redirect by itself").

## Done when
- The change is complete on the site and in the CRM, every compliance value came from the right broker, and the undo log and session report record it.
