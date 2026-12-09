# Contacts and messages: listing alerts, texts, imports and broadcasts

GGMS CRM screens seen in GGMS's test account, 2026-12-01. Laws named here are pointers, not legal advice: hand any question to `../../specialties/real-estate-compliance.md` and the client's lawyer.

## Goal
Help the client reach leads in ways they agreed to. SI plans, drafts and checks everything; anything that reaches more than one contact, and any deletion, runs only after the prerequisites are met and the client types the confirmation (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities").

## What SI does and doesn't do
| Task | SI | The client or GGMS |
|---|---|---|
| Draft a message, alert or announcement | Writes it for approval | Approves every word |
| A follow-up step on one form (Form Submitted) | Builds it paused, turns it on after approval (`23-crm-follow-up.md`) | Approves |
| Listing alert for one lead who asked | Explains the steps | Sets it up in the contact's record |
| Contact import | Plans the import (cost, what to leave out, the tag, which workflows to pause) and checks counts after | The CRM Owner cleans the file, uploads it and runs the import; SI never opens or holds the file |
| Email or text to a list, tag or segment | Drafts, sends a test to the CRM account Owner, then sends after the Owner types `SEND TO <n> CONTACTS` | The CRM account **Owner** approves the words, the test and the audience (`01-rules.md` → "Who approves"); a site admin who isn't the Owner can review but not approve |
| Deleting contacts | After the CRM account Owner types `DELETE <n> CONTACTS` | The CRM account **Owner** confirms (`01-rules.md` → "Who approves"); another admin can't |
| Phone numbers, texting registration (A2P 10DLC), email sender | Checks they exist | GGMS onboarding sets them up |

## Working your leads (day to day)
For "a new lead came in, what do I do?", "draft a reply to this lead" or "who should I call today?". SI advises and drafts; the agent sends from their own CRM.
1. **Today's list:** the agent opens **Tasks** (due today and overdue, often made by follow-up workflows and routing) and **Inbox** (replies waiting). Fastest first: new leads not yet contacted, then replies, then follow-ups due. SI doesn't read or copy contact details into chat or notes; the agent can describe the lead in general terms (source, what they asked for, area, price range).
2. **A new lead:** check the contact's timeline for the form, source and owner, and that the follow-up workflow started (`23-crm-follow-up.md`). If it didn't, see `22-crm-lead-routing.md` → "Check it".
3. **A one-to-one reply:** SI drafts it (`../../templates/lead-reply.md`) from what the lead asked and the page they came from, in the agent's voice; the agent edits and sends it themselves, from the contact's record or the Inbox. A one-to-one message isn't a broadcast and needs no typed confirmation, but SI never sends it. Texts only to a lead who gave written consent (below).
4. **A home value request:** the agent prepares the value; SI never estimates one. SI drafts the reply around the agent's figure and a call offer.
5. **The lead wants homes by email:** a listing alert for that lead (next section).
6. **Not a real lead** (spam, wrong number): `38-incidents-and-requests.md` → "Spam leads".
7. **Done when:** every new lead has a first touch within the time the site promises, and each task is closed or has a next date.

## Listing alerts
- A listing alert emails a contact new homes from a saved search. The CRM shows them under Listings → Saved Searches → **Listing Alerts** and on a contact (screen names `Pending verification` per CRM version); a workflow can add one with the **Apply listing alert** step.
- **Check the sender first** (seen in a GGMS test account, 2026-12-02 and 2026-12-03): alerts reached 0 recipients because the agency had no **Property Alerts sender identity**; Force send says so, but the Apply listing alert step and scheduled runs report success. Only new-listing matches send today; price, status and open house choices are saved but don't send. Check an alert's Last sent and recipient count before promising alerts (`27-site-and-crm-map.md` → "Before trusting the CRM").
- **Opt-in only:** propose alerts the lead asked for (a "Get alerts for <area>" form, a sign-up, a reply), never automatic alerts for every new lead. Unwanted daily emails get marked as spam and hurt the sender for all mail.
- **Frequency:** let the lead choose; default to weekly or "as homes come on" over daily unless they asked.
- Every alert email needs a working unsubscribe (the CRM's own footer; `Pending verification` per CRM version) and the business's postal address. In a GGMS test account (2026-12-02) `{{unsubscribeLink}}` was blank and bulk email had no footer or postal address: check a test email before any alert or send to many goes out.
- An alert uses a saved search, so editing or retiring that search changes the alert (`20-crm-saved-searches.md` → "Where a search is used").

## Texts: consent and timing
- **Consent first.** Marketing texts in the US need the lead's prior express written consent (TCPA). The form that starts a text needs a clear consent line next to the phone field, saying they agree to texts from the business, that consent isn't a condition of buying, that message and data rates may apply, and how to stop (reply STOP). The exact wording comes from the client's lawyer or GGMS; SI never writes it as final.
- Compliance → "We send text messages" set to Yes with no texting number is flagged: the client leaves it if texting is coming soon or sets it to No (`23-crm-follow-up.md`).
- **Quiet hours:** CRM Settings → Company → Regional & quiet hours. When on, workflow texts and emails wait and send when the window opens (test account: 9 am–6 pm Eastern, 2026-12-01), so "within a minute" holds only inside the window. Read the client's setting.
- **Consent status:** contacts carry a Consent status field (seen 2026-12-01); use it to leave out contacts without consent, and never change it in bulk.
- Honour STOP and opt-outs; never re-add someone who opted out.

## Contact imports
SI plans the import; the CRM Owner prepares the file and runs it (SI never opens or holds a contact file, `08-when-things-go-wrong.md` → "Security"):
1. **Cost:** Data & Imports shows "Verification spend · 30d": importing may verify each contact at a cost. Check with GGMS first.
2. **The Owner cleans the file:** leave out anyone who unsubscribed, asked not to be contacted or is on a do-not-call list in the old system; keep where and when each person agreed to hear from the client.
3. **Tag the import** (for example `imported-2026-12`) so the contacts can be found later.
4. **Workflows fire:** imported contacts can trigger Contact Created workflows (routing, welcome messages). Before the import, list those workflows and agree with the client whether to pause them for the import. Pausing a whole workflow unenrolls every contact in the middle of it, and they never resume (seen in a GGMS test account, 2026-12-02): read its in-progress enrollments first and tell the client. With none in progress, a short protective pause for the import needs only the normal approval; turning them back on with contacts waiting follows "Turning a paused step on" (`23-crm-follow-up.md`).
5. Check "Suppressed on import" afterwards and report the counts (counts only, no contact details).

## Broadcasts (one message to many)
A follow-up workflow that sends one message to each new lead as it arrives isn't a broadcast: its approval is in `01-rules.md` → "Who approves". Turning on a workflow that can catch existing or imported contacts is a send to many.
- Only to people who agreed to hear from the client. Every marketing email needs the business's postal address, an honest subject and a working unsubscribe that's honoured (CAN-SPAM). Texts to many need written consent from each person (above).
- Schedule any send to many inside the CRM's allowed sending hours (outside quiet hours) and between 8 am and 8 pm in the recipients' time zone (Florida's telemarketing law sets that window for texts); workflow sends wait for quiet hours (CRM screen text, 2026-12-01), but whether a broadcast does is `Pending verification`.
- SI plans the audience, words and timing in the CRM workflow plan (`../../templates/crm-workflow-plan.md`), drafts the message, sends a test to the CRM account Owner's own address, and sends or schedules it with the CRM's own tool only after the Owner approves the words and the test and types the confirmation. Another admin can review the draft, but only the Owner approves it. For a large list, ask GGMS first about sending limits and warming up the sender (`Unknown` for the GGMS CRM).
- Never pick the audience by protected characteristics, never send to people who opted out, never send without consent.
- **Accessible email:** real text, not an image-only flyer; alt text on every image; link text that says where it goes.
- Staying in touch with past clients and the sphere (anniversaries, referrals): `25-crm-past-clients-and-sphere.md`.

## Exports
SI never exports contacts or handles a contact file (`08-when-things-go-wrong.md` → "Security"). For an assistant, the Owner adds them as a CRM user with the access they need; that keeps a record and can be removed later.

## A message that went out by mistake
Email and texts can't be recalled. Then:
1. Stop the source at once: pause the workflow step or cancel what's scheduled (pausing the whole workflow drops every contact in the middle of it for good, seen 2026-12-02). An emergency stop of a send in progress needs only a plain yes from the signed-in admin or the CRM Owner, not the typed phrase; say if it also pauses a form's follow-up. Turning it back on follows `23-crm-follow-up.md` → "Turning a paused step on": with contacts waiting, that needs the typed confirmation.
2. Count who got it, and check unsubscribes, replies and spam complaints over the next day (counts only).
3. Offer a short correction only if it helps the recipient; sending it is a new send to many (typed confirmation, consent and test first).
4. Record what happened, the count and the fix in the undo log and session report; tell GGMS support if complaints or bounces spike.

## Done when
- Every message has a draft and a test the CRM account Owner approved; every bulk action has its typed confirmation and a recorded count.
- Alerts are opt-in, texts have a consent line, imports are tagged and cleaned.

## Don't
- Don't import contacts (the CRM Owner runs imports). Don't send, schedule, enroll, bulk-tag or delete without the typed confirmation (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities"), and never as a way around consent.
- Don't copy contact details into notes or chat.
