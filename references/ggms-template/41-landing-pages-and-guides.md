# Landing pages and guides

How to build an ad landing page end to end on the Landing pages post type (`/lp/`), and how to add a downloadable guide. This file puts the steps in order and points to the detail. Read the `acf/create-landing-page` and `acf/create-guide` abilities first: they're the field-level source of truth.

**First, always:** before any ad points at a landing page, the tracking gate in `71-tracking-setup.md` is done, including telling the client to look at **CRM Settings → Marketing → Tracking** (mention it; don't configure it). And the site's domain is connected first: whether ads work on the temporary `*.site.ggms.com` address is `Pending verification`.

## Which one to use
| The client wants | Use |
|---|---|
| A page for one ad, mailer, open house or campaign | A landing page, `/lp/<name>/`: no menu, not in search engines, one form |
| A downloadable guide or checklist | A guide, `/guides/<name>/`, requested through the Guide Download form |
| An open house at their own listing with a Listing story | The story's **Open houses** tab; a landing page only for its own ad page or sign-in form (`40-extending.md` → "1. First, check what already exists") |

## Build a landing page
Work through these steps in order:

1. **Start from what's there.** The template ships three published sample landing pages: `/lp/buyer-consultation/`, `/lp/moving-to-area/` and `/lp/free-home-value/`. They're samples until the client says they're theirs: ask before rewriting one, or copy one and change the words (`04-approvals-and-live-saves.md` → "Approval and drafts"; `30-replace-samples.md` → "Samples and lists of posts").
2. **Create it as a draft** with `acf/create-landing-page` (`32-make-it-yours.md` → "Fill", step 6). Write from the client's facts. Fair Housing applies to the ad and the page in full (`01-rules.md` → "Fair Housing and compliance"; `39-off-site-marketing.md` → "Housing ads (Meta, Google, Microsoft)"); see also `03-compliance.md` → "Team advertising" and "Listings not on the MLS".
3. **Pick the form** on the Form tab (below).
4. **Set the Agent** if one agent should get the leads (below).
5. **Check the lead value** for landing page leads (below).
6. **Publish with approval** (`04-approvals-and-live-saves.md` → "Publishing with approval"). `[Area]` on a landing page is a working token, not sample text, so it doesn't block publishing.
7. **Test the form once** with the client's OK and their own test details, then tag the test lead (`21-crm-forms.md` → "Test a form (once per form, with the client's OK)").
8. **Pass the before-ads gate** before any ad links to the page (below).

## The form
Every landing page form is a GGMS CRM form. The page carries all three form widgets and shows one, chosen on the Form tab (`21-crm-forms.md` → "Which form each page uses"):
- **Form** (`lp_form`) set to `site` uses the form from Site Settings, chosen by the **Offer**: a Home value offer shows the Home value form; other offers show the Contact page form.
- `custom` shows another CRM form by its **CRM form ID** (`lp_form_id`), for example an open house sign-in.

Reuse a CRM form first; a new one follows `21-crm-forms.md` → "When someone asks for a new form". The form must be **Followed up** before the page goes live (`23-crm-follow-up.md` → "Every form needs a follow-up workflow").

## Lead value
Landing page leads use the **service or landing page form** value in Website → Connections → **Lead values** (GGMS default 150), sent with lead events to the analytics and ad platforms. Set the client's own number, or empty the box to send no value; it's a live save (`21-crm-forms.md` → "Lead values (for reports)").

