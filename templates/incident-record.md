# Incident record

One record per incident: a message sent by mistake, spam leads, a site that may be hacked, a storm or emergency pause, or an outage. Use it with `../references/ggms-template/38-incidents-and-requests.md` and `../references/ggms-template/08-when-things-go-wrong.md`. Read first and write nothing until the cause is clear. Addresses, times and counts only: never a person's name, email, phone, form answers or message content in this file or in chat.

**Site:** <address> · **Record started:** <date and time> · **Recorded by:** SI for <site admin's name>

## Type
<a message sent by mistake / spam leads / possible hack / storm or emergency pause / site down or slow / listings search broken / CRM outage>

## First seen
- **When:** <date and time first seen, and by whom (role only)>
- **Where:** <page addresses, form names or workflow names>
- **What it shows, and what it should show:** <in general terms>
- **Recent changes:** <from the undo log, the session reports and the client: "did anything change today?" / none found>
- **A possible hack:** <what was seen: pages or posts nobody wrote, links to unrelated sites, visitors sent elsewhere, new admin users, a security warning> (`../references/ggms-template/38-incidents-and-requests.md` → "A site that may be hacked")

## Only me or everyone
- **Signed out on SI's side:** <what it showed>
- **The client on another device or network (a phone on mobile data):** <what it showed>
- **Result:** <only me / everyone / not checked yet>
- Forms and listings failing together on every page usually means the CRM is down: nothing on the site needs changing (`../references/ggms-template/27-site-and-crm-map.md` → "Before trusting the CRM").

## Writes stopped
- **All writes stopped:** <yes / no>. For a possible hack, yes, at once: no clean-up, deleting, unpublishing or "fixing" (`../references/ggms-template/08-when-things-go-wrong.md` → "Security").
- **Stopped at:** <date and time>

## What was paused
| Item (workflow, step, scheduled broadcast, ad, post) | Paused by (SI with approval, or the client) | Approved by (name and role, as stated) | Approval (plain yes for an emergency stop, or the typed phrase) | Paused at | Resume order |
|---|---|---|---|---|---|
| | | | | | |

- An emergency stop of a message going out by mistake needs only a plain yes from the signed-in admin or the CRM account Owner (`../references/ggms-template/24-crm-contacts-and-messaging.md` → "A message that went out by mistake").
- Pausing a form's follow-up otherwise needs the Owner's typed phrase (`PAUSE 1 WORKFLOW`), and pausing a whole workflow drops every contact in the middle of it for good (`../references/ggms-template/07-typed-confirmation.md` → "Typed confirmation for sensitive activities").
- The client pauses ads and posts; SI never changes ad accounts.
- **Storm resume order:** remove the site notice, review each paused workflow and its waiting contacts, then ads and posts when the client is ready (`../references/ggms-template/38-incidents-and-requests.md` → "Storms and emergencies").

## Counts reached
Counts only, each with the time it was read.
| Measure | Count | Read at |
|---|---|---|
| Contacts the message reached | | |
| Unsubscribes, replies, spam complaints (over the next day) | | |
| Spam contacts tagged `spam` (more than one: the Owner's typed phrase, for example `TAG <n> CONTACTS`) | | |
| Spam contacts per week (to send GGMS) | | |

## GGMS request
- **Sent by:** the client, from SI's draft (`ggms-request.md`), to GGMS support by email or live chat (`../references/ggms-template/80-ggms-resources.md`).
- **Date and time sent:** <date and time>
- **Ticket or request reference:** <as GGMS gave it / none yet>
- **Included:** the page address, the time it started, "only me or everyone", the browser and device, a screenshot, steps to see it and any recent change.
- **Reply expected:** <as GGMS stated / `Unknown`>

## Nothing deleted
- [ ] No contacts, posts, pages, users or files were deleted. Deleting contacts is the CRM account Owner's typed confirmation, and the Owner decides.
- [ ] No plugin, captcha or form plugin was added, and no caches were cleared site-wide.
- [ ] No IDX settings were changed, and no heavy reads were retried to "test" it (`../references/ggms-template/50-server-load.md`).
- [ ] The undo log and session reports are as they were.
- [ ] Every change SI made is in the undo log: <undo log IDs, or "none">.
- [ ] No password was asked for, seen or typed; the client changes their own passwords.

## When work resumes
- **Resumes when:** <the condition, for example "GGMS says the site is clean", "GGMS says the CRM is back", "the storm has passed and the client is ready">
- **Who says so:** <GGMS support / the client (name and role, as stated)>
- **Resumed on:** <date and time>
- **Turned back on:** <each paused item, in the resume order above, with its approval: resuming a step with contacts waiting needs the typed phrase, `RESUME STEP FOR <n> CONTACTS`>

## Told to the client
<what happened, what SI checked, what was sent to GGMS and what happens next>
