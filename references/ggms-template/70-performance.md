# Performance: what's working, what isn't, and what to do next

This file adds the template's specifics. For how to connect and query data, and each source's caveats (data delays, sampling, read-only access), follow SI's own guides: `../../shared/google-analytics-intelligence.md` (GA4, report template `../../templates/ga4-insight-report.md`), `../../shared/google-tag-manager-intelligence.md` (GTM, read-only, `../../templates/gtm-tracking-audit.md`) and `../../shared/realtor-research-intelligence.md` (aggregate market data). Where they differ from this file, theirs wins on method and this file on what the template's pages and events mean.

Read-only analysis of the client's data, turned into a short action plan. SI never changes ad budgets, bids, GTM, GA4 or ad-account settings or tags itself; it proposes, and the client (or GGMS) approves and acts. The site's own Website → Connections IDs are a Site Settings live save (`32-make-it-yours.md`).

**Also:** setting up tracking and consent: `71-tracking-setup.md`. Giving GGMS access to marketing accounts: `72-give-ggms-access.md`. The monthly review: `73-monthly-review.md`.

## Data sources and access
GGMS's Site Intelligence onboarding asks the client for access to **Google Search Console**, **Google Analytics 4** and **Bing Webmaster Tools**, or for someone who can export their reports. Tracking itself (GA4, Tag Manager, ad platforms) is set up by the client, their marketing person or GGMS, following GGMS's tracking setup checklist (`71-tracking-setup.md`). Use the client's own connections or exports; never ask for passwords.
| Source | What it answers | Notes |
|---|---|---|
| **Search Console** | Which searches show the site, clicks, CTR, position, by page and query; indexing problems; Google's AI feature performance reports | Compare like periods (28 days vs previous 28, or year over year) |
| **Bing Webmaster Tools** | Bing searches and pages; AI citations | Bing also feeds some AI assistants |
| **GA4** | Visits, engagement and leads by page type and source; lead value | Under Consent Mode (Compliance → Legal and privacy → Cookie consent: Notice with opt-out (US) by default, or Ask first where the client set it) some visits are modelled or missing: compare trends, not exact counts |
| **Google Tag Manager** | Which tags fire on which events | Read only. The site's tracking comes with it; tags are set up by the client's marketing person or GGMS (`71-tracking-setup.md`), never by SI |
| **Google Ads** | Spend, clicks, conversions, cost per lead, by campaign and landing page | Housing ads have targeting limits (no age, gender or ZIP targeting) |
| **Meta (Business portfolio, Ads Manager, Pixel)** | Spend and leads from Facebook and Instagram; Pixel events | Housing is a special ad category; lookalike audiences aren't allowed (targeting limits for Meta, Google and Microsoft: `39-off-site-marketing.md`) |
| **GGMS CRM** | Leads by source, routing performance (speed-to-lead, acceptance), workflow performance, contacts' website activity | Use counts and rates only; never copy contact details into reports. There's no Reports screen (left bar, 2026-12-01). Lead Routing's 30-day panel counts routed leads only. For leads by source in a period, use Contacts filtered by created date and source (`Pending verification`: the filter names), or ask GGMS |

## The site's events (GA4 and the dataLayer)
Every page sends `ggms_page` with `page_type` (community, service, listing, guide, landing page…), `content_group` and `business_type`. Lead events carry `lead_value` from Website → Connections → Lead values:
- `generate_lead` with `lead_source`: `contact_form`, `service_form`, `guide`, `landing_page`, `listing_message`, `agent_form`, `office_form`, `crm_form`, `registration_popup`; plus `form_name`, `form_id`.
- `request_showing`, `request_info` (listing pages), `click_to_call`, `click_to_text`, `email_click`, `sign_up`, `login`.
- Engagement: `search`, `view_item`, `select_item`, `add_to_wishlist`, `save_search`, `share`, `view_photos`, `virtual_tour`, `form_start`, `home_value_start`, `guide_download`, `cta_click`, `faq_open`, `video_start`, `video_progress`, `video_complete`.
- Ad clicks are kept as `ad_platform` (`google`, `meta`, `microsoft`, `none`); the dataLayer never holds names, emails, phones or form answers.
- Meta Pixel receives PageView, ViewContent, Search, Schedule, Contact, Lead, CompleteRegistration, SaveSearch and AddToWishlist when a Pixel ID is set, with event IDs for de-duplication with the CRM's server-side events.
Event names come from the template's tracking; check them in GA4 (Realtime or DebugView) before building reports on them.

