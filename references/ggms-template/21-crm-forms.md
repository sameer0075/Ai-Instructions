# Forms and where leads go: GGMS CRM forms

Verified on the GGMS template and GGMS's test CRM account, 2026-11-16 to 2026-12-01. Nothing in the test account is copied to clients: check the client's own CRM (`00-how-the-template-works.md` → "What belongs to GGMS").

**Questions about lead flow** ("how are my leads routed?", "why didn't Sam get this lead?") that change nothing: read them through `../../specialties/crm-intelligence.md`, using this file and `22-crm-lead-routing.md` for the template's facts. Changes go through `../../specialties/template-buildout.md`.


**Often missed:** the Contact page form also serves service pages (their Form and free-guide sections), Join our team and each open position. Don't build separate forms for them.
## How it works
Every form on the site is a **GGMS CRM form**: built in the client's CRM (Forms), shown on the site by the GGMS CRM Form widget, and sending its answers straight into the CRM as a contact and lead. The site doesn't store form answers.

## The rule: every form is a GGMS CRM form
Whenever anyone asks for a form on the website (contact, sign-up, questionnaire, open house, giveaway, referral, job application), build or reuse a form **in the client's GGMS CRM** and place it with the **GGMS CRM Form** widget. Never use Elementor's Form widget, a WordPress form plugin, an embedded third-party form or hand-written HTML. Why: a CRM form puts the lead straight into the CRM, where lead routing, campaign data (`utm_…`), consent wording, the `form_submit` tracking event and follow-up workflows all work. Other forms keep personal data in WordPress and skip all of that. If the CRM form builder can't do what's needed, write a change request (`40-extending.md`); don't work around it.

During onboarding, GGMS creates the client's own forms in their CRM and connects the widgets. Never assume this happened: check the client's Forms list against the widgets on the site ("Find forms that are missing or broken" below) and test each form once.

## Which form each page uses
| Page | Form | Where it's chosen |
|---|---|---|
| Contact page | Contact page form | Site Settings → Website → Connections → **Contact page form ID** (`contact_form_id`). Empty = the widget's own form: "Contact Agent (website)" on current template versions, "Contact Agent" on older sites; on a client's site check which form actually shows (signed-out HTML, below), because the widget's saved form may not exist in their CRM |
| Service pages (Form section), Join our team and open positions, service free-guide sections | The same Contact page form | Same field |
| Home value page (Home valuation service) | Home value form | Website → Connections → **Home value page form ID** (`home_value_form_id`). Empty = the widget's own form: "Home Value" on current template versions; sites before that showed the Guide Download form there, which has no phone or address field |
| Free guide pages (`/guides/…`) | "Guide Download" form: first name, last name, email (no phone) | The guide template's own form; not a setting |
| Landing pages (`/lp/…`) | Picked per page: the Home value form, the Contact page form, or another CRM form by ID | Landing page → Form tab: **Form** (`lp_form`: `site` = the form from Site Settings, chosen by the **Offer**: Home value offer → Home value form, other offers → Contact page form; `custom` = **CRM form ID** `lp_form_id`). Each landing page carries all three form widgets; the page shows one |
| Listing stories (`/ls/…`) | The story's own form, else the Contact page form | Listing story edit screen (`ls_form_id`); empty = the Contact page form |
| Sign-in and registration pop-up | GGMS IDX registration | GGMS; not editable |

Fill a form ID field only when the client wants a different CRM form than the one already connected. Find a form's ID in the CRM under **Forms**: each row's checkbox carries the form's ID as its value (screen readers announce it; it isn't printed on the row), so read it from the page's accessibility tree, or ask the client to copy it (the tab counts can differ from the rows shown). Paste it, then test.

## What the site adds to each lead
- **Message box pre-filled** so the agent knows why the lead came in, for example "Hi, I'd like to talk about <topic>." from an "Ask about" button (`/contact/?about=<topic>`), the guide's title on guide pages, or the job title on open positions. On guide pages the message box is hidden but still sent.
- **Address pre-filled** on the Home value form when the visitor typed it on another page (`/services/home-valuation/?address=…`).
- **Campaign data:** landing pages add `utm_campaign=lp-<page name>`; a landing page with an **Agent** adds `utm_content=agent-<team member page name>`. Whether the CRM stores these values on the contact is `Pending verification`: in a GGMS test account (2026-12-02) no contact had campaign data, including a real website lead (`27-site-and-crm-map.md` → "Before trusting the CRM").

