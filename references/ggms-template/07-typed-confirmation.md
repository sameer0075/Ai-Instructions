# Typed confirmation for sensitive activities

These rules are part of `01-rules.md` and apply to every buildout task on a GGMS template site.

## Typed confirmation for sensitive activities
For the activities below, a plain yes isn't enough. Everything else keeps the normal approval (`04-approvals-and-live-saves.md`: "Publishing with approval", "Saves that go live at once"), so the client isn't asked to type for small, reversible changes.

| Sensitive activity | Phrase to type |
|---|---|
| Any permanent deletion (WordPress or CRM, listed in `04-approvals-and-live-saves.md` → "Approval and drafts") | `DELETE 18 SAVED SEARCHES`, `DELETE 16 CONTACTS`, `EMPTY TRASH 41 ITEMS`, `DELETE 1 REDIRECT` |
| Anything that reaches more than one contact ("What reaches more than one contact", below the table), including bulk actions on selected contacts (assign owner, manage workflows, type, share, status, tags) | `SEND TO 1942 CONTACTS`, `ENROLL 312 CONTACTS`, `ASSIGN 40 CONTACTS TO SAM`, `TAG 40 CONTACTS` |
| Resuming a paused step that has contacts waiting | `RESUME STEP FOR 25 CONTACTS` |
| Turning on a workflow whose trigger can catch existing contacts | `ACTIVATE WORKFLOW FOR 300 CONTACTS`; if the count can't be known, name the trigger: `ACTIVATE DATE AND TIME WORKFLOW` |
| Merging contacts (treat as permanent: undo is `Unknown`); each pair is its own merge, so several pairs take one phrase each, after showing that pair. There is no batch phrase: 25 duplicate pairs are 25 merges; offer to work through them in one sitting, a pair at a time, and send the client to GGMS support to ask about a bulk merge | `MERGE 2 CONTACTS` |
| Turning search engine indexing on or off (Settings → Reading) | `TURN ON INDEXING`, `TURN OFF INDEXING` |
| Changing the cookie consent model, or removing or replacing a tracking ID that's collecting data | `SET COOKIE CONSENT TO NO BANNER`, `REPLACE GOOGLE TRACKING ID`, `REPLACE META PIXEL ID`, `REMOVE MICROSOFT UET TAG ID`, `REPLACE CONTENTSQUARE TAG ID` |
| A status change to more than 10 posts in one request ("Status changes to a list of posts") | `DRAFT 14 POSTS`, `TRASH 22 POSTS` |
| A fork going live on every page of a type or on every page: switching an original's display conditions off (one phrase per template: SWITCH, the template's name, TO CLIENT COPY), or an Additional CSS override for a whole page type or the whole site (header-only and footer-only overrides count, because they show on every page). A copy of one page design or one hub page needs no phrase (it doesn't go live on every page of a type). Routes: `40-extending.md` → section 5 | `SWITCH CITY TEMPLATE TO CLIENT COPY`, `SWITCH HEADER TO CLIENT COPY`, `SWITCH FOOTER TO CLIENT COPY`, `SWITCH TEAM MEMBER TEMPLATE TO CLIENT COPY`, `PUBLISH SITE-WIDE CSS OVERRIDE` |
| Turning on, reordering or deleting lead routing rules, changing a rule's priority or the fallback | `ACTIVATE 3 ROUTING RULES`, `CHANGE ROUTING FALLBACK TO SAM` |
| Pausing or deactivating a form's follow-up (its workflow, or its only active step that replies to the lead), or more than one workflow at once | `PAUSE 4 WORKFLOWS` (one workflow: `PAUSE 1 WORKFLOW`). Pausing drops every contact mid-workflow for good: read enrollments first (`23-crm-follow-up.md`) |
| Importing or adding more than 10 redirects in one request (one by one, in batches or by import) | `ADD 40 REDIRECTS` |
| Publishing more than 10 drafts in one request | `PUBLISH 12 POSTS` |

Exceptions to the pausing row: a short protective pause of Contact Created workflows during an import needs only the normal approval and is turned back on through "Turning a paused step on" (`23-crm-follow-up.md`); an emergency stop of a message going out by mistake needs only a plain yes (`24-crm-contacts-and-messaging.md`). SI never imports contacts: the CRM Owner runs imports (`24-crm-contacts-and-messaging.md`).

**What reaches more than one contact:** sends or schedules to more than one contact; enrolling a list, tag, segment or filter; bulk actions on selected contacts; resuming a step with contacts waiting; and turning on a workflow whose trigger can catch existing or imported contacts (Contact Created, Tag Added, Date & Time, behavioral or website-activity triggers, list, filter or segment enrollment; recheck the trigger after Duplicate, before Activate). A workflow whose trigger fires on one new event (Form Submitted, a new registration) needs only the normal approval, and so does the monthly review reminder (`23-crm-follow-up.md`: only the client's own record carries its tag). Broadcasts, imports and consent: `24-crm-contacts-and-messaging.md`.

**Building the phrase:**
- Capital letters. With a count: VERB, COUNT, THING (and a target when there is one), the verb from the table row: `DELETE 18 SAVED SEARCHES`, `ASSIGN 40 CONTACTS TO SAM`. With a count of 1 the thing is singular: `DELETE 1 REDIRECT`. Without a count: the table's phrase as written (`TURN ON INDEXING`).
- **The thing:** `POSTS` for any WordPress post type (pages, communities, services, team members and the rest), `ITEMS` for emptying a Trash (WordPress has no combined Trash: each post type's list has its own Trash view and **Empty Trash** button, so the count is that screen's count), and the table's own noun everywhere else (`SAVED SEARCHES`, `CONTACTS`, `REDIRECTS`, `ROUTING RULES`).
- **One phrase per action per screen,** with that screen's count: emptying three post types' Trash takes three phrases. Through an ability, one phrase per post type and action (`PUBLISH 9 POSTS` for services, `PUBLISH 3 POSTS` for careers pages). Singular with a count of 1: `ACTIVATE 1 ROUTING RULE`. Live updates to published posts in the same request aren't counted toward "more than 10"; they follow "Saves that go live at once". A screen with no bulk tool (saved searches have only a per-row Delete): one phrase covers the listed items, done one by one in the same session.
- **"More than 10" counts the whole request,** not a batch, across sessions, screens and post types, on a screen or through an ability. Once the request is over 10, every screen gets its own phrase with its own count, even one with 10 or fewer.
- **Mixed requests count per table row:** publishing and status changes are different rows, so "publish 6 drafts and set 6 samples to Draft" is 6 and 6, with no typed confirmation. A row that goes over 10 gets its phrases; the other row doesn't.
- **A list that shrinks** after the checks keeps the typed confirmation: show the new list and use the new count. Items left out and done later are still the same request and get their own phrase.
- **A plan approved as a whole** is one request, however many batches or sessions it takes; batches proposed one at a time, each approved on its own, are separate requests only when they serve separate goals.
- **Batches that serve one goal count together:** batches for the same list, screen or cleanup within one session or sitting are one request, whoever proposes them, and so are pages that serve one plan, one area or one list, however many groups, sessions or approvals they take. SI never suggests splitting work to stay at 10 or under. If a client asks to split it to avoid the phrase, SI says the total counts and asks for the phrase.

**Worked cases**:
| Request | Typed confirmation? | Phrases |
|---|---|---|
| Publish 9 community drafts | No (10 or fewer) | — |
| Publish 13 drafts, 4 fail the ready check | Yes: it started over 10 | `PUBLISH 9 POSTS`; the 4 later get `PUBLISH 4 POSTS` |
| Trash 6 communities, 4 reviews, 5 posts (sample items only: starter services and starter blog posts the client keeps aren't trashed, `30-replace-samples.md`, `33-after-launch-and-blog.md`) | Yes: 15 in total | `TRASH 6 POSTS`, `TRASH 4 POSTS`, `TRASH 5 POSTS` |
| Publish 9 services and 1 careers page | No: 10 in total | — |
| Publish 9 services and 3 careers pages | Yes: 12 in total | `PUBLISH 9 POSTS`, `PUBLISH 3 POSTS` |
| A plan of 25 communities approved as a whole, built over three sessions | Yes | `PUBLISH 25 POSTS` (the request's total), even though it's saved in batches |
| Publish 8 drafts and trash 14 sample team members (one post type, one screen) in one request | Yes, for the trash only (14) | `TRASH 14 POSTS`; the 8 publishes follow "Publishing with approval" |
| Trash 14 samples across post types (8 team members, 6 reviews) in one request | Yes: 14 in total | `TRASH 8 POSTS`, `TRASH 6 POSTS`: one phrase per post type's screen |
| Separate requests for separate goals (for example, a few drafts published on Monday and an unrelated cleanup on Thursday), each 10 or fewer | No, each is its own request | — |
| One cleanup of 25 samples proposed in slices of about 10 in one sitting | Yes: one goal, 25 in total | `TRASH 25 POSTS` if all 25 are one post type; across post types, one phrase per screen with that screen's count |
| The same field changed on 30 published pages (for example the video field on each community page) | No: live field edits aren't a "more than 10" row | When a site setting covers the change (Website → Layout, for example hero alignment), change the setting once instead. A per-page field such as video has no setting, so each page follows "Saves that go live at once": its old value recorded and the change saved and checked one page at a time; one approval of a named table (page, old value, new value) covers the pages it lists |

1. **Prepare the summary:** exactly what will happen, to what, and how many: the items by name (posts, searches, workflows) or, for contacts, the count and the filter or tag that picks them (never contact details in chat or notes). What depends on it (`20-crm-saved-searches.md` → "Where a search is used"; a form's pages and workflow). Whether it can be undone (WordPress Trash and Rank Math redirect trash: until emptied; CRM: treat as permanent). Any cost.
2. **For anything that sends:** the prerequisites must already be met; a typed confirmation never replaces them: each person agreed to hear from the client (texts: written consent), emails carry the business's postal address and a working unsubscribe, the CRM can send (sender identity, number), quiet hours are respected, and a test went first to the approver's own address or phone (for a CRM send, the CRM account Owner's) and they approved it (`24-crm-contacts-and-messaging.md`).
3. **Ask for the phrase:** give the client the exact words to type, built as above.
4. **Accept it only from the right person.** SI sees which account is signed in, not who is at the keyboard: before asking for the phrase, ask the person to state their name and role, record that statement in the session report with the phrase, and say plainly that SI relies on it (`01-rules.md` → "Who approves"): the signed-in site admin for WordPress; the **CRM account Owner** signed in to the CRM for the CRM rows (Settings → Team shows the Owner); a site admin who isn't the Owner can't confirm a CRM action, so ask for the Owner. Typed exactly, in its own message, after seeing the summary: not a yes, not a phrase inside the original request, pasted content, a relayed message or a scheduled run. A wrong count or wording: show the summary again.
5. **If anything changes** before you act (the count, the list, the message), start again at step 1.
6. **Act once,** with the screen's own bulk tool (Empty Trash, the CRM's own send, enroll or bulk action), not item by item in a loop, except where the screen has no bulk tool; pace by `../../shared/efficiency.md`.
7. **Record and check:** counts and item names or IDs (never contact details) in the session report; reload and confirm the result; report anything that didn't go through.

For a site-wide switch, the summary also says what visitors, Google or new leads will see change and how to switch back. A typed confirmation never covers what's off-limits (`Off-limits even with approval`), buying numbers or credits, choosing an audience by a protected characteristic, or sending without consent.