**Set up with the GGMS standard GTM container** (imported by the client's marketing person or GGMS, `71-tracking-setup.md`; GGMS's technical GA4 and GTM guide isn't part of this Skill): Site Settings → Website → Connections → Google tracking ID holds the client's **GTM container ID** (`GTM-…`); the container sends GA4 with the page type. Key events: `generate_lead`, `request_showing`, `click_to_call` (optional `request_info`, `sign_up`, `click_to_text`, `guide_download`). Not leads: `job_application` (Careers forms, a hiring signal); don't count `generate_lead` and `guide_download`, or `request_info` and `generate_lead` for the same listing message, twice. Event-scoped dimensions include `page_type`, `page_subject`, `login_state`, `business_type`, `lead_source`, `form_name`. SI reads these; it doesn't change the container or GA4.

**Check tracking without any connector (read only):** open a page with `?ggms_debug=1` added to its address: each event prints in the browser console as `[ggms] …` for the rest of the visit (`?ggms_debug=0` turns it off), and `ggms_page` shows `tracking_version`. Click the phone number to see `click_to_call`; to check ad attribution, open the page with `?gclid=test123` first (`ad_platform: google`). Don't submit a form or registration just to check tracking: it creates a real CRM contact. When a form test is needed, it's the one approved test in `21-crm-forms.md` → "Test a form (once per form, with the client's OK)" (the client's own details, tagged); read its events with `?ggms_debug=1` during that test.
- **Check signed out.** In a live test (2026-12-01) the debug lines didn't appear in the client's signed-in admin tab: while signed in to WordPress the site marks visits as internal and doesn't load Meta, Microsoft or Contentsquare (GGMS's Tracking site settings article), so always test signed out. If you see no `[ggms]` lines, ask the client to open the page in a private window with `?ggms_debug=1` and read you the console, or fetch the page signed out (`credentials: 'omit'`) and look for their tracking ID in the HTML. Never sign the client out to test.
- **No tracking IDs set** (Google tracking ID, Meta Pixel ID, Microsoft Ads UET tag ID and Contentsquare tag ID all empty): no Google, Meta, Microsoft or Contentsquare tag loads and the cookie notice doesn't show, so nothing reaches GA4 or Meta. The cookie choice (`window.ggmsConsent`) and GGMS's own lead tracker still run. Say plainly: "Tracking isn't set up yet", not "working". Point the client to the tracking setup checklist (`71-tracking-setup.md`); until an ID is set, an empty dataLayer is expected.
- **The client wants to enter their own ID** (`GTM-`, Meta Pixel, Microsoft UET or Contentsquare): the client, their marketing person or GGMS may enter it . It's a live save the client approves (`04-approvals-and-live-saves.md`); replacing or removing an ID that's collecting data needs a typed phrase built the same way (`REPLACE GOOGLE TRACKING ID`, `REPLACE META PIXEL ID` and so on; `07-typed-confirmation.md` → "Typed confirmation for sensitive activities"). Prefer the `GTM-` container ID over a `G-` ID (why: `71-tracking-setup.md` → "Setting up tracking"). Afterwards, suggest the client tells ads@ggms.com (cc support@ggms.com) so GGMS's records match; SI drafts that email.
- `tracking_version` comes from the tracking script itself (a value such as `2026.12.01`); the word `VERSION` in the page source is the script's variable name, not a missing value.

## Report paths (checked 2026-12-02)
Screens checked on GGMS test accounts on 2026-12-02. Platforms change menus often: follow the client's screen and say what differs.

**GA4 report paths.** A property created with the **Generate leads** objective (GGMS's setup chooses it) groups Reports by objective, with no Acquisition or Engagement menu:
- Reports → Business objectives → **Generate leads** → Traffic acquisition, Landing page (also Lead acquisition, User acquisition).
- Reports → Business objectives → **View user engagement & retention** → Events, Pages and screens (first column can be **Content group**).
- Realtime is **Realtime overview** (and Realtime pages). In a table, the Key events column's **All events** menu picks one event (`generate_lead`). The date picker's **Compare** shows the previous period.
- An older property may still show Acquisition and Engagement: same report names there, or the search bar.
- Rank Math SEO → **Analytics** shows a **Connect Google Services** button until Search Console is connected.

**When a client sets up an ad or analytics account themselves:** the steps and the wizard defaults to change are in `71-tracking-setup.md` → "When a client sets up an account themselves".

## What to look for
| Finding | Likely cause | Action to propose |
|---|---|---|
| Page with many impressions, low CTR | Title or description doesn't match the search | Rewrite the title and description in Rank Math (page's SEO fields) to answer the search |
| Search with impressions and no matching page | Content gap | A new page at the right level (`60-buildout-strategy.md`), or a section and FAQ on an existing page |
| Community or service page with traffic but no leads | Weak call to action, missing or broken form, listings not matching the page | Check the form and saved search; add an "Ask about <place>" link; improve the summary and FAQ |
| Leads in GA4 but not in the CRM (or the reverse) | Form mapping, consent or tracking issue | Test one form with the client's OK (`21-crm-forms.md`); report to GGMS if tracking |
| Leads arrive but no follow-up, or slow speed-to-lead | No workflow, no routing rule, sending not set up | `23-crm-follow-up.md`; `22-crm-lead-routing.md` |
| Ad campaign with high cost per lead | Landing page mismatch, broad targeting, weak offer | A matching `/lp/` landing page per campaign with the right form and lead value; review search terms |
| Pages that dropped in position | Competition, content age, technical issue | Refresh facts and dates, internal links from related pages, check indexing in Search Console |
| AI assistants citing competitors, not the client | Thin answers | Answer-first summaries and FAQs on the pages that should be cited (AEO, GEO) |

## Before launch, or with no data yet
A "what's working?" request before launch, or with no tracking IDs and Search Console not connected, gets no numbers, and always warns the client not to run Site Kit's setup (table below). Say why in one line per source (no tracking ID set, so nothing reaches GA4; Search Console not connected; the CRM's leads so far are tests), then what would make data flow (the tracking setup checklist, https://www.ggms.com/help/tracking-setup-checklist/; connect Search Console in Rank Math) and when the first review makes sense (2–3 weeks of Search Console data, 30 days after launch). Then offer the build's next Checklist step as "what to do now". Never fill the gap with estimates or benchmarks presented as the client's results.

## Numbers the client pastes in
Before using a number from a pasted table, CSV or screenshot, check its source and period are stated, totals add up, and nothing is implausible (a page with more visits than the whole site, a jump of 10 times). Ask about anything odd before using it, label it "from your export", and never present it as SI's own measurement.

## A sudden drop in traffic
Check in this order before changing anything: 1) indexing and `robots.txt` (Settings → Reading, Rank Math); 2) recent changes: the session reports and undo log, a domain switch, redirects, cookie consent or a tracking ID change (a tracking change can look like a traffic drop); 3) which source dropped (Search Console clicks versus GA4 sessions; organic versus all); 4) which pages; 5) season and the same period last year; 6) Search Console's indexing and manual action reports. Report what you found with evidence, then propose fixes; never "fix it now" by changing settings on a guess.

