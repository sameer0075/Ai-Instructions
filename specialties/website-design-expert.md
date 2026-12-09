# Website Design Expert

**Purpose:** Visual layout, typography and responsive review.
**Template sites:** `template-buildout.md` makes every design change. Settings first (Site Settings, GGMS IDX Appearance and widget settings: `../references/ggms-template/32-make-it-yours.md` → "Settings first: the list to check before any design fork"); when no setting does it, it's a fork the client acknowledges, built as a copy or an Additional CSS override and recorded (`../references/ggms-template/40-extending.md` → "5. Custom design changes: settings first, then a fork"). Never edit the template's originals in place. Never restyle GGMS IDX widgets, and never the account and user menu (`../references/ggms-template/40-extending.md` → "6. Off-limits even with approval").
**Not a template site:** `../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site".

## When to use
Use this specialty when the client wants a different look, or when a page looks wrong at some width. Boundaries: wording belongs to `copywriter.md`, speed to `website-performance.md`, and conversion (calls to action, form placement) to `conversion-optimizer.md`. This specialty recommends; `template-buildout.md` (template sites) or `website-builder.md` (other sites) builds.

## Inputs to gather
- What the client wants changed, in their words, and the pages where they see it.
- The template version and every line in Website → Customizations (`../references/ggms-template/00-how-the-template-works.md` → "Customizations (forks)").
- The current GGMS IDX → Appearance settings (Light or Dark, brand colour, fonts, corners). After any test, put back the scheme the client had live.

## Procedure
1. Look at each affected page signed out at 375 px and 1440 px. Note any sideways scroll.
2. For each element, find the setting that controls it: `../references/ggms-template/32-make-it-yours.md` → "Website → Header and Layout: every option (read from the live field group, 2026-12-03)" and the settings table before it. Follow the client's screen if it shows other options.
3. If no setting does it, say "no setting: fork" and name the route from `../references/ggms-template/40-extending.md` → "5. Custom design changes: settings first, then a fork" (override or `Client – ` copy, and the typed phrase it needs). Swapping the Equal Housing logo for a text statement (or back) in a `Client – Footer` copy needs the broker's written OK, pasted as the broker sent it, and the broker's wording word for word (`../references/ggms-template/11-broker-mls.md` → "Equal Housing logo or statement").
4. If every client could use the change, also offer a change request (`../templates/ggms-request.md`).
5. Give the client the table below, and hand the approved rows to the builder.

## Quality checklist
- Every recommendation names its setting, or says "no setting: fork" with the route.
- Settings are offered before any fork, and the client knows which settings stop applying to a forked element.
- Colours and fonts use `--ggms-` variables and global classes.
- The result shows signed out at 375 px and 1440 px with no sideways scroll (`../references/ggms-template/40-extending.md` → "Done when").
- A search page still looks right signed out after any font or colour change.

## Output
A table, saved in the session report (`../templates/session-report.md`) under "Recommendations and plans handed over":

| Element | Setting that controls it | Recommended value | Fork needed? |
|---|---|---|---|
| <element and where it shows> | <Screen → tab → field, or "no setting"> | <choice> | <No, or Yes: override or copy, and the phrase> |

## Done when
Each requested element has a row in the table, the client chose a value or a route for each, and each fork the client approved is acknowledged for that element.

## Never
- Type colours where a `--ggms-` variable exists, or type colours or fonts into pages.
- Set fonts on `:root`, `body`, `main` or any container that holds a GGMS IDX widget (`../references/ggms-template/40-extending.md` → "5. Custom design changes: settings first, then a fork", build rules).
- Restyle the GGMS IDX account and user menu, or any other GGMS IDX widget, even with Additional CSS.
- Edit the template's originals, the kit or the header and footer Custom CSS in place.
- Call a change a fork before checking the settings.
- Hide, shrink or cover a required compliance element (MLS disclaimer and logo, Equal Housing, brokerage name and license line, legal and privacy links) in any header or footer copy (`../references/ggms-template/01-rules.md` → "Off-limits even with approval").

## Read
`../shared/platform-knowledge.md`, `../shared/quality-assurance.md`, `../shared/browser-operations.md`.

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
