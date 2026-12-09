# How the site and the CRM fit together

Built from a read of the GGMS template (2026-12-03) and of GGMS's test CRM account (2026-12-02 and 2026-12-03). Every client site is a clone of the template, so its structure matches this map, but its content, IDs and CRM are its own: read the live site and the client's CRM before acting, and trust them over this file when they differ. This file is a map; each row points to the reference with the details. Rules for approvals and saves aren't repeated here: who approves is `01-rules.md` → "Who approves", live saves `04-approvals-and-live-saves.md` → "Saves that go live at once", typed phrases `07-typed-confirmation.md` → "Typed confirmation for sensitive activities", and forks `40-extending.md` → "5. Custom design changes: settings first, then a fork".

**Never use the template account's CRM IDs.** Form IDs, saved search IDs (`SS-…` or 24-character), agent IDs and collections on the template belong to GGMS's test account. A client's CRM has its own (`00-how-the-template-works.md` → "What belongs to GGMS, not the client").

## Site structure map

### Post types
"Abilities" means `acf/create-…`, `update-…`, `view-…` and `delete-…` for the type, plus a list ability. A type without them is written in the browser on its edit screen.

| Type (name) | Address | Hub page | What it's for | Abilities | Detail |
|---|---|---|---|---|---|
| Posts (`post`) | `/<name>/` | Blog `/blog/` | Blog posts, optional related communities and homes | None: Posts → Add New in the browser | `33-after-launch-and-blog.md` |
| Pages (`page`) | `/<name>/` | — | Main pages with their own Elementor layout; GGMS IDX and legal pages | None (Elementor editor, in the browser) | `00-how-the-template-works.md` → "Main pages" |
| Communities (`community`) | `/communities/<city>/<name>/` (City, County and ZIP code pages one level up) | `/communities/` | Area pages, one template per community type | Yes | `31-your-areas.md` |
| Guides (`guide`) | `/guides/<name>/` | `/guides/` | Downloadable PDF guides behind a form | Yes | `41-landing-pages-and-guides.md` → "Guides (downloadable PDFs)" |
| Landing pages (`landing_page`) | `/lp/<name>/` | None (hidden from search) | Ad and campaign pages | Yes | `41-landing-pages-and-guides.md` |
| Listing stories (`listing_story`) | `/ls/<address>/` | `/listing-stories/` | One page per home the client markets | **None: edit screen only** (REST drafts as the one exception) | `37-listing-stories.md` → "Create a story, step by step" |
| Market reports (`market_report`) | `/market-reports/<name>/` | `/market-reports/` | Monthly area reports | Yes | `33-after-launch-and-blog.md` → "Market reports, not market update posts" |
| Open positions (`career`) | `/careers/<name>/` | Join our team `/careers/` | Job openings (Team and Brokerage sites) | Yes | `34-services-and-careers.md` → "Careers" |
| Services (`service`) | `/services/<name>/` | `/services/` | One page per service | Yes | `34-services-and-careers.md` → "Services" |
| Team members (`team_member`) | `/team/<name>/` | Meet the Team `/team/` | Agent and staff profiles | Yes | `06-teams-and-brokerages.md`, `30-replace-samples.md` |
| Testimonials (`testimonial`) | `/client-stories/<name>/` | Reviews `/reviews/` (also shown on Home and services) | Client reviews | Yes | `30-replace-samples.md` |
| Vendors (`vendor`) | `/vendors/<name>/` | Preferred Vendors `/vendors/` | Preferred vendors | Yes | `30-replace-samples.md` |
| Tracking links (`ggms_tracking_link`) | Private, no page | — | Tagged links for posts, emails and print | Yes (made from the WordPress toolbar → Tracking link) | `71-tracking-setup.md` |