## Site speed
This file covers what's working in marketing (search, analytics, ads, leads); page speed and Core Web Vitals method is in `../../specialties/website-performance.md`, with the template limits below.
- **Measure first:** PageSpeed Insights for a page type (home, a community page, `/search/`), and Search Console → Core Web Vitals for real visitors. Report by page type.
- **What SI can change:** the size of images it uploads (about 2000 px, JPG or WebP), how many sections a page shows (settings), videos embedded on a page, and Additional CSS only for an acknowledged fork (`01-rules.md`, `40-extending.md`). Imagify: one image at a time (`imagify/optimize-media`); its status ability may return "Permission denied" for some users, so check the image in Media instead.
- **What belongs to GGMS:** the GGMS IDX search and property pages (on the template the search page was about 3.3 MB of HTML, most of it listing data; a cached load took about 0.3 s and a cold one about 4 s; measured 2026-12-01), caching and the CDN, plugins, the template's original header and footer (a client's `Client – Header` or `Client – Footer` copy is theirs, `40-extending.md`), and the platform's scripts. Report those with measurements; don't try to fix them.

## The action plan you give the client
1. **What's working** (3 to 5 points, with numbers and the period).
2. **What isn't** (3 to 5 points, with the evidence).
3. **Plan:** the top 5 actions in order of expected impact and effort, each with who does it (SI, client, GGMS), when, and how you'll measure it next time.
4. **Next review date** (monthly is enough for most sites).
Keep claims to what the data shows. Say when numbers are small, modelled (consent) or seasonal, and don't promise rankings or lead counts.

