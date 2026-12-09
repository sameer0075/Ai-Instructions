# Glossary: template, website, CRM and real estate terms

For the client, their agents and SI. Terms are grouped by where they appear. "Template" means the GGMS standard IDX website template that client sites are copied from. For GGMS's own definitions of industry and platform terms, see https://www.ggms.com/glossary/ (check it for terms not listed here; it's updated often).

## The template and the website
| Term | Meaning |
|---|---|
| **Template site** | The GGMS standard website every client site is copied (cloned) from. Shared design; the client's words go in fields |
| **Clone** | A copy of the template made for a new client. What's on the template at that moment is what the client starts with |
| **Template version** | The version of the template a site is on (for example v1.58.0), shown on Site Settings → Checklist with the list of **Applied updates** |
| **Update recipe** | GGMS's step-by-step instructions to bring a client site from one template version to the next. GGMS runs them, not SI |
| **Site Settings** | The WordPress admin menu holding the site's settings: **Checklist**, **Business**, **Compliance**, **Website**, **Home page** |
| **Checklist** | Site Settings' to-do list. Checks the live site in steps: Get ready to launch (six steps on current template versions: Your business; Broker, MLS and legal; Your people and reviews; Leads and listings in GGMS CRM; Words Google shows; Go live), Your areas, Make it yours, After launch |
| **Sample content** | Placeholder content in a new site: words in square brackets (`[Business Name]`, `[Area]`, `[City Name]`; on landing pages `[Area]` is a working token that `?area=` fills, not sample text), `example.com` emails, 555 phone numbers, `[Sample]` reviews and photos. Replace or remove before launch. Where each kind lives: `30-replace-samples.md` (people, reviews, vendors, About), `31-your-areas.md` (sample communities such as Clearwater and the pages inside them), `32-make-it-yours.md` (home page, services, landing pages), `33-after-launch-and-blog.md` (starter posts, market reports), `37-listing-stories.md` (sample listing stories) and `01-rules.md` → samples |
| **Business type** | Business → Your business: Solo agent, Team, Brokerage or Multi-office brokerage. Changes wording and which pages show |
| **Service area** | Business → Your business: the area the client serves, as it finishes "homes for sale in ___". Used in titles and text |
| **Website screen tabs** | Branding (name, tagline, logos, icon), Announcement (top bar), Header, Layout (look, page tops, sections), Page headlines (each hub page's headline and intro), Bottom of pages (footer), Pages (page-specific words), Connections (form IDs, tracking IDs, lead values) |
| **Home page screen tabs** | Top, Listings, Communities, Our services, About, Reviews, Home value, Blog, FAQ, Closing |
| **Compliance screen tabs** | Brokerage, MLS and REALTOR®, Legal and privacy (legal pages date, cookie consent, "We send text messages") |
| **Essentials / All fields** | The switch on each content edit screen: Essentials shows what most pages need; All fields adds the extras |
| **Copy field guide** | A link on edit screens that copies a plain-text guide to every field, for AI tools |
| **Page headlines** | Website → Page headlines: the headline and intro at the top of each hub page (Services, Communities, Team…) |
| **Lead values** | Website → Connections: a dollar value per lead type, sent with lead events to Google Analytics, Google Ads, Meta and Microsoft Ads; GGMS defaults until changed |
| **Tracking link** | A link to a site page with campaign tags (`utm_…`), made from the WordPress toolbar, for ads, emails and print |
| **Landing page** | A page for one ad or campaign at `/lp/<name>/`: no menu, not in search engines, one form |
| **Fork** | A design change Site Settings no longer control (a card design, the hero treatment, the header layout, site-wide styles). Built as a copy (`Client – <name>`) or an override in Appearance → Customize → Additional CSS; the client acknowledges first that template updates won't reach it (a `Client – Header` or `Client – Footer` copy still gets the kit's CSS fixes and the shared scripts). Listed in Website → Customizations (`40-extending.md` → section 5) |
| **Customized copy** | A fork built as a copy of a template design (`Client – <name>`); the original stays unchanged |
| **Site-only addition** | A content type, field or design only this client has, named with `client_`, never editing `ggms_` items |
| **Change request** | A short spec sent to the template owner or GGMS for something every client could use |