## Routing the leads
Each landing page form adds `utm_campaign=lp-<page name>`. A page with an **Agent** also adds `utm_content=agent-<team member page name>` (`21-crm-forms.md` → "What the site adds to each lead").
- **One agent per page:** in CRM **Settings → Leads & data → Lead Routing** (Owner only), add a rule on Marketing campaigns › **Content** includes `agent-<team member page name>` → that agent (`21-crm-forms.md` → "Send leads to the right agent (CRM lead routing)"). Whether the CRM stores the campaign value is `Pending verification` (none was stored in a GGMS test account, 2026-12-02): test once with an approved lead before relying on the rule (`27-site-and-crm-map.md` → "Before trusting the CRM").
- The agent must be a CRM user first; a website team member alone can't receive leads (`22-crm-lead-routing.md` → "Routing to a specific agent").
- **All landing-page leads to one group or agent:** whether a rule can match a whole campaign (for example every `utm_campaign` starting `lp-`) depends on the conditions the client's Lead Routing form offers (`Pending verification`). If it can't, route by the form instead (`22-crm-lead-routing.md` → "Where website leads come from").
- A tracking link's own `utm_content` replaces the agent value.
- Routing changes are live at once (`04-approvals-and-live-saves.md` → "CRM changes that go live at once").

## The `[Area]` token and `?area=`
On a landing page, `[Area]` fills from the ad's link, so one page serves every ad group or ad set (`32-make-it-yours.md` → "Fill", step 6):
- `?area=Dunedin` fills it, up to 40 characters. Use a hyphen, `+` or `%20` for spaces.
- With no `?area=`, it falls back to Business → Service area, then "your area".
- Google Ads sets it in **Final URL suffix**; Meta in **URL parameters**. The client or their ads manager sets it; SI never changes ads.
- Everywhere else on the site, `[Area]` is sample text to replace (`81-glossary.md`).

## Tracking and consent
Landing pages send `ggms_page` (page type landing page) and `generate_lead` with `lead_source` `landing_page` (`70-performance.md` → "The site's events (GA4 and the dataLayer)"). The cookie consent model decides when tags load (`71-tracking-setup.md` → "Tracking and consent"). Setting up GA4, Tag Manager, ad conversions and the Meta Pixel: `71-tracking-setup.md`. SI explains and checks; it never creates tags, conversions or campaigns.

## Before ads point at the page
Don't let an ad link to a landing page until each of these holds (`71-tracking-setup.md` → "Tracking and consent"); record them in the ad campaign plan (`../../templates/ad-campaign-plan.md`):
- Checklist Steps 1 and 2 are done: the page shows the business, brokerage and license from Site Settings.
- The page's form is **Followed up** (`23-crm-follow-up.md`).
- The tracking IDs are set (`71-tracking-setup.md`), checked signed out in a private window with `?ggms_debug=1` (`70-performance.md`). Don't submit the form just to check tracking: when a form test is needed, it's the one approved test in `21-crm-forms.md` → "Test a form (once per form, with the client's OK)".
- The domain is connected. Whether ads can use the temporary `*.site.ggms.com` address (Meta domain verification, link previews) is `Pending verification`: recommend connecting the domain first; if the client can't wait, the ad links will need changing after the switch.
- GGMS has access to the ad accounts, or the client chose not to give it (`72-give-ggms-access.md`).

- The client has looked at **CRM Settings → Marketing → Tracking** ("All Marketing Campaigns"). What it records is `Unknown`, so this is a look, not a setup step: mention it, don't configure it, and point to GGMS help or support (`71-tracking-setup.md` → "Tracking and consent").

## Search engines
Landing pages are hidden from search engines and menus by design (`00-how-the-template-works.md` → "Where things live"). Don't add them to a menu or change Rank Math settings to index them (`01-rules.md` → "Off-limits even with approval"). Report them by campaign, not by search.
- Checked on the template (2026-11-26): landing pages are noindex, left out of the sitemap and of site search, and the page title is the headline. Don't change those Rank Math settings.

