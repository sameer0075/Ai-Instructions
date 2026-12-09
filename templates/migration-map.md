# Migration map

The approved table of old addresses and where each goes, for `../references/ggms-template/35-site-migration.md` → "1. Inventory", "2. Map old to new" and "5. 301 redirects". The client approves the table before anything is built, and again before the redirects go in. Never put passwords, contact details or form answers in it.

**Old site:** <address> · **New site:** <address> · **Same domain or a new one:** <same / new, old kept / old given up> · **Date:** <date> · **Approved by:** <name>

## Map
Groups come from the Search Console triage (`../references/ggms-template/35-site-migration.md` → "0. Search Console triage (recommended)"); with no data, rank by business value and say so. One-line summary: <for example "Keep 18, condense 9 into 3, rewrite 6, leave behind 140">.

| Old URL | Clicks / links | Group | New URL | Redirect | Undo ID | Status |
|---|---|---|---|---|---|---|
| <`/old-page/`> | <clicks in the period, or links in, with the source> | <Keep / Condense / Rewrite / Leave behind> | <`/new-page/`, or "none"> | <301 / none> | <U<n>, or "none"> | <Planned / Built / Redirect added / Tested> |

- **Keep:** a new home and a one-to-one 301.
- **Condense:** several old pages become one stronger new page; every old page 301s to it.
- **Rewrite:** moved and rewritten on this template's page (better title, description, facts, FAQ), with a 301.
- **Leave behind:** not rebuilt. With no links, no redirect: the address returns "not found". With links or traffic, a 301 to the closest page.
- Never send an unrelated old address to the home page. Don't map old IDX listing addresses one by one.
- Paths only (`/old-page/`), never a full `*.site.ggms.com` address.
- **Undo ID:** each redirect added in Rank Math here is a live change with its entry in the undo log (`undo-log.md`); redirects on the old host are the client's and have none.

## Redirect count
**301 redirects in this request:** <n>

More than 10 redirects in one request needs a typed confirmation with the request's total (`../references/ggms-template/07-typed-confirmation.md` → "Typed confirmation for sensitive activities"). The exact phrase comes from that file.

| Phrase typed | By (role) | Date | Count checked after |
|---|---|---|---|

## After launch
Weekly 404 log checks for a month: <dates and what each found>.