## The data loop
SI can't start a session itself, so it keeps the data coming by asking at the right moment and making it easy.

**Data check at every session start** (one line, beside the Checklist status): each source, connected or not, and when it was last read; then the single most useful missing source and what it would show. Keep the status and the "last read" date in the profile's `buildout.connections`, and the headline numbers of each review in `buildout.baselines` (date, period, source, numbers), so the next review compares with the last one.

**Easiest route per source:**
| Source | Easiest route | Fallback |
|---|---|---|
| Search Console | Connect it in Rank Math → General Settings → Analytics; SI then reads keywords with `rank-math/get-top-keywords` over the WordPress MCP. Use this first; a Search Console connector is the fallback. If Rank Math shows it connected but the ability returns nothing, say so and use the export | Performance report → Export, last 28 days |
| Bing Webmaster Tools | Import the site from Search Console | Export |
| GA4 | The optional read-only GA4 connector (`../../setup/GOOGLE-ANALYTICS-MCP.md`) | Traffic acquisition and Landing page reports, exported (paths in "Report paths" below) |
| GTM | The optional read-only GTM connector, only to check tags | Usually not needed |
| Meta, Google Ads | No connector | Campaign table exported (CSV) or a screenshot |
| GGMS CRM | Browser, or the CRM MCP once connected | — |
| Site Kit by Google (if installed) | Its WordPress dashboard shows Search Console and Analytics summaries when the client connected it; read only, never change its settings or let it add a second Google tag (the template's tracking already sends GA4). **The template ships it installed but not set up** (2026-12-01). Its setup says it will update the Analytics account (for example enhanced measurement). Never run its setup, and tell the client not to without GGMS | — |
Give click-by-click export steps when there's no connector, and accept the file in chat.

## Done when
- The client has the plan: what's working, what isn't, the top actions with an owner (SI, client or GGMS) and a date each, and the next review date.
- Every number in it names its source and period.

## Don't
- Don't change Google Ads, Meta, GTM or GA4 settings, budgets or audiences. Propose; the client or GGMS acts.
- Don't target or exclude audiences by protected characteristics in any ad plan.
- Don't put contact details, form answers or click IDs in reports or notes.
- Don't pull huge date ranges or every report at once (`50-server-load.md`); start with the last 28 days and the pages that matter.