## Content types (what each page is)
| Term | Meaning and address |
|---|---|
| **Community page** | A page about one area, with homes for sale from a saved search: `/communities/<city>/<name>/` |
| **Community type** | County, City, Neighborhood, Subdivision, Building, ZIP code or Collection |
| **Collection (community)** | A community page for one niche the client chooses, such as "Condos in Clearwater". Its homes come from one saved search (`60-buildout-strategy.md`); "hand-picked" means the niche is chosen, not each home. Not the same as a CRM Collection |
| **Located in** | A community page's parent place; builds the breadcrumb (Home › Communities › City › Neighborhood) |
| **Place** | A landmark people move near (hospital, beach, employer, university, park) with a "homes near" page at `/homes-near/<name>/`, listing communities by distance. Each has a **kind** |
| **Feature** | A community feature hub, such as Waterfront, Golf or No HOA: `/community-features/<name>/` |
| **School district** | A district hub with official links only, no ratings: `/school-districts/<name>/` |
| **Builder** | A home builder hub for new construction: `/builders/<name>/` |
| **Region, List, Area (City)** | Community groupings used for browsing and breadcrumbs |
| **Listings check** | Fields on community and district pages (Not checked, Checked, Needs review, Needs setup) recording whether the page's listings were checked |
| **Service** | A service page at `/services/<name>/` (Buying, Selling, Home valuation, Relocation…) |
| **Team member** | An agent or staff profile at `/team/<name>/` |
| **Testimonial** | A real client review, word for word, with permission; shown on Home, services and `/reviews/`. "Testimonials" is the post type in WordPress admin; the site and Checklist call them "Reviews": the same thing |
| **Vendor** | A preferred vendor (lender, title, inspector…) at `/vendors/<name>/`, with the broker's wording for any business relationship (never a referral fee) |
| **Guide** | A downloadable PDF guide with its own page at `/guides/<name>/`, requested through the Guide Download form |
| **Market report** | A dated market update at `/market-reports/<name>/`, linked with its communities |
| **Open position** | A job opening at `/careers/<name>/`, shown on Join our team |
| **Office** | An office page (Multi-office brokerages) at `/offices/<name>/` |

## Listings (GGMS IDX)
| Term | Meaning |
|---|---|
| **IDX** | The MLS data feed and rules that let the site show listings |
| **Search page** | GGMS's listing search at `/search/`; filters go in the address after `/filter/` |
| **Property page** | A listing's page at `/property/…`, owned by GGMS IDX |
| **Saved search (SS- ID)** | A listing search saved in the CRM (Listings → Saved Searches). Only saved searches have an **SS- ID** (like `SS-3C5CER`); pages show its listings when the ID is in their Saved search ID field |
| **Search filters** | A page field holding a website search address (`/search/…/filter/…`), the fallback when there's no saved search |
| **Listing alert** | Emails to a contact when new homes match a saved search (Listings → Listing Alerts) |
| **Registration pop-up** | GGMS IDX's sign-up and sign-in window; registrations become CRM contacts ("Website Registration") |
| **Featured listings** | The Home page's listings, from a saved search or search filters (Home page → Listings) |

