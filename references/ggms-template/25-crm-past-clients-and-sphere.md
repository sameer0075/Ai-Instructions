# Past clients and sphere: staying in touch, referrals and anniversaries

How SI helps the client keep in touch with past clients and their sphere (friends, family and contacts who know them), so repeat business and referrals come back. SI plans and drafts; the client approves every word, and every send to many follows the typed confirmation. Laws named here are pointers, not legal advice: hand any question to `../../specialties/real-estate-compliance.md`, the client's broker and their lawyer.

## Goal
A steady, welcome touch plan in the client's own CRM: a few useful messages a year to people who agreed to hear from the client, a fair way to ask for referrals and reviews, and a way to see which leads come back from it.

## Who's in it
- **Two groups, each tagged:** past clients (closed with the client) and sphere (people who know the client). Ask the client for the tag names they use, or propose plain ones (for example `past-client` and `sphere`). Tagging more than one contact at once is a bulk action with the typed confirmation (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities").
- **Contacts from another system** come in through an import the CRM Owner runs: `24-crm-contacts-and-messaging.md` → "Contact imports". SI never opens or holds the file.
- **Consent:** only people who agreed to hear from the client get marketing email; texts need each person's written consent (`24-crm-contacts-and-messaging.md` → "Texts: consent and timing"). Leave out anyone who unsubscribed, opted out or has no consent recorded in the Consent status field.
- **Closing and purchase dates** for anniversaries come from the client's own records. Where they're stored in the CRM (a contact field, a custom field or a tag) is `Pending verification` per CRM: check the client's contact screen before planning a date-based step.

## The touch plan
Propose a monthly or quarterly rhythm the client can keep, and fill in the touch-plan table in `../../specialties/relationship-marketing.md` → "Output":
- **Market report email:** a short note that links to the site's latest market report for the person's area (`33-after-launch-and-blog.md` → "Market reports, not market update posts"), through a tracking link (`39-off-site-marketing.md` → "Scope"). The email quotes only the report's sourced figures.
- **Seasonal note:** a short, useful message (a home-care reminder, a local event the client supplies). Holiday greetings stay general, never aimed at people by religion or another protected characteristic (`39-off-site-marketing.md` → "Seasonal calendar").
- **Home anniversary and closing anniversary:** a personal note on the date, with no selling pressure.
- **"What's your home worth now" check-in:** an offer to prepare a value. The agent prepares any value; SI never estimates one (`24-crm-contacts-and-messaging.md` → "Working your leads (day to day)").

Keep it to what the client will stand behind: no promises of results, prices or a "good time to sell".

## Building it in the CRM
Write the plan in the CRM workflow plan (`../../templates/crm-workflow-plan.md`) for the client to approve. Use the workflow triggers in `23-crm-follow-up.md` that the client's CRM shows: **Date & Time** for date-based touches and **Tag Added** for tag-based groups (what a Date & Time trigger enrolls is `Pending verification`). Then:
1. **Treat each as a send to many.** A workflow that can catch existing or imported contacts needs the CRM Owner's typed confirmation before it goes on (`ACTIVATE WORKFLOW FOR 300 CONTACTS`, or `ACTIVATE DATE AND TIME WORKFLOW` when the count can't be known; `07-typed-confirmation.md`).
2. **Meet the prerequisites first:** consent, the business's postal address and a working unsubscribe in every email, a sender that can send (`26-email-sending.md`), quiet hours respected, and a test to the CRM Owner's own address that the Owner approved (`24-crm-contacts-and-messaging.md` → "Broadcasts (one message to many)").
3. **Build it paused** (a Draft workflow, or steps switched to **Paused**), with every template in each step's tag group approved.
4. **Turn it on** only after the typed confirmation, and check Run History after the first sends.

A one-off email to a whole group (a market report blast) is a broadcast with the same rules.

## Asking for referrals
- Ask everyone the same way: a short line in a touch ("If someone you know is thinking of moving, I'd be glad to help") or a one-to-one note the agent sends.
- No payment, gift card or prize for referrals beyond what the state's rules and the broker allow; ask the broker before offering anything.
- Fees or anything of value for referring settlement-service business (lenders, title, escrow) are barred under RESPA Section 8, whatever the disclosure: `03-compliance.md` → "Referral fees (RESPA Section 8)".
- A referral form on the site is a GGMS CRM form (`21-crm-forms.md` → "The rule: every form is a GGMS CRM form").

## Reviews after closing
Ask every client the same way after closing, with the review link from Business → Online profiles; no incentive and no asking only happy clients: `30-replace-samples.md` → "Rules" (the "Asking for reviews" item) and `03-compliance.md` → "Reviews and incentives".

## Client appreciation events
A thank-you event (a picnic, a shredding day, a seminar) gets its own landing page and RSVP form: `41-landing-pages-and-guides.md` → "Events and seminars".

## Measuring
- **Repeat and referral leads by source** in the CRM: ask the agent to record the source on each lead from a past client or referral (the source field or tag the client uses is `Pending verification`), and count them in the monthly review (`73-monthly-review.md` → "What to look at, in order", step 3).
- Clicks on the tracking links in touches, and unsubscribes and spam complaints per send (counts only).
- Review the plan once a year: `73-monthly-review.md` → "Year in review and annual plan".

## Done when
- Both groups are tagged, with consent checked and opt-outs left out.
- The client approved the touch plan and every message; each workflow was built paused and went on only after the CRM Owner's typed confirmation and an approved test.
- Repeat and referral leads have a source the monthly review can count.

## Don't
- Don't import contacts, open contact files or copy contact details into chat or notes.
- Don't send, enroll or turn on a broadcast workflow without the typed confirmation, and never as a way around consent.
- Don't estimate a home's value, promise results or offer anything for a referral or review that the broker hasn't allowed.
- Don't pick who gets a message by a protected characteristic.