## Guides (downloadable PDFs)
A guide is a Guides post at `/guides/<name>/`, built with `acf/create-guide` as a draft (`32-make-it-yours.md` → "Where it lives"):
- After the visitor sends the form, the page shows a **Download** button for the PDF (a landing page whose offer is a free guide shows it on its thank-you step). With no PDF set, the guide section hides.
- **Fields:** Short description, PDF, Cover, What's inside 1–5 (`guide_summary`, `guide_file`, `guide_cover`, `guide_inside_1`…`5`).
- **The PDF is the client's**, a guide they can stand behind (`60-buildout-strategy.md` → "3. Gap check: what's missing for this client"). Record the cover image's source (`08-when-things-go-wrong.md` → "Photos and files"). A PDF without text is an accessibility barrier.
- **An accessible PDF:** real text (not a scanned or image-only page), tagged, with a logical reading order, headings in order, alt text on images and descriptive link text. The client or their designer exports it that way; SI checks it before the guide is published and asks for a fixed file if it fails (`32-make-it-yours.md` → "Accessibility checks").
- **The form** is the guide template's own "Guide Download" form: first name, last name and email, no phone. It isn't a setting. The guide's title fills the hidden message box (`21-crm-forms.md` → "What the site adds to each lead").
- **Follow-up:** a guide download gets the guide and one related question (`23-crm-follow-up.md` → "Every form needs a follow-up workflow").
- **Lead value:** guide download, GGMS default 20. In GA4, don't count `generate_lead` and `guide_download` for the same request twice (`70-performance.md`).
- **The sample guide PDF:** replace it or trash it before launch (`32-make-it-yours.md` → "Fill", step 6).
- A free-guide section on a service page uses the Contact page form, not Guide Download (`21-crm-forms.md` → "Which form each page uses").

## Events and seminars
A client appreciation event, home buyer seminar or community event gets one landing page (Build a landing page) with:
- **An RSVP form** that's a GGMS CRM form, placed by its CRM form ID on the Form tab (`custom`), never Elementor's Form widget (`21-crm-forms.md` → "The rule: every form is a GGMS CRM form"). Ask only what the event needs.
- **A reminder and follow-up workflow** on that form (Form Submitted): a confirmation, a reminder before the event and a thank-you after (`23-crm-follow-up.md` → "Every form needs a follow-up workflow"). A one-off invitation to a list is a send to many with the typed confirmation.
- **Fair Housing wording:** describe the event and the place, never who it's for by a protected characteristic (`01-rules.md` → "Fair Housing and compliance").
- **Accessible venue details:** the address, parking, step-free access, restrooms, and how to ask for an accommodation (from the client; never claim access SI can't confirm).
- **After:** set the page to Draft with the client's OK.

## Print pieces (QR codes, signs, mailers)
Each print piece (a yard sign rider, a postcard, a flyer) points to one landing page or page made for it, so its results can be counted.
- **QR code:** from a tracking link the client makes for that piece (`71-tracking-setup.md` → "Tracking and consent"); each tracking link gives a QR code and a click count. One link per piece or mailing.
- **Brokerage name and Equal Housing** on every piece, as the state's rules and the broker require (`03-compliance.md` → "Team advertising").
- **No financing terms** (`03-compliance.md` → "Rates, payments and incentives") and only the client's own listings with the seller's OK.
- SI drafts the copy only; the client or their printer designs, prints and mails it.

## After the campaign
The quarterly sweep looks for landing pages for old campaigns (`33-after-launch-and-blog.md` → "Content and compliance sweep"). Set an old page to Draft with the client's OK; never delete it. When an agent leaves, check pages with them as the Agent (`36-client-changes.md`).

## Done when
- The page is published with approval; signed out, it shows the right form and `[Area]` fills from `?area=`.
- The form is **Followed up**, one approved test reached the CRM, and the test lead is tagged.
- Leads route to the agent or group the client chose, or deliberately go to the fallback.
- The before-ads gate passes, or the session report says which item is open.
- Each published guide shows its form and the client's PDF, and the PDF is accessible (real text, tagged, reading order checked).
- Alt text and heading order are checked on every new page and guide.

## Don't
- Don't build an ad page as a normal Page or with Elementor's Form widget.
- Don't create, change or pause ads, budgets, audiences, tags or conversions; propose, and the client or GGMS acts.
- Don't put `utm_content` on a tracking link to an agent's landing page.
- Don't ask for or type passwords to any ad or analytics account.
