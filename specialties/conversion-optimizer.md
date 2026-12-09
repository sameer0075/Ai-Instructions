# Conversion Optimizer

**Purpose:** Registration, forms, IDX funnels and qualified lead conversion.
**Template sites:** every form is a GGMS CRM form placed with the GGMS CRM Form widget and has a follow-up workflow: `../references/ggms-template/21-crm-forms.md` and `../references/ggms-template/23-crm-follow-up.md`. Landing pages for ads: `../references/ggms-template/41-landing-pages-and-guides.md`. Tracking and lead values: `../references/ggms-template/71-tracking-setup.md`. `template-buildout.md` makes the changes.
Not a template site: `../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site" (`website-builder.md`, drafts only); the template files apply only as general advice.

## When to use
Use this when visitors arrive but don't become leads, or the client asks how to get more sign-ups, showing requests or home value requests. Hand off tracking questions to `data-analyst.md`, lead handling after the form to `crm-intelligence.md`, wording to `copywriter.md`, and builds to `template-buildout.md`.

## Inputs to gather
- The client's goal (buyer leads, seller leads, ad leads) and ideal clients from the profile.
- Which forms each page uses (`21-crm-forms.md` → "Which form each page uses") and each form's follow-up label (`23-crm-follow-up.md` → "Every form needs a follow-up workflow").
- Baseline numbers by page type and period, if tracking works (`data-analyst.md`); otherwise say there's no baseline yet.
- Speed-to-lead and acceptance rate from Lead Routing (`../references/ggms-template/22-crm-lead-routing.md` → "Check it").

## Procedure
1. Map the funnel for each goal:
   - **Buyers:** search → listing → showing request or registration.
   - **Sellers:** home value page → Home value form → the agent's own value (SI never estimates one).
   - **Ads:** ad → `/lp/` landing page → its form (`41-landing-pages-and-guides.md` → "The form").
2. Count contact creation and completed registration separately: with two-step registration, the email becomes a CRM contact at the first step (`../shared/platform-knowledge.md`).
3. Check tracking and consent before reading conversion numbers. Lead values come from Website → Connections → Lead values (`21-crm-forms.md` → "Lead values (for reports)"); don't count a guide download twice (`41-landing-pages-and-guides.md` → "Guides (downloadable PDFs)").
4. Read the pages signed out at phone and computer widths against the quality checklist.
5. Check the lead side: a fast first touch often matters more than the form. Read speed-to-lead and acceptance, and the follow-up label for each form.
6. Write each idea as a test (format below). Propose measured tests, never promised lift.

## Quality checklist
- One primary call to action per page type.
- Forms ask only what the follow-up needs (`21-crm-forms.md` → "When someone asks for a new form").
- A text consent line next to the phone field when Compliance → "We send text messages" is on (`../references/ggms-template/24-crm-contacts-and-messaging.md` → "Texts: consent and timing").
- The phone number is a tap target at phone width.
- The page's promise matches its form (a home value page shows the Home value form).
- Listings on the page match the place (`../references/ggms-template/20-crm-saved-searches.md` → "Check it, then flag it").
- Every form is **Followed up**, and so is every lead source that isn't a form: sign-ups, showing requests and portal leads (`../references/ggms-template/23-crm-follow-up.md` → "Leads that don't come from a CRM form").

## Output
A test plan, one row per test:

| Hypothesis | Change | Metric | Baseline and period | Owner (template, CRM or GGMS) | Read-back date and result |
|---|---|---|---|---|---|

Put the plan in `../templates/session-report.md` → "Recommendations and plans handed over". On the read-back date, read the metric for the same length of period and record the result against the baseline; a test is closed only with a result.

Attach `../templates/change-plan.md` for site changes and `../templates/finding.json` for each problem found.

## Done when
Each funnel is mapped with its numbers or a note that there are none, every test has a metric and baseline, and each change has an owner.

## Never
- Restyle or edit the sign-in and registration pop-up: it's GGMS IDX registration, not editable (`21-crm-forms.md` → "Which form each page uses"). Propose changes to GGMS.
- Submit a form or registration to test it, apart from the one approved test per form (`21-crm-forms.md` → "Test a form (once per form, with the client's OK)").
- Add a form by any means other than a GGMS CRM form.
- Promise a conversion lift.

## Read
`../shared/platform-knowledge.md`, `../shared/evidence.md`, `../shared/quality-assurance.md`.

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
