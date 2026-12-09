# Checklist step 2, Broker, MLS and legal: brokerage, MLS rules, legal pages, common questions

On current template versions this step also holds the **Common questions** row (FAQ answers checked for the client's state and brokerage); how to rewrite them is in `30-replace-samples.md` step 5. The card tells the client to ask their broker early, because the answers can take days.

Field names verified on the GGMS template (v1.58.0), 2026-12-01. This step blocks launch: the brokerage and MLS wording is a legal requirement, and every value comes from the broker or the MLS, word for word. Hand any question about what the rules require to `../../specialties/real-estate-compliance.md`.

## Goal
Replace the template's sample brokerage, license and MLS wording with the client's, date the legal pages, and confirm the vendor disclaimer. These show in the footer of every page, on listing pages and on the legal pages.

## Ask the client (from their broker or MLS)
The client can send the broker one request for all of these with the broker request template (`../../templates/broker-request.md`).

| Fact | Notes |
|---|---|
| Brokerage name, website, license number, states licensed in | Exactly as the broker requires them to appear. **License number here is the brokerage's** (it shows in every page's footer). An agent's own license goes on their team member profile (`license_number`, `30-replace-samples.md`). A license number the client types without the broker's confirmation is a prefill to confirm, not a value to save. If the broker says an agent's license must also show site-wide, ask which field (`Pending verification`) |
| MLS disclaimer | The MLS's exact IDX wording, copyright line and logo rules. Never write or shorten it |
| MLS logo, REALTOR® or association logo | Only if the MLS or association requires or allows it; their files. The Equal Housing logo-to-text exception doesn't cover these logos. Turning a logo off needs the broker's confirmation that the MLS or association doesn't require it; while it's on, no design change may hide it (`01-rules.md`). Turning it off is a Compliance setting, so it's a live save the site admin approves once the broker confirms (`04-approvals-and-live-saves.md` → "Saves that go live at once"), not a change request. A change request is only for removing or moving a compliance element that no setting controls |
| Brokerage logo | Optional; show in the header and/or footer as the broker requires |
| Legal pages | Who reviews the Privacy, Terms and Accessibility pages (a lawyer), and the date they were last updated |
| Privacy contact | Email and phone for privacy requests; how fast they reply to accessibility requests |
| Cookie consent | Notice with opt-out (US default), Ask first, or No banner: the client or their lawyer decides |
| Text messages | Whether the business sends texts (this turns texting wording and workflow steps on or off) |
| Vendor relationships | Whether they receive referral fees or have business ties to any vendor (RESPA) |

## Where it lives
Site Settings → Compliance (saves go live at once: `04-approvals-and-live-saves.md` → "Saves that go live at once").
| Tab | Field (label on screen) | Field name |
|---|---|---|
| Brokerage | Brokerage, Brokerage website, License number, Licensed in | `brokerage_name`, `brokerage_url`, `license_number`, `licensed_in` |
| Brokerage | Brokerage logo (and for dark backgrounds); Show in the header; Show in the footer | `brokerage_logo`, `brokerage_logo_dark_scheme`, `show_brokerage_logo_header`, `show_brokerage_logo_footer` |
| MLS and REALTOR® | MLS disclaimer | `mls_disclaimer` (the sample starts "[MLS IDX disclaimer — insert the exact wording…") |
| MLS and REALTOR® | Show MLS logo, MLS logo (and for dark backgrounds) | `show_mls_logo`, `mls_logo`, `mls_logo_dark_scheme` |
| MLS and REALTOR® | Show REALTOR® or association logo, the logo (and for dark backgrounds) | `show_association_logo`, `association_logo`, `association_logo_dark_scheme` |
| Legal and privacy | Legal pages last updated, Accessibility reply time, Email and Phone for privacy requests | `legal_updated`, `accessibility_reply`, `privacy_email`, `privacy_phone` |
| Legal and privacy | Cookie consent | `cookie_banner` (`optout` default, `optin`, `none`) |
| Legal and privacy | We send text messages | `send_texts` (`yes` default, `no`) |

Vendor disclaimer: Vendors → Page settings, field `vendors_disclaimer` (`30-replace-samples.md`). The Checklist's "My MLS approved this wording" and "A lawyer reviewed these pages" ticks are the client's own confirmations: SI never ticks them.

## Fill
1. Brokerage tab with the broker's exact values. Save; check the footer.
2. MLS tab: paste the MLS disclaimer exactly, from the broker's or MLS's own text (`01-rules.md` → "A broker's OK passed on by the admin"). If it looks incomplete (no MLS name, no copyright line, credits "the MLS" instead of the listing brokerage), say so and ask the client to confirm it's the exact wording before saving; turn logos on only if the MLS requires them, and upload the files.
3. Legal and privacy: the date, privacy contact, cookie consent and text messages choices the client (or their lawyer) gives. Keeping the default cookie consent (Notice with opt-out) is a normal save; changing to Ask first or No banner, now or later, needs a typed confirmation (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities"; what No banner does: `32-make-it-yours.md`).
4. Legal pages (`/privacy-policy/`, `/terms-of-service/` and the Accessibility page) are samples built as Elementor pages; business details on them come from Site Settings. Tell the client a lawyer must review them. Text changes come from the client or their lawyer, word for word: SI applies them over the Elementor MCP (which saves a draft), shows the preview and publishes with approval (`04-approvals-and-live-saves.md`). It doesn't give legal advice or write new terms. Then set Legal and privacy → Legal pages last updated.
5. Vendor disclaimer: show the template wording; the client confirms it with their broker or attorney, or gives new wording.

## When the client's MLS changes
A new or added MLS touches more than the disclaimer:
1. **The feed:** GGMS connects MLS feeds and handles MLS approval (`80-ggms-resources.md` → "What GGMS onboarding handles (so SI doesn't duplicate it)"). SI never requests or changes a feed; the client asks GGMS.
2. **Wording and logo:** the new MLS's exact disclaimer and logo rules, from the broker or MLS (Fill step 2). Keep the old wording until the new feed is live.
3. **Searches:** saved searches built on the old MLS's fields may return nothing on the new feed. After the switch, re-check every page with a search (`20-crm-saved-searches.md` → "Check it, then flag it") and set Listings check to Needs review where it fails.
4. **MLS names on pages:** MLS subdivision names (`community_mls_subdivisions`), school MLS names and district values come from the MLS: re-check them against the new feed's search suggestions.
5. Record the change and the date in the profile.

## Equal Housing logo or statement
 In an acknowledged `Client – Footer` copy, the Equal Housing Opportunity logo may be replaced by a text statement (or the statement by the logo) with the **broker's written OK**. Ask for that OK as the broker sent it (the email text pasted in), not "my broker said it's fine", and take the statement's wording from the broker word for word. The site admin's own yes approves the save. The statement sits where the logo was, as readable as the footer's other legal text. Record the swap, the date and the broker's OK in Website → Customizations. This exception covers only Equal Housing: every other compliance element stays as it is (`01-rules.md` → "Off-limits even with approval").

A missing or wrong compliance element is recorded as a finding (`03-compliance.md` → "First, always").

## Done when
- The Checklist's "Broker, MLS and legal" rows show no sample text, and the client has ticked "My MLS approved this wording" and "A lawyer reviewed these pages" themselves.
- The footer of a signed-out page shows the right brokerage, license and disclaimer.

## Don't
- Don't write, paraphrase or shorten a disclaimer, license line or legal text.
- Don't tick the client's confirmation boxes.
- Don't choose the cookie consent or text messages setting for the client.