## CRM
| Term | Meaning |
|---|---|
| **CRM address** | `<account>.crm.ggms.com` (`crm.ggms.com/login` leads there) |
| **Contacts** | People in the CRM, with Type, Subtype, Status, Tags, Owner and a timeline of activity (form submissions, workflows, website visits) |
| **Segments** | Saved contact filters (Contacts → Manage segments) |
| **Inbox** | All conversations (email, text, calls) in one place |
| **Tasks** | To-dos for agents, often created by workflows or routing |
| **Dialer** | Calling from the CRM; uses dialer credits |
| **AVA** | GGMS's assistant in the CRM |
| **Listings** | The CRM's MLS search, with tabs **Search**, **Saved Searches**, **Listing Alerts** and **Collections** |
| **Collection (CRM)** | A hand-picked set of homes grouped in the CRM (Listings → Collections). Settings → Collections is a different screen that lists many items of type Listing named like saved searches (46 on the test account, 2026-12-02; what it's for is `Pending verification`): don't treat those as hand-picked collections. It has no SS- ID and can't be used in a page's Saved search ID field (whether a GGMS IDX widget can show it is `Pending verification`). Not the same as a community Collection page |
| **Area Groups** | Location groups (cities, neighborhoods) used in CRM searches and filters |
| **Areas (CRM)** | CRM Settings → Marketing → Areas (Featured Areas, Areas Page, Purchase New Area): **legacy functionality that is going away**. Don't recommend, set up or buy Areas. On template sites, area pages are the template's community pages |
| **Forms** | CRM forms placed on the site with the GGMS CRM Form widget. **Store response** maps each answer onto the contact |
| **Automation, workflow** | Automated follow-up: a **trigger** (for example **Form Submitted**), **steps** (Create task, Send email, Send text…) timed by day, **enrollments** and **Run History** (completed, failed). Settings include **When it ends** (they reply on any channel) and **Duplicate** |
| **Behavioral workflow** | A workflow triggered by what a contact does on the website: showing requested, inquiry received, property saved, property viewed several times, page visited, returned to site |
| **Lead routing** | Rules that decide which agent gets a new lead (`22-crm-lead-routing.md`) |
| **Distribution group** | A set of agents and how leads are shared: Round-robin, Top-down priority, Load-balanced, First to claim, Random |
| **Accept within** | How long an agent has to accept a lead before it moves on |
| **Fallback** | Who gets a lead when no rule matches or nobody accepts. Set it to a named agent: "Contact owner" (the test account's setting) leaves new website leads unassigned, because a new form contact has no owner (`22-crm-lead-routing.md`) |
| **Speed to lead** | How fast a new lead gets a first reply |
| **Sources** | Where leads come from (Website Registration, Zillow, Realtor.com, Facebook…) |
| **Tracking (Marketing campaigns)** | CRM Settings → Marketing → Tracking: campaigns and marketing email credits |
| **Websites** | CRM Settings → Marketing → Websites: the client's website record, **agent sub-domains** (+ Create Subdomain, as GGMS help describes it; `Pending verification`: not on the screen on 2026-12-01, `22-crm-lead-routing.md`), and the **pencil** button ("Edit <site> in WordPress", formerly an Admin icon) that opens WordPress admin signed in, in a pop-up |
| **Agent subdomain** | An agent's address on the site (`jane.example.com`); its leads go to that agent |
| **Phone Numbers** | Business numbers for calls and texts (Settings → Communication) |
| **Sender Identities** | Verified email senders (through SendGrid) the CRM sends from |
| **Templates (CRM)** | Saved email and text messages for workflows and one-off sends |
| **Beacon** | GGMS's tracking script and events that connect website activity to contacts (Settings → Developers) |
| **Integrations** | Connections such as Google sign-in for websites, Follow Up Boss and Sure Send sync, and lead sources |
| **Agency, Owner** | The client's CRM account and its owner role (the only role that sees Lead Routing) |

## Tracking, consent and search
| Term | Meaning |
|---|---|
| **Cookie consent** | Compliance → Legal and privacy: Notice with opt-out (US) (default), Ask first, or No banner. Decides when tracking cookies are set |
| **Consent Mode** | Google's way of measuring with or without cookies; numbers can be modelled when visitors decline |
| **dataLayer events** | The site's tracking events, such as `generate_lead`, `request_showing`, `click_to_call` (`70-performance.md`) |
| **UTM tags** | Campaign tags in a link (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`) |
| **Search Console, Bing Webmaster Tools, GA4, GTM** | Google's and Microsoft's search reports, Google Analytics 4, and Google Tag Manager |
| **AEO, GEO** | Writing so answer boxes (AEO) and AI assistants (GEO) quote the site |
| **Schema** | Structured data that tells search engines what a page is (FAQPage, Place, Person…) |
| **llms.txt** | A plain-text list of the site's key pages for AI tools |

## Compliance and real estate
| Term | Meaning |
|---|---|
| **Fair Housing** | US law against housing discrimination: describe places and homes, never who an area suits |
| **RESPA** | US law on settlement services. Section 8 generally prohibits referral fees and kickbacks between settlement-service providers; a disclosure doesn't make one legal. Some relationships (such as an affiliated business arrangement) need the broker's written disclosure (`01-rules.md`) |
| **MLS disclaimer, broker of record** | MLS-required wording and the licensed broker responsible for the brokerage; facts only from the client or broker |
| **TCPA, A2P 10DLC** | Rules for business calls and texts, and the carrier registration needed before texting |
| **CAN-SPAM** | US marketing email rules (unsubscribe, honoured opt-outs) |
| **Quiet hours** | The window outside which workflow texts and emails wait (CRM Company → Regional & quiet hours; the client sets the hours; test account 9 am–6 pm Eastern, 2026-12-01) |
| **Housing ad rules** | Ad platforms limit targeting for housing ads (no age, gender or ZIP targeting; Meta's special ad category) |