### Taxonomies
| Post type | Taxonomies (public page, where there is one) | Detail |
|---|---|---|
| Communities | Community types (picks the page template: City, Neighborhood, Subdivision, Building, ZIP code, Collection, County); Cities and Regions (group communities, no page); Lists (Featured); Features `/community-features/<name>/`; School districts and schools `/school-districts/<name>/`; Builders `/builders/<name>/`; Places `/homes-near/<name>/` (hub `/homes-near/`) | `31-your-areas.md` |
| Team members | Offices `/offices/<name>/` (hub Our offices `/offices/`, Multi-office sites); Positions; Team page visibility | `06-teams-and-brokerages.md` |
| Services | Service page layout ("With homes for sale", set when the page has a saved search) | `34-services-and-careers.md` |
| Testimonials | Client roles | `30-replace-samples.md` |
| Vendors | Vendor categories, image style, Vendors page visibility | `30-replace-samples.md` |
| Listing stories | Listing statuses (the status drives the page) | `37-listing-stories.md` → "What it is" |
| Posts | Categories `/category/<name>/`; Tags (a post with a saved search gets the "Show homes" tag and the blog-with-homes template) | `33-after-launch-and-blog.md` |
| Pages | Page groups (System, Authentication, Legal; admin only) | — |

The template ships placeholder terms that the client replaces or leaves unused (`30-replace-samples.md` → "Samples and lists of posts", `31-your-areas.md` → "Fill").

### Site Settings
| Screen | Tabs | What it controls | Detail |
|---|---|---|---|
| Checklist | (built by script) | Build-order to-do list, template version | `05-first-session.md`, `00-how-the-template-works.md` → "Template version" |
| Business | Your business, Contact, Map, Online profiles, Recognition, Sold homes | Business type and details, map and search map area, site-wide Recently sold search | `10-business.md`, `20-crm-saved-searches.md` → "Where saved search IDs go" |
| Compliance | Brokerage, MLS and REALTOR®, Legal and privacy | License lines, MLS disclaimer, texting, cookie consent | `11-broker-mls.md`, `03-compliance.md`, `71-tracking-setup.md` |
| Website | Branding, Announcement, Header, Layout, Page headlines, Bottom of pages, Pages, Connections, then Customizations | Look, header, wording; Connections holds the form IDs, tracking IDs and lead values; Customizations records forks | `32-make-it-yours.md`, `21-crm-forms.md`, `71-tracking-setup.md` |
| Home page | Top, Listings, Communities, Our services, About, Reviews, Home value, Blog, FAQ, Closing | Every Home page section, including its saved searches | `32-make-it-yours.md` → "Fill" |
| Service order, Team order, Vendor order, Vendor page settings | — | Card order on hub pages; the vendors disclaimer | `34-services-and-careers.md`, `30-replace-samples.md` |

### Theme Builder parts
None of these is edited in place; a change is a setting first, then an acknowledged fork.
- **Site-wide:** the header (menu, search bar, account menu, and the `GGMS site scripts` global widget that applies settings and tracking) and the footer (menus, compliance lines). Both apply to every page.
- **Singles:** one per post type; communities have one per community type plus a fallback; services have three (standard, Home valuation form, with homes); posts have two (standard, with homes); plus the 404 page.
- **Archives:** blog category, author, search results, and the pages for features, school districts, builders, places and offices.
- **Loop items:** team card, community card, vendor card.
- **Embedded templates and global widgets:** shared community sections (free guides, nearby places, term video and photos), community scripts and shared CSS, service page widgets, share buttons and the site scripts widget. There are no popups.

### Components and global styles
- **Components:** 24 on the template (2026-12-03): page hero, page top text, FAQ section, hub FAQ, closing call to action, review card and links, Buy and Sell cards, the community sections (at a glance, details, highlights, spotlights, video, home value, FAQ, more communities, communities we serve, browse by feature, school district or builder, homes near places) and the service sections (steps, tips, reviews).
- **Global classes and variables:** 76 classes and 41 `--ggms-*` variables on the template carry every style. GGMS IDX → Appearance sets the brand colour, corners, fonts and Light or Dark (`32-make-it-yours.md` → "Settings first: the list to check before any design fork"). The Elementor kit's old global colours are still Elementor's defaults and unused: leave Appearance → "Inherit from theme" off.

### Hub pages and menus
- **Hubs:** Communities, Services, Blog, Free guides, Market reports, Homes near local places, Listing stories, Meet the Team, Preferred Vendors, Reviews, Our offices, Join our team. Other main pages: Home, About, Contact, Privacy Policy, Terms of Service, Accessibility (`00-how-the-template-works.md` → "Main pages").
- **Menus:** Main Menu (header), and Footer: Buy, Footer: Sell and Footer: Company, shown by the footer's own menu widgets. Menu edits are live saves (`32-make-it-yours.md`).

