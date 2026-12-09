# Incidents and requests from the public

Added in audit phase 4, 2026-12-02. What SI does when something breaks or a member of the public asks for something. In every case: read first, write nothing until the cause is clear, never put personal details in notes or chat, and keep the undo log and session reports as they are.

## The site is down, slow, or a listings search is broken
1. **Read-only checks first:**
   - Open the page signed out, then ask the client to try another device or network (a phone on mobile data): is it "only for me" or "for everyone"?
   - Check whether SI or anyone changed something recently: the undo log, the session reports, and the client ("did anything change today?").
   - For a listings search, a map or a property page: these are GGMS IDX (developer-owned, `01-rules.md` → "Off-limits even with approval"). Note the page address, what it shows and what it should show.
   - Forms and listings failing together on every page usually means the CRM is down (a 30-minute CRM outage on 2026-12-03 did that on every site): nothing on the site needs changing (`27-site-and-crm-map.md` → "Before trusting the CRM").
2. **If SI's own recent change could be the cause,** say so and offer to put it back from the undo log, with the client's approval (`04-approvals-and-live-saves.md` → "Saves that go live at once").
3. **Otherwise it's GGMS's:** draft the support request for the client (support@ggms.com, which opens a ticket, or live chat on ggms.com, 9 to 5 Eastern, Monday to Friday: `80-ggms-resources.md`). Include: the page address, the time it started, "only me or everyone", the browser and device, a screenshot, steps to see it, and any recent change. Outside support hours, the email still opens a ticket; say when to expect a reply.
4. **Don't:** change IDX settings, install a plugin, clear caches site-wide or retry heavy reads to "test" it (`50-server-load.md`); a 429 or 503 means wait.

## Spam leads
- Spam contacts from a site form are the form's and the CRM's business: tell the client and draft a support request to GGMS with the form name, how many and since when (whether a form has spam protection and how to turn it on is `Unknown`: ask GGMS). Until GGMS answers: tag the spam contacts `spam` (one tag, never other contact changes): one contact with the signed-in admin's OK; more than one contact is a bulk action, so the CRM account Owner types the confirmation (`TAG 12 CONTACTS`, `07-typed-confirmation.md` → "Typed confirmation for sensitive activities"). Then add **Who can enter → not tagged `spam`** to the form's workflow if its settings offer it (`Pending verification`), and keep a count per week to send GGMS.
- Don't add a captcha or form plugin (plugins are off-limits), don't message the spam contacts, and don't delete them: deleting contacts is a typed confirmation by the CRM account Owner (`07-typed-confirmation.md`), and the Owner decides.
- Check the form's follow-up workflow isn't texting or emailing spam addresses; pausing a form's follow-up needs the Owner's typed confirmation (`PAUSE 1 WORKFLOW`: singular with a count of 1, plural above it, `PAUSE 3 WORKFLOWS`; `07-typed-confirmation.md` → "Building the phrase").

## A site that may be hacked
Signs: pages or posts nobody wrote, links to unrelated sites, the site sending visitors elsewhere, new admin users, or a security warning in Search Console or the browser.
- **Stop all writes at once.** Don't clean up, delete, unpublish or "fix" anything: it can destroy evidence and GGMS owns backups and restores (`08-when-things-go-wrong.md` → "Security").
- Tell the client to contact GGMS support now (email and live chat), with what was seen, the addresses and the time. Record what you saw in the session report (addresses and dates, no personal data).
- The client changes their own passwords; SI never asks for, sees or types them.
- Resume work only when GGMS says the site is clean.

