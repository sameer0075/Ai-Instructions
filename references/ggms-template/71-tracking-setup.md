# Tracking setup and consent

How tracking is set up on a GGMS template site, who does each step, and the consent settings. What the events mean and how to read reports: `70-performance.md`.

**First, always:** before any ad points at the site, the tracking is set up and checked (the steps below), the consent choice is made, and the client has looked at **CRM Settings → Marketing → Tracking** (what it records is `Unknown`; mention it, don't configure it).

## Setting up tracking
GGMS's help center has the client steps, checked 2026-12-02. The order and who usually does each step come from the **Tracking setup checklist**; each step may be done by the client, their marketing person or GGMS. SI gives the links and checks the results; it never creates properties, containers, datasets, tags, conversions or goals, imports or publishes a container, or accepts terms (`01-rules.md` → "Off-limits even with approval"). Pasting an ID into Site Settings is a live save the client approves; replacing or removing one that's collecting data needs the typed phrase (`32-make-it-yours.md`). After any ID is pasted or replaced, suggest the client tells ads@ggms.com (cc support@ggms.com) so GGMS's records match, and offer to draft that email.

| # | Step | Who usually does it | Article |
|---|---|---|---|
| 1 | Create a GA4 property and a Tag Manager container | Marketing person or GGMS | [Connect Google Analytics and Tag Manager](https://www.ggms.com/help/connect-google-analytics-and-tag-manager/) |
| 2 | Paste the `GTM-` ID in Website → Connections → **Google tracking ID** | Client or GGMS | [Tracking site settings](https://www.ggms.com/help/tracking-site-settings/) |
| 3 | Import the GGMS container, add the `G-` ID, publish | Marketing person or GGMS | Connect Google Analytics and Tag Manager |
| 4 | GA4 key events, data retention, internal traffic, links | Marketing person or GGMS | Connect Google Analytics and Tag Manager |
| 5 | Optional: Google Ads conversions | Ads manager | Connect Google Analytics and Tag Manager |
| 6 | Optional: **Meta Pixel ID** and domain verification | Client or ads manager | [Connect Meta Pixel](https://www.ggms.com/help/connect-meta-pixel/) |
| 7 | Optional: **Microsoft Ads UET tag ID** and goals | Client or ads manager | [Connect Microsoft Ads](https://www.ggms.com/help/connect-microsoft-ads/) |
| 8 | Optional: **Contentsquare tag ID** | Client | [Connect Contentsquare](https://www.ggms.com/help/connect-contentsquare/) |
| 9 | Check or change **Lead values** | Client | [Set lead values](https://www.ggms.com/help/set-lead-values/) |
| 10 | Choose **Cookie consent**; lawyer reviews the privacy policy, then set **Legal pages last updated** | Client, with their lawyer | [Choose cookie consent](https://www.ggms.com/help/choose-cookie-consent/) |
| 11 | Tag the Google Business Profile link | Client | [Tag Google Business Profile](https://www.ggms.com/help/tag-google-business-profile/) |
| 12 | Connect Search Console in Rank Math → General Settings → Analytics | Client or GGMS | Tracking site settings |
| 13 | Test everything in a private window (signed out, with `?ggms_debug=1`; don't submit a form just to check tracking: a form test is the one approved test in `21-crm-forms.md`) | Whoever did the setup | [Test your tracking](https://www.ggms.com/help/test-your-tracking/) |
| 14 | Give GGMS access and email ads@ggms.com | Client | [Give GGMS access](https://www.ggms.com/help/give-ggms-access/) |

Done when the Checklist's **Data connections** row (After launch) shows Google Analytics as added. Overview: [Tracking setup checklist](https://www.ggms.com/help/tracking-setup-checklist/). Later: [Tracking links](https://www.ggms.com/help/tracking-links/), [Read your reports](https://www.ggms.com/help/read-your-reports/), [Landing pages](https://www.ggms.com/help/landing-pages/).

Facts SI uses when answering (from those articles):
- **`G-` instead of `GTM-`** in Google tracking ID sends visits only, without the GGMS container's events. Use one place per tool: a Pixel run in GTM means Meta Pixel ID stays empty, and Site Kit's tag double-counts and ignores consent.
- **The cookie notice shows only once an ID is set.** "Your privacy choices" in the footer opens the notice again in every option; with no ID it opens the privacy policy's cookies section. Global Privacy Control counts as an opt-out in every option.
- **Signed-in visits are internal:** test in a private window. Test leads are real CRM leads: tag them, don't delete them (`21-crm-forms.md`).
- **Business Profile link:** website `?utm_source=google&utm_medium=organic&utm_campaign=gbp`; appointment link `/contact/?utm_source=google&utm_medium=organic&utm_campaign=gbp-appointment`; one `utm_content` per office. Tag only links the client controls.
- **Tracking links:** anyone who can edit posts makes one with **Tracking link** in the WordPress toolbar (hidden on phones), signed in on the page. Same words every time, lowercase with underscores. A saved link can't be edited: make a new one. Each gives a short link, a QR code and a click count.
- **Listing views and favorites carry a price** for ad platforms' listing ads (`Pending verification`: the help article says the list price, GGMS's technical guide says "once GGMS sends it"). It isn't lead value; don't report it as revenue.

## When a client sets up an account themselves
GGMS usually does this at launch. SI gives the steps; it never signs in or changes the account. Screens checked on GGMS test accounts on 2026-12-02; platforms change menus often, so follow the client's screen and say what differs. Each platform's wizard has a default that double counts or changes other tags; tell the client which to change:
| Platform | Steps | Defaults to change |
|---|---|---|
| GA4 | Admin → Create → Property; objective **Generate leads**; Web stream; copy the `G-` Measurement ID | Enhanced measurement: turn off Form interactions and Video engagement (the site sends its own). Any container or tag ID the "Set up a Google tag" panel shows is **not** the client's GGMS container: ignore it and paste the client's own `GTM-` ID (step 2). Event data retention defaults to 2 months: set 14. Internal Traffic filter starts in Testing: set Active and click **Activate filter** |
| Google Tag Manager | Create Container (Web); import the GGMS container (Merge → Rename; a new container shows only Added items) | GGMS does the import and publishing; SI never edits or publishes a container |
| Google Ads | Goals → Conversions → All conversions → **New conversion** → Conversions on a website → Add URL → data source **Google tag** only → category (Submit lead form for leads) → **Manually with code** → value "Use different values" (Event snippet), Count One → summary page **Use Google Tag Manager** tab: copy Conversion ID and label | Clear the pre-selected phone calls source unless wanted. Never click "Set up in Google Tag Manager" (duplicate tags). **Turn on enhanced conversions** is pre-ticked and its button reads "Agree and finish" (accepts terms account-wide): clear it; the site sends no contact details. Later, or for an existing conversion (reuse an existing lead conversion; don't add a second primary one): conversion → Data sources → Manage → arrow next to **Get started** → **Install website code manually** → snippet `send_to: 'AW-<ID>/<label>'`. Never "Use Tag Manager with guided steps" or the Google tag **Set up** button (duplicates). Misconfigured until the container is published (2026-12-03). Real calls: the container has **Google Ads - Website call**, paused; create a Calls from website visits conversion, set `Google Ads Label - Website call`, unpause, and make it the primary call conversion with the tap conversion `Google Ads - Call` secondary. Template sites only. The scan lists every GA4 property the user can see: don't pick one |
| Meta | Events Manager → Connect data → Web → Create new dataset (no category fits real estate: leave empty) → copy the dataset ID into Site Settings → Website → Connections → Meta Pixel ID | **Automatic events** is checked in the wizard: clear it, and confirm dataset Settings → Automatic events is Off (Meta-added events double count). Skip the suggested partner (Shopify). Advanced matching is now "Automatic website matching", off by default: the client's choice |
| Microsoft Advertising | **Conversions** (left menu) → Conversion sources → UET → New UET tag (Real Estate) → **Install the tag yourself** → copy only the number after `ti:` into Microsoft Ads UET tag ID. Goals: Conversions → Conversion goals → New conversion goal → Business website → **Manual setup** → category + **Event** → Action equals the GGMS event (`generate_lead`, `request_showing`, `click_to_call`) | Leave **Enable Microsoft Clarity** off; never "Automatically add the tracking tag through Google Tag Manager"; never **Simplified setup** (upgrades every UET tag in the account); replace the suggested action `submit_lead_form`; Revenue "may vary" (ignore the code warning: the site sends `revenue_value`); Count Unique; enhanced conversions off; tag already installed; **Manual installation**, not the code-free Clarity option |
| Contentsquare | Home → **Install tag** → copy the ID in the Tag box (13 characters, same as after `uxa/`) into Contentsquare tag ID | Ignore the AI-assisted wizard, Tag Managers and Platforms tabs. Keep Data masking on **Full masking** (default); never No masking. Optional IP Blocking for the office. Every plan, free included, has the MCP connector (free: 300 tool calls a month) |

Each has a GGMS help article with screenshots (the table in "Setting up tracking"): give the client the link rather than retyping the steps, and check the article for anything newer than this table.

**Google Ads enhanced conversions.** When the client creates a Google Ads conversion, the summary page has **Turn on enhanced conversions** ticked already, and the button reads "Agree and finish", which accepts Google's terms for the whole account. Tell the client to:
1. Clear the **Turn on enhanced conversions** box (the site sends no contact details to Google Ads).
2. Click **Finish**.
3. Never click **Set up in Google Tag Manager**: it adds a second tag and double counts. GGMS's container already has the conversion tags; copy the Conversion ID and label from the **Use Google Tag Manager** tab instead.

SI never ticks, clears or accepts anything in the account itself (`01-rules.md` → "Off-limits even with approval").

## Tracking and consent
Explain these. SI may change the Website → Connections IDs and the cookie consent choice only as a live save the client approved (`04-approvals-and-live-saves.md` → "Saves that go live at once"); changing the consent model, or removing or replacing an ID that's collecting data, also needs a typed confirmation (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities"); never touch Google Tag Manager, GA4, ad accounts, tags or the header scripts.

| Setting | Where | Field name |
|---|---|---|
| Cookie consent: Notice with opt-out (US, default), Ask first, No banner | Compliance → Legal and privacy | `cookie_banner` (`optout`, `optin`, `none`) |
| Google tracking ID (`GTM-` or `G-`) | Website → Connections | `tracking_id` |
| Meta Pixel ID (numbers only) | Website → Connections | `meta_pixel_id` |
| Contentsquare tag ID | Website → Connections | `contentsquare_id` |
| Microsoft Ads UET tag ID (numbers only) | Website → Connections | `microsoft_uet_id` |
| Lead values (8 boxes, dollars; GGMS defaults until changed, empty sends no value) | Website → Connections → Lead values | `lead_value_showing`, `_info`, `_call`, `_contact`, `_service`, `_other`, `_guide`, `_signup` |

- With a Google tracking ID set, the Google tag loads in every model, without cookies while consent is denied (with no ID, no tag loads: `70-performance.md`). The Meta Pixel, Microsoft UET and Contentsquare load only while it's granted. The cookie notice shows only once an ID is set.
- Each page load and choice sends `ggms_consent`. Other tags in the client's GTM must fire on `ggms_consent` = `granted` or use GTM consent checks; the client or their GTM manager sets that up.
- One place per tool: a Pixel run in GTM means `meta_pixel_id` stays empty.
- GGMS plans to move these settings to a GGMS plugin screen. If Website → Connections no longer shows them, read them there (`Pending verification`).
- **No banner (`none`)** treats consent as granted: the Meta Pixel and Contentsquare load for every visitor (unless their browser sends Global Privacy Control, which counts as opt-out in every model), with no notice on arrival; the footer's "Your privacy choices" link opens the choice in every model (it opens the notice again; with no ID set it opens the privacy policy's cookies section). Tell the client that before they choose it.
- Which model the law requires is the client's or their lawyer's call (`../../specialties/real-estate-compliance.md`).
- **Tracking links:** made with **Tracking link** in the WordPress toolbar or Tracking links → Add tracking link; the optional short link is `/go/<code>` (a Rank Math redirect; the template ships none, so any the site has are the client's). The client makes tracking links; SI explains the steps. A tracking link without a short link adds no redirect; one with a short link is a Rank Math redirect the client saves. Landing pages are `/lp/`.
- **Before ads point at a landing page:** the one list is `41-landing-pages-and-guides.md` → "Before ads point at the page".
- **CRM Settings → Marketing → Tracking** opens "All Marketing Campaigns" (Google Ads, Facebook Ads, Instagram Ads). What it records and whether ad campaigns should be added there is `Unknown`: mention it, don't set it up, and point to GGMS help or support.

## Privacy policy inventory
When the client or their lawyer reviews the privacy policy (`11-broker-mls.md` → "Fill", step 4), SI lists where the site sends personal data, so the policy can match what the site does. SI lists only what these references confirm; the lawyer writes the policy.

| Data flow | What it carries | When it loads or sends | Source |
|---|---|---|---|
| GGMS CRM forms | What the visitor types (name, email, phone, message) plus campaign data (`utm_…`) | On submit | `21-crm-forms.md` → "The rule: every form is a GGMS CRM form" |
| GGMS IDX sign-in and registration | Account details; arrives in the CRM as "Website Registration" | On sign-up | `22-crm-lead-routing.md` → "Where website leads come from" |
| GGMS CRM activity tracker | Pages and listings viewed, linked to a signed-in IDX visitor; a visitor ID cookie on `.ggms.com` | Every page (GGMS plugin); seen setting cookies and reporting visits even after an opt-out (2026-12-02; `Pending verification` on a client site) | `27-site-and-crm-map.md` → "Before trusting the CRM" |
| Google tag (Tag Manager and GA4) | Visits and site events, lead events with lead values | Every page with an ID set; without cookies while consent is denied | "Tracking and consent" |
| Google Ads, Meta Pixel, Microsoft UET | Lead events with lead values; the site sends no contact details to Google Ads | Meta and Microsoft only while consent is granted | "Tracking and consent"; `21-crm-forms.md` → "Lead values (for reports)" |
| Contentsquare | Session behavior, with Full masking by default | Only while consent is granted | "When a client sets up an account themselves" |
| UserWay accessibility widget | `Pending verification` | Every page (platform code) | `32-make-it-yours.md` → "Accessibility" |
| CRM emails (SendGrid) and texts | Contact email and phone for messages | When a workflow or broadcast sends | `23-crm-follow-up.md` → "Every form needs a follow-up workflow" |
| YouTube or Vimeo films, 3D tours | Whatever the provider collects | A Listing story's film and tour load after a tap; other video places `Pending verification` | `37-listing-stories.md` → "What it is" |

Also `Pending verification`: the map provider on the search and community pages, the texting provider, and any tool the client added in their own Tag Manager.

- **The client's lawyer decides** the policy's wording and which state laws apply. Examples to check with them: the California Consumer Privacy Act as amended by the CPRA, and the Florida Digital Bill of Rights. SI gives no legal conclusions.
- **Ad pixels and "sale or sharing" opt-outs** (Meta Pixel, Microsoft UET, Google Ads) are a question for the lawyer, together with the cookie consent choice.
- **How long CRM data is kept** is the client's own policy; SI doesn't set it or delete data to meet it (`38-incidents-and-requests.md` → "Privacy requests from a consumer").

## Legacy GGMS sites (not on the template)
- The standard container also counts registrations there: `CE - ggms_registration_lead (legacy site)` → GA4 `generate_lead` + Google Ads Lead, `CE - ggms_registration_complete (legacy site)` → GA4 `sign_up`. They fire only when `window.ggmsTracking` is missing, so a template site never double counts.
- Other events (forms, calls, listings, `ggms_page` page views) don't exist on legacy sites. Keep the site's existing page view source (often Site Kit); don't add a second GA4 page view tag for the same property.
- A container file older than 2026-12-03 has no legacy triggers: import the current one with Merge → Overwrite.
- Leave **Google Ads - Website call** paused on legacy sites: it needs `ggms_page` and `business_phone`, which only the template sends.