## Send leads to the right agent (CRM lead routing)
- In the CRM: **Settings → Leads & data → Lead Routing** (visible only to the CRM Owner; `22-crm-lead-routing.md`). For agent landing pages, add one rule per agent: Marketing campaigns › **Content** includes `agent-<team member page name>` → that agent. The rule works only if the CRM stores the campaign value (above): test it once with an approved landing page lead and read the contact's Marketing campaigns before relying on it; if they're empty, route by the form instead.
- Tracking links (WordPress toolbar → Tracking link) can set their own campaign values; a link's own `utm_content` replaces the agent value.

## Test a form (once per form, with the client's OK)
A test creates a real lead in the CRM. Ask first, use the client's own test details (never a real contact's), then check in the CRM that the contact has first name, last name, email, phone and the message. Then tag the test lead (for example a "test" tag): tagging is the default end state. Tag it right after its own test: that's one contact and the last step of that test, not a batch, so the signed-in admin's normal approval covers it, even when several forms are tested in one session. Test leads left untagged from earlier tests are a different case: tagging them later serves one goal, so they count together even when clicked one by one, and two or more need the Owner's `TAG <n> CONTACTS`. Tagging several test leads together in one bulk action reaches more than one contact: the CRM account Owner types `TAG <n> CONTACTS` (`01-rules.md` → "Who approves"). Delete it only if the client asks; deleting is the CRM account Owner's typed confirmation (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities"). Also check the timeline shows the follow-up workflow enrolling, and that the agent got the task or alert.

**Known issue to check on each new site:** in GGMS's test account, the "Contact Agent" form saved only the email on the contact, and its builder couldn't save a fix (500 error); on current template versions the template's widgets use a new form, "Contact Agent (website)", with name, email and phone mapped; its test stored the name but not the phone (Phones mapping not applied by the CRM, reported to GGMS), so check the phone on a test contact. The phone can be stored in the contact's custom data instead of its phone list (seen 2026-12-02), and the Contacts filter "Phone is not empty" still matches it, so read the phone on the record itself, not with the filter. The old form saved only the email (name and phone not mapped to the contact, 2026-11-16). **Read-only check first:** open the most recent real contact from that form (Contacts, source or timeline "Submitted '<form name>'"): a name and phone on the record mean the mapping works. With no such contact, the client can open the form builder and read each question's Store response; SI only reads it there and leaves without saving. If the test shows "Unknown Contact" or a missing phone, the form's field mapping needs fixing in the CRM form builder (each question's "Store response" setting). Tell the client; if the builder won't save, it's a GGMS support request.

## Lead values (for reports)
Website → Connections → **Lead values** sets a dollar value per lead type (showing request, listing question, phone call, contact form, service or landing page form, other form, guide download, account sign-up), sent with lead events to Google Analytics, Google Ads, Meta and Microsoft Ads. The site starts with GGMS's defaults (showing request 250, service or landing page form 150, phone call 120, listing question 100, contact form 75, other form 40, guide download 20, account sign-up 10); change them to the client's own numbers, or empty a box to send no value ([Set lead values](https://www.ggms.com/help/set-lead-values/)).

## When someone asks for a new form
1. **Reuse first.** Check the client's CRM (Forms) for a form that fits: the forms the site already uses (Contact page, Home value, Guide Download) or another one. Often the page only needs the Contact page form with a pre-filled message (`/contact/?about=<topic>`), not a new form.
2. **Plan it with the client:** the form's name in the CRM (say what it's for, for example "Open House Sign-in – 123 Main St"), each question, which are required, and the consent line. Ask only what the follow-up needs; every extra question lowers sign-ups. Phone and texting consent follow Compliance → "We send text messages" (`send_texts`): when it's No, don't ask for text consent or promise texts.
3. **Build it in the CRM** (Forms), in the client's signed-in browser or by the client from SI's steps. Map every question that belongs on the contact with **Store response → Object: Contact → Field** (first name, last name, email, phone at least). Without it the contact shows as "Unknown Contact" with only an email. Publish the form (a Draft form works, but keep the CRM tidy). Check each mapped question names a Field: Store response can be on with no Field and saves without a warning, and editing a Draft form publishes it (seen 2026-12-02).
4. **Place it.** Add the GGMS CRM Form widget to the page or section, pick the form or paste its form ID, as a draft. Site-wide forms use their Site Settings field instead (Website → Connections). A new page with a form follows the publishing rules in `04-approvals-and-live-saves.md`.
5. **Connect a follow-up workflow** (`23-crm-follow-up.md`) before the form goes live.
6. **Test once** with the client's OK (below), then record the form in the session report (name, form ID, page, workflow) and, for a new form with its workflow, a component record (`../../specialties/template-buildout.md` step 7).

**Where a new form goes.** For an open house at the client's own listing with a Listing story, use the story's Open houses tab (`37-listing-stories.md`). For one event or campaign (an ad page or sign-in for an open house, a giveaway), use a landing page (`/lp/<name>/`) and put the form's ID in its form field (`lp_form_id`); landing pages carry the agent and campaign for routing. For a form that belongs on an existing **Page** with its own Elementor layout (Pages → the page), the GGMS CRM Form widget is an Elementor V3 widget, so it's placed in the Elementor editor in the browser (the Elementor MCP can't place it), on that page's draft, then published with approval. Pick the form explicitly, and after any Elementor editor save on a page with a CRM Form widget, check which form the page shows (signed-out HTML): a save can drop the widget's form choice, and an unset widget follows the newest form in the CRM (seen 2026-12-02). Community, service, team and other post-type pages have no layout of their own (a Theme Builder template builds them from fields): use the form the type already shows (services show the site's Contact page form from Website → Connections, turned on or off per service with Show the form; a landing page has its own `lp_form_id`), the "Ask about" link to the Contact form, or a landing page; never place a widget in a template original, and fork the template only as an acknowledged fork (`40-extending.md` → section 5).

**The default contact form.** When Website → Connections → Contact page form ID is empty, the widget falls back to its own form: "Contact Agent (website)" on current template versions, "Contact Agent" on sites cloned before it. Don't assume that form exists in the client's CRM (nothing is copied from the test account): check the CRM's Forms list, and if it's missing, put the ID of the client's own contact form in Contact page form ID (a live save, `04-approvals-and-live-saves.md`).

## Find forms that are missing or broken
Read the form IDs in Site Settings (signed in); check the pages themselves signed out. **To see which form a page shows:** load the page signed out and look for the CRM form IDs (from the Forms list) in its HTML: the ID that appears is the form on the page. On a landing page all three widget IDs appear; the one that shows follows `lp_form` and the Offer (table above). Flag any non-CRM form (Elementor Form widget, a plugin, embedded HTML) as **Not a CRM form**.

Run this check during a buildout, before launch, and when the client asks "are my forms working?". It reads the site signed out and the CRM's Forms screen; it changes nothing.

| Where | Expected form | Missing or broken when |
|---|---|---|
| Contact page `/contact/` | Contact page form | No form shows; `contact_form_id` names a form that isn't in the CRM |
| Home value page `/services/home-valuation/` | Home value form | Same, with `home_value_form_id` |
| Each published service page | "Have a question? Send us a note." section with the Contact page form | Section shows no form |
| Join our team `/careers/` and each open position | Contact page form (job title pre-filled) | No form, on a Team, Brokerage or Multi-office site |
| Each published guide `/guides/<name>/` | Guide Download form | No form, so the guide can't be requested |
| Each published landing page `/lp/<name>/` | The form its Form tab picks (`lp_form`, `lp_form_id`) | No form, or a CRM form ID that doesn't exist |
| Each published listing story `/ls/<address>/` | The story's form (`ls_form_id`), else the Contact page form | No form, or a CRM form ID that doesn't exist |
| Any page where the client wants leads (an event, a campaign, a community they promote) | A CRM form, or a clear Contact link | The page asks people to "sign up" or "register" but has no form |

Also flag, for every form found:
- **Not in the CRM:** the form ID on the page isn't in the CRM's Forms list (often a form ID copied from another site, or a deleted form).
- **Not mapped:** a test or the form's settings show name or phone not stored on the contact.
- **Draft** in the CRM, or the name doesn't say what it's for.
- **Follow-up:** the form's follow-up label (`23-crm-follow-up.md` → "How to tell if a form has one").

Report each as Missing, Broken or OK with the page address, plus its follow-up label. For a missing form, offer to create it ("When someone asks for a new form") and wait for approval. Never add a form by any other means.

## Follow-up workflows
Every form should have a follow-up workflow in the CRM; propose each one in the CRM workflow plan (`../../templates/crm-workflow-plan.md`). How to check, flag "No follow-up", check that the CRM can send, and build the recommended workflow: `23-crm-follow-up.md`.

## Done when
- The form exists in the client's CRM, with name, email and phone mapped to the contact.
- The GGMS CRM Form widget shows it on the page (draft or published, as approved).
- Its follow-up label is **Followed up** (`23-crm-follow-up.md`), or the client has chosen otherwise and the label is in the session report.
- One approved test send reached the CRM.

## Don't
- Don't change the CRM forms' questions without the client: the CRM owns them, and other pages may share the form.
- Don't paste a form ID from another site.
- Don't send test forms with real people's details.
- Don't build a form with Elementor's Form widget, a form plugin, an embedded third-party form or custom HTML.
- Don't turn on a workflow that emails or texts leads without the client approving each message.