## Privacy requests from a consumer
A person asks the client to delete their data, see what's held, or stop contacting them.
- **"Stop contacting me"** (any channel): honour it now. Mark the contact unsubscribed or do-not-contact in the CRM and remove them from active workflow enrollments: a change to one contact, approved by the signed-in admin. Never re-add them. Check any listing alert they have and stop it.
- **"Delete my data" or "what do you hold on me":** the client (the business) answers under their privacy policy and state law; their broker or lawyer advises. SI doesn't delete contacts on its own: deleting is the CRM account Owner's typed confirmation (`DELETE 1 CONTACT`), after the client decides. **Stop contacting them now:** a delete request also means stop, so while the client decides, suggest the person is marked do-not-contact and taken out of any active workflow (both are CRM changes the client approves, `04-approvals-and-live-saves.md`); never wait for a separate stop request. Website form entries go to the CRM; the site itself keeps no form entries (`Pending verification` per form type).
- Record the request's date, type and outcome in the session report and the client's requests log (`../../templates/requests-log.md`), without the person's name or details.
- **A reviewer withdraws permission** for their review: set the review to Draft promptly (a live change with the client's approval), then Trash it with their OK (`30-replace-samples.md`).

### Timing and verification
- Log the request's date as soon as it arrives (date and type only, no personal details), so the client can answer in time.
- Deadlines for answering vary by state law; the client's lawyer decides which laws apply and sets the deadline. SI doesn't state one as fact.
- The client verifies the requester's identity through their own process before sharing or deleting anything. SI never asks for, receives or looks at ID documents in chat.

## Complaints that aren't legal notices
"Your agent never called me", "you keep texting me", "your site showed a sold home as for sale".
- Send the complaint to the client, and to the broker if it involves an agent's conduct; log its date, type and outcome in the requests log (`../../templates/requests-log.md`), without personal details. SI drafts a calm reply for the client to send; it admits no fault and promises nothing the client hasn't approved.
- Check the likely cause read-only: the form's follow-up workflow and its last runs (`23-crm-follow-up.md`), lead routing (`22-crm-lead-routing.md`), and for listings, the IDX page (GGMS's).
- **"You keep texting me":** stop texts to that person now (above), check what consent the CRM records for them, and tell the client to involve their broker if the person says they never agreed. Text consent rules: `24-crm-contacts-and-messaging.md`.
- A lawyer's letter, an agency complaint or a demand: `08-when-things-go-wrong.md` → "Security" → "Legal notices and complaints".

## A visitor reports an accessibility problem
- Thank them through the client, record the date, the page and the barrier in the requests log (`../../templates/requests-log.md`; no personal details), and draft a reply for the client: what will be checked and when they'll hear back. The client sends it.
- Fix what lives in the client's content with the normal approvals: missing alt text, unclear link text, heading order, a PDF without text, a video without captions.
- Template and IDX problems (menus, the search, listing cards, contrast in template styles) go to GGMS as a change request (`../../templates/ggms-request.md`) with the page, the barrier and how it was found (`40-extending.md` → "Writing a change request").
- Keep the site's Accessibility link where it is (`01-rules.md` → "Off-limits even with approval").
- An ADA demand letter is a legal notice: `08-when-things-go-wrong.md` → "Security".

## Storms and emergencies
For a hurricane, flood or other emergency in the client's area (for Florida clients, hurricane season runs June through November), marketing pauses and the site points people to official help.
1. **Pause selling:** list the scheduled broadcasts and the workflows that send marketing (not a form's replies to new leads), and the ads and posts that are running. The client pauses ads and posts. SI pauses CRM sends only with the approval in `24-crm-contacts-and-messaging.md` → "A message that went out by mistake" (an emergency stop needs a plain yes; turning back on follows its rules).
2. **Notice on the site:** a short message in Website → Announcement (office closed, how to reach the client), approved by the client (`32-make-it-yours.md` → "Settings first: the list to check before any design fork").
3. **Resources page:** official, sourced links only: the county's emergency management office, the National Hurricane Center (NOAA) and the National Weather Service. SI never writes its own safety advice.
4. **No storm selling:** no storm-themed offers, "buy before prices rise" or urgency based on the event.
5. **Listings:** check each Listing story's status and cancel open houses that won't happen (`37-listing-stories.md` → "Publish and keep it current").
6. **Check-in message:** SI drafts a short, caring note for the client to send; a send to many follows the typed confirmation.
7. **After:** resume in order: remove the notice, review each paused workflow and its waiting contacts (`23-crm-follow-up.md` → "Every form needs a follow-up workflow", the "Turning a paused step on" item), then ads and posts when the client is ready.

## Done when
- The incident is recorded in `../../templates/incident-record.md`.
- The client knows what happened, what SI checked, what was sent to GGMS and what happens next.
- Nothing was deleted, and every change SI made is in the undo log.
