# Undo log

One file per client site, kept in the client's AI project files next to the profile and session reports (agree where on the first session). Session reports say what happened in one session; this file keeps the "before" state of every change SI made on the site or in the CRM, so any of them can be put back later, even months on.

Never put passwords, tokens, API keys, contact details or form answers in it.

## What gets an entry
Every change SI makes that is live or could need putting back: Site Settings and GGMS IDX → Appearance saves, taxonomy terms, edits to published posts, publishing or unpublishing, Additional CSS, display conditions, menus, Rank Math changes, design forks, site-only additions, and CRM changes (saved searches, forms, workflows, routing). New drafts don't need one: deleting or ignoring the draft undoes them.

## What to save (only what changed, never whole pages)
| Change | "Before" to save |
|---|---|
| A field, setting or term | Screen → tab (or term), field label, the old value in full |
| A published post | Post ID, address, each changed field's old value in full; old status |
| Additional CSS (a fork override) | The exact CSS block added, between its start and end comment lines |
| A fork by copy | The original's name and ID, and both templates' display conditions before the change. The original stays on the site unchanged |
| An Elementor edit over MCP | Document ID and the `undo_revision_id` the change returned (restore it with `elementor/manage-revisions`). Also save the changed text, because WordPress may prune old revisions |
| A CRM change | The item's name and ID, and the settings before (filters, conditions, target, step state). For contacts (a tag, merge or deletion): the count and the CRM contact IDs, never names or other contact details |

## Entries (newest first)
| ID | Date | What and where | Before | After | Approved by | How to undo | Status |
|---|---|---|---|---|---|---|---|
| U1 | <date> | <screen → field, post, CSS block or CRM item> | <old value or snapshot> | <new value> | <admin> | <steps> | Live |

- IDs run U1, U2, U3 and never repeat. A change spanning several fields is one entry.
- A design fork or site-only addition also gets its line in Site Settings → Website → Customizations, ending `· undo U<n>`, so anyone reading the site can find the snapshot here.
- **Before an undo**, read the current value and compare it with the entry's After. If they differ, someone changed it since: show the client the current, After and Before values and ask which to keep; never overwrite newer work. An undo is a live change with the same approval as the original.
- After an undo, set Status to `Undone <date>` and add a new entry for the undo itself. Never delete an entry.

## Keeping it small
Keep the entries from the last 12 months, or the newest 200 if that's more. Move older ones to `undo-log-archive.md` rather than deleting them. Never archive an entry whose Customizations line is still on the site.
