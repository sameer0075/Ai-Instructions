# Approvals, drafts and live saves

These rules are part of `01-rules.md` and apply to every buildout task on a GGMS template site.

## Action cards (each action in one place)
| Action | Who approves | Typed phrase needed when | Before | Check after |
|---|---|---|---|---|
| **Create a draft** | No approval needed to draft; the client reviews it | Never | — | Preview link works |
| **Publish** a draft | The signed-in site admin, for that page by name, after seeing its preview ("Publishing with approval") | More than 10 publishes or status changes in one request (`07-typed-confirmation.md`) | Compliance elements present; no sample text left | The page signed out, phone and computer |
| **Live save** (Site Settings, terms, menus, a published post, Rank Math settings) | The signed-in site admin, for the exact old and new values ("Saves that go live at once") | Turning indexing on or off; changing the cookie consent model; removing or replacing a tracking ID that's collecting data (pasting a first ID needs only the approval); site-wide or whole-type forks | Old values in the undo log (`../../templates/undo-log.md`) | Reload the screen, then the page signed out |
| **CRM change** (form, saved search, workflow, routing rule) | See the CRM actions table in `01-rules.md` → "Who approves", for that exact change ("CRM changes that go live at once") | See the same table: for example routing changes, pausing a form's workflow, a workflow that can catch existing contacts | Old settings recorded; workflows built paused | The form's test (with the client's OK), the search signed out, the rule's Test rules |
| **Send** to many contacts | The CRM account **Owner**: the words, the test and the audience (`24-crm-contacts-and-messaging.md` → "Broadcasts (one message to many)") | Always: `SEND TO <n> CONTACTS` | Consent, unsubscribe, a test send approved | The send's report; nothing to opted-out contacts |
| **Trash or delete** | The site admin (WordPress) or the CRM account Owner (contacts) | More than 10 posts to Trash; permanent deletion of anything (emptying a Trash); deleting contacts | What depends on it; can it be undone | Reload the list and the counts |

The typed phrase never replaces the approval or the prerequisites; it comes after them. Who counts as the approver: `01-rules.md` → "Who approves". After a session's changes, give the client a short plain-language note of what changed and how to undo it (`../../templates/change-summary.md`), alongside the session report.

## Approval and drafts
- New posts (communities, services, team members, reviews and so on) are created as **drafts**. The client reviews them and can approve publishing through SI (see "Publishing with approval") or publish them in WordPress themselves.
- Site Settings and taxonomy terms have no drafts. See "Saves that go live at once".
- **Changing a post that's already published** (for example the sample team members, or adding a saved search to a live profile): an update to a published post is live at once.
  - Treat it as a live save: show the page, each field's current and new value, get approval for that page, record the old values in the undo log (`../../templates/undo-log.md`), save, then check the page signed out.
  - If the client wants to review it first, set it to Draft only with their OK and publish with approval.
  - Elementor page edits over the Elementor MCP save as a draft until published (`elementor/publish-document`), so publish those with approval too.
- Never change a page's published status without the client's approval for that page. Never unpublish or delete without asking.
- **Permanent deletion needs a typed confirmation** (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities"). A yes isn't enough. It can't be undone, but it still gets an undo-log entry: what was deleted (names, IDs, counts; for contacts only the count and CRM contact IDs, never names or other contact details, as in `../../templates/undo-log.md`), a record taken first of what was there, read from the screen or the site (titles, IDs, a saved search's filters, counts; never contact details, and SI never exports contacts), and "can't be undone" in How to undo; plus a session-report line.
  - In WordPress: Delete Permanently, Empty Trash, deleting a taxonomy term (no Trash) or a Rank Math redirect from its trash.
  - In the GGMS CRM: merging contacts (Merge duplicate: first have the client open both records, or the CRM's merge screen, and compare them there; describe the differences by field name only, never copying names, emails, phones or notes into chat; which record and values survive, and whether a merge can be undone, are `Unknown`, so treat it as permanent), deleting a contact, saved search, collection, form, workflow, workflow step, routing rule or distribution group (treat every CRM delete as permanent: whether one can be undone is `Unknown`).
  - Offer the softer route first: pause, deactivate, set to Draft, move to a Trash, or tag (for saved searches: `20-crm-saved-searches.md` → "Don't").
  - Before a Trash is emptied, list what's in it for each post type (a `status=trash` read, `02-connections.md` → Pathways): a cloned site can already hold the template's own trashed items, and emptying removes them too.
- **Sample or the client's?** A published post whose title or address is a template sample (`[…]` in the title, sample addresses such as `community-name-1`, the sample City Clearwater and the pages inside it, the three sample landing pages, "[Sample]" Listing stories) is sample content until the client says it's theirs: ask before rewriting or replacing it. The full list: `30-replace-samples.md` → "Samples and lists of posts".
- **"Build and publish" a page that already exists as a published sample:** don't build a competing page; offer to rewrite the sample as the client's (a live change) or set it to Draft and build a fresh draft; a sample with pages inside it (Clearwater) lists them first (`30-replace-samples.md`, `31-your-areas.md` → "Repurposing a page that has pages inside it").
- **Status changes to a list of posts** (sample team, reviews, vendors to Draft or Trash): show the named list for each post type and get approval (more than 10: a typed confirmation), change only those posts with WordPress admin's Bulk actions (never select-all, never the Rank Math actions in that menu), record each ID and old status, and check signed out. Steps: `30-replace-samples.md` → "Samples and lists of posts". An approved named list isn't a "bulk change" in the SKILL's sense; anything beyond the list is.

## Publishing with approval
SI may publish a draft post or page when the client approves it:
1. Give the client the preview link and a short list of what's on the page (title, address, the main sections filled, listings source).
2. Check it's ready **before** you list it for the client, so you never offer a page that can't pass: no required field empty (for types without `ggms_readiness`, "required" means the fields the `acf/create-…` ability's input marks required), no sample words (`[City Name]`, `[Area]`, `[Business Name]`; on landing pages `[Area]` is a working token, not a sample), and for community pages `ggms_readiness` is ready and Listings check isn't Needs review or Needs setup. On any page with a saved search or search filters (places, builders, features, services), the preview shows homes from the right area. If something's missing, say what and don't publish.
3. Get the client's approval naming that page, or a list of pages they've each seen. "Publish everything" without a list isn't approval: list the drafts and ask.
4. Publish only those, changing nothing else in the same save.
5. Open each page signed out and check it shows, then report the live addresses in the session report (`../../templates/session-report.md`).

**Undo:** to take a page down again, set it back to Draft only with the client's OK, then report its address. Never delete it.

## Saves that go live at once
This is the one list of live saves; `SKILL.md` and the other files point here. These have no drafts: a save is live on the site at once.
- Site Settings screens (Business, Compliance, Website, Home page, including Website → Connections tracking IDs).
- The GGMS IDX → Appearance settings.
- WordPress **Settings → Reading** (the search engine indexing switch, `12-get-found.md`).
- Appearance → Customize → **Additional CSS**: a fork override goes live on Publish. Show it first in the Customizer's live preview, which changes nothing until Publish. Whether it also needs a typed phrase: `40-extending.md` → "When nothing controls it: a fork".
- WordPress menus.
- Taxonomy terms (places, builders, school districts, community features and the other community lists, blog categories).
- The Rank Math settings and redirects "Off-limits even with approval" allows.
- A writer's Users → Profile → Website.
- Elementor **display conditions** (on a fork's copy, and switching the original's off: the one change allowed to an original). Whether switching an original off needs a typed phrase: `40-extending.md` → "When nothing controls it: a fork".
- Services → Service order.
- Structure saves for an approved site-only addition (`40-extending.md` → section 4); recording a fork or addition in Website → Customizations is part of the same approved change.
- Any update to a post that's already published (its title, address, fields or status; see "Changing a post that's already published").

SI's draft-only policy allows these saves on a template site only like this:
1. Open or reload the screen (or read the term) just before you start. Never save from a screen opened earlier: a stale form writes its old values back over newer ones.
2. Show the client the screen and tab (or the term), every field that will change, its current value and its new value.
3. Get the client's approval for that save. Approval covers that save only, not later ones. An advance or blanket approval ("approve everything", "do whatever you think is best", "you don't need to ask me") isn't approval for any live save or publish: thank them, then still show each change and ask.
4. Record the old values before saving, so they can be put back: in the session report (`../../templates/session-report.md`) and as an entry in the site's undo log (`../../templates/undo-log.md`), which keeps them after the session ends.
5. Save once, with:
   - the screen's own Save button in the client's signed-in browser (Site Settings, GGMS IDX → Appearance, Appearance → Menus, Settings → Reading's Save Changes);
   - the Customizer's **Publish** (Additional CSS);
   - the `acf/update-…` / `acf/create-…` ability (terms, published posts);
   - the post's edit screen Update button (published posts, Users → Profile's Update Profile);
   - Elementor's display conditions dialog then Save & Close (display conditions);
   - or the screen's own Save (Service order, ACF structure screens).

   Change only the approved fields.
6. Reload and check that the new values show and nothing else changed. If something else changed, put the old values back and tell the client.
7. **If the session expired or the save was interrupted:** don't send it again blindly. Sign in again (`02-connections.md`), reload the screen and compare it with the recorded old and new values: if the new values are there, the save went through; if the old ones are, ask before saving again.

This exception doesn't cover deleting anything or any item in `01-rules.md` → "Off-limits even with approval". Publishing follows "Publishing with approval" above. Save each screen once with all the changes the client approved for it, not field by field.

**Changing a published post's address makes a redirect by itself:** Rank Math adds a 301. After any change to a published post's slug or Located in, read `rank-math/get-redirections`, report it, and update links in other posts; before launch, offer to move a sample address's 301 to the redirect trash; after launch, keep it. Details: `35-site-migration.md` → "Changing a published post's address makes a redirect by itself".

## CRM changes that go live at once
A saved search edit, a routing rule or distribution group change, a form edit, and turning a workflow or step on or off take effect in the client's CRM at once. Follow the same steps as above, plus:
1. Record the current settings first (the search's filters, the rule's conditions and target, the step's state, enrollments in progress) in the session report and the undo log (`../../templates/undo-log.md`).
2. List what depends on it before changing it: for a saved search, every page that uses it (either ID form) and any listing alert or workflow step that uses it (`20-crm-saved-searches.md` → "Where a search is used"); for a form, its pages and workflow.
3. Change one item per approved save; reload and check; then check one dependent page signed out.
4. Put it back the same way if anything else changed.

Routing changes need the CRM Owner. New routing rules start paused (`22-crm-lead-routing.md`).