### GGMS IDX pages and widgets
GGMS's plugins provide these; never edit or duplicate them (`01-rules.md` → "Off-limits even with approval").
- **Pages:** `/search/` (search results), `/property/` (listing details), `/account/`, `/account/settings/`, `/account/saved-searches/`, and `/auth/sign-in/`, `/auth/sign-up/`, `/auth/verify-email/`, `/auth/recover-password/`, `/auth/reset-password/`.
- **Widgets on template pages:** Featured Properties (every listings section; reads the page's saved search field), IDX Search Bar (header, Home, service pages), the account menu (header) and the GGMS CRM Form (every form).
- **Settings:** GGMS IDX → Appearance (a live save, `32-make-it-yours.md`) and Registration (GGMS's; `21-crm-forms.md` → "Which form each page uses").

### Rank Math
- **Sitemaps:** `/sitemap_index.xml` lists the public post types and taxonomies; landing pages stay out. Check each listed sitemap opens before indexing (`12-get-found.md` → "Rules").
- **Redirects:** the template ships one (`12-get-found.md` → "Rules"). Rank Math adds a 301 by itself when a published post's address changes (`35-site-migration.md` → "Changing a published post's address makes a redirect by itself").
- **Schema:** automatic from the fields and Site Settings (`13-ai-search.md` → "The schema rule").

### Tracking
- Website → Connections: Google tracking ID, Meta Pixel ID, Microsoft UET tag ID and lead values; Compliance: cookie consent. All empty or default on a new clone (`71-tracking-setup.md` → "Setting up tracking").
- The site scripts add campaign data to forms on landing pages and listing stories, and send lead events (`70-performance.md` → "The site's events (GA4 and the dataLayer)").
- GGMS's CRM activity tracker runs on every page from the plugin (`71-tracking-setup.md` → "Privacy policy inventory").

## Which account is this?
The GGMS agency ID ties a site to its CRM account. Read it at the connection check and keep it in the profile's `buildout.crm_account` (`02-connections.md` → "How to check", step 5). Use it to confirm SI is in the right account before any CRM or site change, and in reports and automations. On a clone it's the client's own ID; an ID copied from the template would be the GGMS test account's.

## What the site needs from the CRM
| Feature | Where it lives on the site | CRM object it needs | How they connect | Who creates it | What breaks if it's missing | How to check | Detail |
|---|---|---|---|---|---|---|---|
| Listings sections | The saved search field on each page type and Site Settings | An agent saved search | ID typed into the field | The client, or SI in the client's CRM | Empty field: the section hides (except the five widgets in `20-crm-saved-searches.md` → "Where saved search IDs go"). A template sample ID: the test account's search, not the client's area | Page signed out: count, sample homes, "View all" | `20-crm-saved-searches.md` → "Check it, then flag it" |
| A brand-new saved search | Any listings section | The search reaching the listings feed | Automatic | GGMS's platform | About 7 minutes of the default feed | Wait, then recheck signed out | `20-crm-saved-searches.md` → "Build a saved search in the CRM" |
| Contact page form (also services, careers, listing stories, landing pages set to `site`) | Website → Connections → Contact page form ID, else the widget's own form | A published CRM form with first name, last name, email and phone mapped | Form ID in the field or the widget setting | GGMS at onboarding; the client or SI for a replacement | No form, or "Unknown Contact" leads | Signed-out HTML, then one approved test | `21-crm-forms.md` → "Which form each page uses" |
| Home value form | Website → Connections → Home value page form ID, else the widget's own form | A CRM form with name, email, phone and address | As above | As above | As above | As above | `21-crm-forms.md` → "Which form each page uses" |
| Guide Download form | The guide template's own widget | A CRM form (first name, last name, email) | Widget setting | GGMS | Guides can't be requested | Each guide signed out | `21-crm-forms.md` → "Find forms that are missing or broken" |
| Landing page and listing story forms | `lp_form` and `lp_form_id`; `ls_form_id` | A CRM form | ID in the field | The client, or SI | No form, or one that isn't in the CRM | As above | `41-landing-pages-and-guides.md` → "The form", `37-listing-stories.md` |
| Form consent and legal links | Each CRM form; `/terms-of-service/`, `/privacy-policy/` | The form's consent settings and the CRM's business name | Form settings; fixed site addresses | GGMS and the client (wording from the client's lawyer) | Blank business name or broken links in consent | Open each form signed out | `24-crm-contacts-and-messaging.md` → "Texts: consent and timing" |
| Follow-up | Every form | An Active Form Submitted workflow that can send | The trigger lists the form | The client, or SI | "No follow-up" | Automation, then a test lead's timeline | `23-crm-follow-up.md` → "Every form needs a follow-up workflow" |
| Sign-ups and property inquiries | GGMS IDX registration, listing pages | A workflow for each source | Trigger options `Pending verification` | The client, or SI | No follow-up for those leads | Newest contact's timeline | `23-crm-follow-up.md` → "Leads that don't come from a CRM form" |
| Lead routing | Every lead | Lead Routing (Owner only) or a routing workflow | Automatic | GGMS sets basics; SI proposes | Leads with no owner | Test rules; the newest lead's owner | `22-crm-lead-routing.md` |
| Per-agent landing pages | Landing page → Agent (`utm_content=agent-<name>`) | A rule on Marketing campaigns › Content; the agent as a CRM user | Campaign value on the lead | SI proposes; the CRM Owner | Lead goes to the fallback; see "Before trusting the CRM" | One approved test | `41-landing-pages-and-guides.md` → "Routing the leads" |
| Agent subdomains | Team member → Agent subdomain | A CRM subdomain for that agent | Same name in both | The CRM Owner or GGMS; SI fills the field | Field alone does nothing; subdomain alone shows the whole team | Open the subdomain signed out | `22-crm-lead-routing.md` → "Agent subdomains (teams and brokerages)" |
| Agents who get leads | Team member pages | A CRM user per agent | Manual | The CRM Owner | A team page alone can't receive leads | Settings → Team | `22-crm-lead-routing.md` → "Routing to a specific agent" |
| Sending | Follow-up, alerts, texts | A sender identity or connected mailbox; a Property Alerts sender identity; a texting number and registration | CRM settings | GGMS onboarding with the client | Nothing reaches the lead | "Before trusting the CRM" | `23-crm-follow-up.md`, `26-email-sending.md` |
| Sign-up, sign-in and account pages | `/auth/…`, `/account/…` | Visitor accounts (CRM contacts) | Automatic | GGMS | No registration leads | `/auth/sign-up/` signed out | `21-crm-forms.md` → "Which form each page uses" |
| Visitor saved searches and alerts | `/account/saved-searches/` | The visitor's searches; the alert sender | Automatic | The visitor | Alerts don't arrive while the alert sender is missing | "Before trusting the CRM" | `24-crm-contacts-and-messaging.md` → "Listing alerts" |
| Activity tracker | Every page | GGMS's tracking service; a signed-in IDX visitor | Automatic (plugin) | GGMS | No activity on contacts; website triggers can't fire | Settings → Beacon Events | `81-glossary.md` → "CRM" |
| Forms and listings calls | Every page | The CRM's agency and website record, with the site's domain | Automatic | GGMS | A CRM outage stops forms and search on every site | A form and a search signed out, after any domain change | `14-launch.md` → "6. Launch-day signed-out checks" |
| WordPress sign-in and domain | CRM Websites screen | The site's Websites record | Sign-in link from the CRM | GGMS; the client runs Manage domain | Sign-in from the CRM fails | Websites screen (see "Before trusting the CRM") | `02-connections.md` → "How to check", `14-launch.md` → "2. Connect the domain" |
| Prefill | Business, Compliance, Team members | CRM Company, Branding, Profile | Copied by hand (two copies, not synced) | SI reads; the client confirms | Values differ between CRM and site | Compare both | `05-first-session.md` → "3. Prefill, then confirm" |

## What the CRM needs from the site
| CRM feature | What it needs from the site | What happens without it | Detail |
|---|---|---|---|
| Saved Searches "Unused" and "Referenced on" | To see the IDs in the site's fields | It can't: searches used on pages show "Unused". Never trust the label | `20-crm-saved-searches.md` → "Where a search is used" |
| Listing alert emails | Listing links that open on the client's site | Where alert links lead, and whether they use the client's domain, is `Unknown` | `24-crm-contacts-and-messaging.md` → "Listing alerts" |
| Website and IDX engagement triggers, contact activity | The tracker on every page, a signed-in IDX visitor, a working tracking service | Triggers never fire for anonymous visitors | `81-glossary.md` → "CRM" |
| Form Submitted → Advanced settings (one website or UTM source) | The site's website and campaign values on each submission | If campaign values aren't stored, a UTM-limited workflow enrolls nobody | `23-crm-follow-up.md` → "Every form needs a follow-up workflow" |
| "Website Registration" origin | GGMS IDX registration on the site | The origin doesn't prove a website sign-up (see "Before trusting the CRM") | `22-crm-lead-routing.md` → "Where website leads come from" |
| Subdomain lead assignment | The site served on the subdomain and the Agent subdomain field set | Meet the Team shows the whole team there | `06-teams-and-brokerages.md` → "7. Agent subdomains" |
| Consent links in forms | Published Terms of Service and Privacy Policy that list the CRM's data flows | Broken consent links; a policy that misses the tracker | `71-tracking-setup.md` → "Privacy policy inventory" |
| SendGrid "Configure Website" and sender identity | The site's real domain | Pre-filled with the CRM's internal site name, not a domain (seen 2026-12-02): GGMS onboarding or the client sets the real domain | `26-email-sending.md` |
| Agent profile on IDX pages | The IDX agent card renders CRM Profile fields | The CRM doesn't check Profile links when they're saved (seen 2026-12-02); whether the card prints them as links is `Pending verification`. Check the card signed out after an edit | `05-first-session.md` → "3. Prefill, then confirm" |
| Text and call workflows | A phone stored on the contact by the form's mapping | Texts can't reach the lead | `21-crm-forms.md` → "Test a form" |
| Leads by source, source-based routing | A lead source on website leads | Website form leads may have none (see "Before trusting the CRM") | `73-monthly-review.md` → "What to look at, in order" |
| A listing story's inquiry count | Its own form (`ls_form_id`) | Stories that share the Contact page form can't be counted apart | `37-listing-stories.md` → "Seller update report" |

## Before trusting the CRM
Seen in a GGMS test account on the dates given. The test account runs the same CRM build as clients, so expect the same on a client's CRM until a check there shows otherwise. GGMS may fix any of them at any time: check, don't assume either way.

| What was seen | What SI does |
|---|---|
| **Workflow email route** (2026-12-03): with no sender identity, workflow, one-to-one and bulk email went out through the agent's connected Gmail. A workflow email held overnight by quiet hours was never sent (2026-12-02; cause `Pending verification`), and the run still showed the step done | Check both paths (sender identity, connected mailbox). After the first real lead, read the lead's timeline and ask the agent to check their Sent folder; never take a "done" run as proof of sending |
| **Quiet hours** (2026-12-03): the email waits, but the workflow carries on, so later steps (a wait then "if replied", a task, a text) run before the email leaves and "Last contacted" is set early. The window is stored as UTC date-times and may shift an hour at daylight-saving changes (`Pending verification`) | Read the client's quiet hours; warn that steps after an email may run first; don't promise exact times near the window's edges |
| **Listing alerts sender** (2026-12-02 and 2026-12-03): every alert run reached "0 recipients"; Force send says listing alert emails aren't set up and asks for a Property Alerts sender identity. The Apply listing alert step and scheduled runs give no warning. Only new-listing matches send; price, status and open house alerts don't yet | Before promising alerts (including the "get alerts" promise of a visitor's saved search), check the agency's Property Alerts sender identity and an alert's Last sent and recipient count. Offer new-listing alerts only |
| **Texts report success** (2026-12-03): a Send text step finished "Completed" with no texting number and no phone on the contact | Check the number and the contact's phone; don't read "Completed" as sent |
| **Phone on form leads** (2026-12-02): a mapped phone was stored in the contact's custom data, not its phone list; the "Phone is not empty" filter still matches those contacts | Check the phone on the contact record, not with the filter (`21-crm-forms.md` → "Test a form") |
| **Lead source** (2026-12-02): a real contact-form lead had no lead source, no origins and no campaign data; contacts made through the API got "Website Registration" | Don't build routing or reports on source for form leads until a test lead shows a source; route and count by form name |
| **UTMs not stored** (2026-12-02): no campaign data or click IDs were stored on any contact | Treat `utm_content` routing and UTM-limited triggers as `Pending verification`: one approved landing page test, then read the contact's Marketing campaigns; if empty, route by form |
| **Contact Created** (2026-12-02): the trigger fired only for contacts made through the API, not for website-form or hand-entered contacts | Don't rely on Contact Created for website leads; use Form Submitted |
| **Two routers** (2026-12-02): Lead Routing rules and a "Lead Routing Rules" workflow both acted on the same lead within a second; the workflow branches on origin, which is unreliable (above). New agencies may receive the same workflow (`Pending verification`) | Read Automation before proposing rules; agree one router with the client (`22-crm-lead-routing.md` → "Recommended starting setups") |
| **Routing reports** (2026-12-02): the Run lead routing step has its own fallback, different from Settings; Routing history misses assignments made by the workflow and by fallbacks | Check the lead's owner on the contact, not only Routing history |
| **Pausing a workflow** (2026-12-02): every contact in the middle of it was unenrolled and never resumed, with no warning | Before any workflow pause, read its in-progress enrollments and tell the client they'll be dropped; consider pausing one step instead (`23-crm-follow-up.md` → "Every form needs a follow-up workflow") |
| **Unsubscribe and footer** (2026-12-02): `{{unsubscribeLink}}` was blank and bulk email went out with no footer or postal address | Block any send to many until a test shows a working unsubscribe and the postal address (`24-crm-contacts-and-messaging.md` → "Broadcasts (one message to many)") |
| **New saved search** (2026-11-24): a page showed the default feed for about 7 minutes after the search was made | Wait, then recheck signed out before changing anything |
| **Older saved searches** (2026-12-03): a search stored as "Bedrooms>4" opened with no bedroom rule in View and Edit, and saving would likely overwrite the stored rule | Don't save an older search from Edit; build a new one and move the pages to it |
| **"View all homes" address** (2026-12-03): the address the search page rewrites to drops the city, so reloading, sharing or bookmarking it shows the whole market | Never copy that address into a field, menu, ad or email; link to the community page |
| **City filter** (2026-12-03): a Clearwater search returned a Clearwater Beach listing; the city list has duplicates that differ only by capitals | Check the cities in the preview (`20-crm-saved-searches.md` → "City searches include similar names") |
| **Tracking service** (2026-12-02): every request to the CRM's tracking service failed, events aren't retried, and Beacon Events showed "no entries" instead of an error. The tracker sets cookies and reports visits even after a visitor opts out | Don't promise behaviour-triggered workflows; an empty Beacon Events screen isn't proof of no visits; list the tracker in the privacy inventory |
| **CRM outage** (2026-12-03, about 30 minutes): every CRM call failed, so forms and listings on every site failed with no site fault | When forms and search fail together, suspect the CRM first and change nothing on the site (`38-incidents-and-requests.md` → "The site is down, slow, or a listings search is broken") |
| **Websites screen** (2026-12-03): the working Edit in WordPress button sat on a row labelled "Untitled website · Draft", and the sign-in link's token is in the page as soon as it loads | Open the screen only when needed; never copy or paste that link |
| **Forms** (2026-12-02): editing a draft form publishes it; Store response can be on with no Field chosen and saves without a warning | Check each mapping names a Field; expect any edit to publish the form (`21-crm-forms.md` → "When someone asks for a new form") |
| **Email capitals** (2026-12-03): an email with capitals made a second contact through the API; whether site forms and IDX do the same is `Pending verification` | Check for near-duplicates before a merge request |

## Don't
- Don't copy an ID, form or search from the template or GGMS's test account into a client site.
- Don't report a CRM feature as working from its own success screen; check the result (the email, the contact, the page).
- Don't change the site to work around a CRM fault; tell the client and GGMS support.
