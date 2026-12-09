# Extending a template site: new content, new types, site-only additions

Verified on the GGMS template, 2026-11-30, template v1.57.1. Clients may make site-only additions, and have full control of their design, through settings first and then acknowledged forks, following this file.

## Why this needs care
Every client site is a clone of one template. The template's post types, taxonomies, field groups, Elementor templates, components, global classes and variables, and kit, header and footer Custom CSS are **shared**: GGMS update recipes find them by name and fingerprint and change them in place. Change one on a client site and the next update either fails on that site or overwrites the client's change. Site-only additions are safe only because they sit **next to** the shared parts, under their own names, and never edit them.

## 1. First, check what already exists
Most requests are already covered. Before building anything, show the client the existing route:
| The client wants | Use |
|---|---|
| A page for an area, neighborhood, building, ZIP code or group of areas ("golf communities") | A community page (Community type: City, Neighborhood, Subdivision, Building, ZIP code, County or Collection) |
| A page for a park, beach, hospital, employer or landmark people search "homes near" | A place (Communities → Places) |
| A page for a service, specialty or niche ("luxury", "55+", "relocation") | A service (Services) |
| A page for an ad, mailer, open house or campaign | A landing page (`/lp/…`). For an open house at the client's own listing that has a listing story, add it on the story's **Open houses** tab instead (`37-listing-stories.md`); use a landing page when the open house needs its own ad page, sign-in form or campaign link, and link the story from it |
| An open houses section (list, pages, map) | Open houses are **MLS data**: GGMS IDX listing records carry an `openHouse` attribute (empty on every listing seen on the template's feed, 2026-11), and whether GGMS IDX can search or show open houses is `Unknown`. Propose a **change request** to GGMS first, since the MLS could fill it. Meanwhile, one landing page per open house of the client's own listings. A hand-typed section goes stale and can contradict the MLS: only as a site-only addition the client accepts that for. Other brokers' open houses: only as the MLS and state rules allow (`11-broker-mls.md`, `../../specialties/real-estate-compliance.md`) |
| A downloadable guide or checklist | A guide (Guides) |
| Market statistics | A market report |
| A job opening | An open position (Careers) |
| A builder, school district or community feature page | Those taxonomies' terms (fields on each term) |
| An event, announcement or news | A blog post in a category |
| A form of any kind (sign-up, questionnaire, open house, referral) | A GGMS CRM form placed with the GGMS CRM Form widget, with a follow-up workflow: `21-crm-forms.md` → "When someone asks for a new form". Never Elementor's Form widget, a form plugin or custom HTML, even as a site-only addition |
| A one-off page (for example "Sell your condo in 2027") | A new page built from an existing page's layout, or a blog post |
| A section turned on or off, reworded, reordered | A setting: Site Settings → Website, Home page and Layout have many |

Only when none of these fits, go on.

## 2. What the client can add without any extension rules
Content inside the existing structure, with the normal draft and approval rules (`01-rules.md`): posts of every existing type; terms in existing taxonomies (places, builders, school districts, features, lists, vendor categories, team positions); menu items; landing pages; tracking links (the client saves them: `32-make-it-yours.md`); Site Settings values.

## 3. Choose: change request, site-only addition or fork
| Request | Route |
|---|---|
| Something every client could use (a new kind of page, a field most sites would fill, a better layout) | **Change request** to the template owner: it becomes a template feature that all sites get with updates. Prefer this |
| Something only this client needs (a full events calendar with dates, filters and sign-ups beyond what blog posts in an Events category can do, a niche directory, a data field for their own use) | **Site-only addition** (section 4), if the client wants it now |
| A different look for anything (a page design, a card, the hero, the header, site-wide styles) | **Settings first**; if none does it, an acknowledged **fork** (section 5) |
| A change to the structure (section 6) | **Change request** only |

### Writing a change request
Give the client a short spec to send to the template owner or GGMS, drafted with the GGMS request template (`../../templates/ggms-request.md`): what they want and why; the closest existing feature and why it doesn't fit; the proposed content type or fields (labels, field names, help text, which are required); the page address and what the page shows; how it appears in menus, search and the sitemap; the Checklist row it would need; Fair Housing, RESPA, MLS or privacy notes. Never promise a date or that it will be built.

## 4. Site-only additions: the rules
Allowed (routes: a field group with the WordPress MCP `acf/register-field-group` ability, or ACF → Field Groups; post types and taxonomies in ACF → Post Types and Taxonomies in the browser): a new post type, taxonomy or field group; a new Elementor single, archive or loop template for a **new** post type or taxonomy; a new page and its layout; a new menu. To change a template page's design, see section 5.

**First, ask what it's for.** Before proposing anything, ask what the client wants the feature to do and who uses it. Check whether a blog category or an existing post type already covers it. Then present a short spec for approval: names (`client_…`), a free page address (for example `/events/`, checked against the list below), each field with its help text, and a page design built from the site's classes.

### Names
- Every key and internal name starts with `client_`, never `ggms_`: post type `client_events` (key `post_type_client_events`), taxonomy `client_event_type`, field group key `group_client_…`, field keys `field_client_…`, field names `client_…`. This keeps them clear of every current and future template name.
- Page addresses (the post type's or taxonomy's URL slug) can be plain words, for example `/events/`, but must not clash with the template's addresses: `about`, `account`, `auth`, `blog`, `builders`, `careers`, `category`, `client-stories`, `communities`, `community-features`, `contact`, `go`, `guides`, `homes-near`, `lp`, `market-reports`, `offices`, `property`, `reviews`, `school-districts`, `search`, `services`, `tag`, `team`, `vendors`, `wp-*`, nor any existing page. Check the address is free (opens a 404) before using it.

### Build it like the template does
- **ACF post type or taxonomy:** created in ACF (browser: ACF → Post Types or Taxonomies; there's no ability for it). Turn on **Allow AI access** and write an **AI description**: what it is, its address, how the page is built, what to fill first, and its rules. Show in REST on.
- **Field rows:** the template's script-only group `group_ggms_field_rows` lines up side-by-side fields on the template's screens. Never edit, move or delete it (it's `ggms_` structure), and don't add your new screen to its locations yourself. On a `client_` screen, use full-width fields, or pair half-width fields whose labels and help are about the same length, then check the rows line up on every tab; if they don't, note it in the change request so GGMS can add the screen.
- **Fields:** one field group `group_client_…` per type, located on the client's own post type or taxonomy. Every field has a clear label and help text saying what to type, with an example. Order fields in fill-out order, with tabs or headings every five or so fields. Required only when the page can't work without it. Field group AI access on.
- **Adding fields to a template type** (for example an extra field on team members): a separate group `group_client_…` located on that type. Never add, rename or move fields in a `group_ggms_…` group. Note: the template's shared page designs won't show the new field; it's for the client's own templates, search data or AI use. To show it on a template page, use a fork (a copy) of that page's design (section 5), or a change request if every client could use it.
- **Page design:** a new Elementor template for the client's own post type or taxonomy, built from the site's global classes (`ggms-…`) and variables (`--ggms-…`) so it follows the site's colours, fonts and Light or Dark look. No new colours or fonts typed in. CSS only on that template (Advanced → Custom CSS), using the variables. Reuse existing components (FAQ, page top, closing section) as they are; don't edit them.
- **Maps:** reuse what the template has (the IDX listing map, community map shapes) where it fits. A new map service (Google Maps, Mapbox and similar) needs an API key the client owns and sets up themselves (SI never handles keys), adds a third-party service to the privacy policy and cookie consent, and is a live change: show it first. If none of that is settled, make it a change request (`Unknown`: whether GGMS supplies a map key for site-only additions).
- **FAQs:** any questions and answers use the FAQ component with FAQ schema on, written to the FAQ rules in `01-rules.md`.
- **Search engines:** Rank Math's title pattern and sitemap settings for a new type are site-wide settings SI doesn't change (`01-rules.md` → "Off-limits even with approval"). Give the client the values to set (Rank Math → Titles & Meta and Sitemap Settings → the new type; in the sitemap only if its pages are meant for visitors), or include them in the change request.
- **Menu:** add it to the menu only with the client's approval.

### Approval and record
- Structure saves (post types, taxonomies, field groups, templates) are live at once: follow `04-approvals-and-live-saves.md` → "Saves that go live at once". Show the client the spec first (names, address, fields, page design) and get approval for it. Build templates as drafts and publish with approval.
- Record every addition on the site, in Site Settings → Website → Customizations (`site_customizations`, v1.59.0 and later), one line: `<date> · site-only addition · <name> (client_ key) · <address> · what it's for · approved by <admin> · undo U<n>` (the undo log entry, `../../templates/undo-log.md`, lists what was created so it can be taken out). The site's list is the record GGMS updates and later sessions read; the profile's `buildout.site_additions` mirrors it. Complete a component record (`../../shared/component-documentation.md`).
- Tell the client: GGMS template updates won't change their additions, and a future template feature may make one unnecessary.

## 5. Custom design changes: settings first, then a fork
The client has full control of how their site looks. Site Intelligence's job is to use what the template already controls first, and to make sure the client knows when a change takes an element off the template's path.

### Settings first (in this order)
1. **Site Settings:** Website (Branding, Header, Layout, Page headlines, Bottom of pages, Pages), Home page, Business, Compliance, and the GGMS IDX → Appearance settings (brand colour, Light or Dark, corners, text size). Many look changes are already a setting: header style and menu alignment, page width, section spacing, page tops (style, height, alignment), card layouts for communities, services, steps, reviews and the blog.
2. **The GGMS IDX widget's own settings** for listings, search and account features.
3. **The page or post's own fields** (Essentials or All fields; Rank Math fields for search).
Show the client the setting and its options before offering anything custom. The full list of settings and options: `32-make-it-yours.md` → "Settings first: the list to check before any design fork".

### When nothing controls it: a fork
**Which route at a glance:** this table is the one place that sets each element's route and typed phrase.
| What changes | Route | Typed phrase |
|---|---|---|
| Looks only (colour, size, spacing) on one page or one loop on one page | Override in Additional CSS, scoped to that page or loop | None |
| Looks only, on every page of a type, the header, the footer, or a card style shown on several pages or hubs | Override in Additional CSS | `PUBLISH SITE-WIDE CSS OVERRIDE` |
| A loop item card (community, service, team, review cards) | Override scoped to the loop's own wrapper, or a change request. Not a copy: a copied card means forking every template that shows it | None for one loop on one page; `PUBLISH SITE-WIDE CSS OVERRIDE` when it covers every page that shows the card |
| A single or archive template (team member profile, service page, Community type), even for a restyle such as bigger awards | `Client – ` copy recommended, because it's easy to preview and to switch back; a page-type override offered as the lighter route for a pure restyle (a colour, a size). The client chooses | Copy: `SWITCH <TEMPLATE> TO CLIENT COPY` (for example `SWITCH TEAM MEMBER TEMPLATE TO CLIENT COPY`). Override: `PUBLISH SITE-WIDE CSS OVERRIDE` |
| A page design or a hub page (one page) | `Client – ` copy. A hub page is a WordPress Page, not a Theme Builder template, so it has no display conditions: how its copy takes over the original's address is `Pending verification`; ask GGMS before building one | None |
| Layout or structure of the header or footer (including height with layout; a height or spacing change alone is the looks-only row). When part of the change has a setting, such as a centred logo (Website → Header → Logo position), set that first; the height left over is the looks-only row. Only a layout no setting offers needs the copy | `Client – Header` or `Client – Footer` copy | `SWITCH HEADER TO CLIENT COPY` or `SWITCH FOOTER TO CLIENT COPY` |
| Styling inside a copy, in the same approved fork (a colour on the `Client – Footer` copy) | Global classes or a scoped override | Covered by the switch phrase; a later, separate site-wide override takes `PUBLISH SITE-WIDE CSS OVERRIDE` |

The details and exceptions follow.

**Often missed:** a `Client – Header` copy keeps the hidden value slot with every value span and the `GGMS site scripts` global widget, first in the header, plus the menus and the GGMS IDX account widget. Height together with a layout change needs the copy; height alone is an override. When every client would want the change, also offer a GGMS change request (section 3).

A **fork** is any change to how an element looks or works that Site Settings no longer controls: for example a redesigned community card, a different hero photo treatment, a custom header layout, or new site-wide colours outside the Appearance settings.

**1. Tell the client, then get their acknowledgment.** Before building anything, say in plain words:
- what the element is and where it shows (for example "the community cards on the Communities page and city pages");
- which settings will stop controlling it (for example "Website → Layout → Communities will no longer change these cards");
- that it's now on its own path: GGMS template updates and fixes for that element won't reach it, and SI or GGMS may need to redo it after an update. For a `Client – Header` or `Client – Footer` copy, say instead that it still gets the kit's CSS fixes and the shared scripts, and that only template changes to the header's or footer's own layout won't reach it;
- how to switch back.
If every client could use the change, also offer a **change request** (section 3) as the other route: it becomes a setting or design all sites get, and keeps this site on the template's path. Then ask: "This makes <element> a custom version that Site Settings and template updates won't change. Do you want to go ahead?" Build it only on a clear yes for that element. Ask again for each new element.

**Copy or override**: restyling elements that are already there (colours, fonts, sizes, spacing, borders) is a scoped **override**; changing the structure (adding, removing or reordering elements, a different layout) is a **copy**. When a request mixes both, use a copy and style it with global classes. The table above sets the route and phrase for each element, including the single or archive template exception.

**The fork phrases** are all in `07-typed-confirmation.md` → "Typed confirmation for sensitive activities".

**One acknowledgment per element:** each template is its own element. Forking three Community type templates (City, Neighborhood, ZIP code) needs one message that names all three and their settings, and a yes that covers each one named; each switch then gets its own phrase (`SWITCH CITY TEMPLATE TO CLIENT COPY` and so on).

**2. Build it the safe way for the element.**
| Element | How to fork it |
|---|---|
| A page design, a single or archive template, a hub page | A **copy**: duplicate it in Elementor → Templates (or Pages), name it `Client – <original name>`, change the copy, give it the original's display conditions (or point the page at it), preview signed out, then switch the original's conditions off. Display conditions are live saves (`04-approvals-and-live-saves.md` → "Saves that go live at once": record both templates' conditions first); switching an original's conditions off is the one change allowed to an original. Phrase: the table above. Everything else in it stays unchanged so the client can switch back |
| The number of card columns in a loop grid (for example 3 community cards across instead of 4) | An **override**: the column count is set on each page's loop grid, not on the card, and changing it adds, removes or reorders nothing, so it's looks-only. Scope the CSS to that grid's own wrapper on the pages the client named (never the site-wide `ggms-card` class), set desktop and tablet counts, and keep phones at one column. Never edit the grid's columns in the template original or copy the templates for it. Phrase: as for a loop item card override, the table above |
| A loop item card (community, service, team, review cards) | An **override** scoped to that loop's own wrapper in Additional CSS (never the site-wide `ggms-card` class alone), or a change request. Loop item cards aren't chosen by display conditions: each loop grid (Communities page, Home sections, hubs, type templates) names its card, so a copied card means forking every template that shows it. Phrase: the table above |
| The header, the footer, the hero photo treatment, site-wide styles (colours, fonts, spacing the Appearance settings don't cover) | An **override**: CSS in Appearance → Customize → Additional CSS (the template leaves it empty and GGMS updates never touch it), with one comment line per fork. Phrase: the table above. For a different header or footer layout, copy it instead (next rows). The template original keeps updating underneath, so check the override after each template update. If the change needs structure CSS can't give (new elements in the header), offer a change request |
| **The header's layout** (a logo position or menu arrangement that Website → Header's options don't offer, extra elements, a different height together with a layout change; a height or spacing change alone is an override). Check Website → Header first: it sets menu alignment and logo position (`32-make-it-yours.md`) | A **copy**: the header's Custom CSS now lives in the kit and its scripts are a shared global widget (`GGMS site scripts`, library 31682 on the template), so a copy keeps tracking, consent, settings and the no-jump code updating. Duplicate the header in Elementor → Templates → Theme Builder → Header, name it `Client – Header`, change the copy, and keep: the hidden value slot (`7985790e`) with every value span and the global widget inside it, in the same place (first in the header), the menus, the GGMS IDX account widget, and the brokerage name where the team name shows (`01-rules.md` → "Team advertising"). Never unlink or edit the global widget in the copy. Existing elements keep their IDs so the kit's header rules still reach them. Give it the original's display condition (Entire Site), preview signed out at phone and computer widths and check the tracking still fires (`?ggms_debug=1`, `70-performance.md`), then switch the original's condition off. Phrase: the table above. Style new elements with global classes or a scoped Additional CSS override. Record it in Website → Customizations. Template updates that add a new value span to the header won't reach the copy: after each update, check its recipe for header changes |
| **The footer's layout** (a new column, a different arrangement) | A **copy**: the footer's Custom CSS now lives in the kit, so a copy stays styled and keeps getting template fixes. Duplicate the footer in Elementor → Templates → Theme Builder → Footer, name it `Client – Footer`, change the copy (keep every compliance element: MLS disclaimer and logo (rules in `11-broker-mls.md`), Equal Housing (the logo may become a text statement with the broker's written OK, `01-rules.md`), brokerage and license line, legal and privacy links, and the hidden Listing stories marker `#ggms-ls-any`; leave the phone, email and address widgets as they are, and after the switch check signed out that they still match Business, because whether each is a dynamic value is `Pending verification`; existing elements keep their IDs so the kit's footer rules still reach them), give it the original's display condition (Entire Site), preview signed out at phone and computer widths, then switch the original's condition off. Phrase: the table above. Style new elements with global classes or a scoped Additional CSS override, never the footer copy's own Custom CSS. Record it in Website → Customizations. Like the header copy, it still gets the kit's CSS fixes; only template changes to the footer's own layout won't reach it, so after each update check its recipe for footer layout changes. A new column that every client could use is still worth a change request |
| Content and fields | Not a fork: fill the fields. New fields or types are site-only additions (section 4) |

Build rules for both: use the site's global classes and `--ggms-` variables, no typed-in colours or fonts where a variable exists. A colour the client chose that no setting or variable covers (a red header bar) may be typed in the override, with a comment naming it, after you've offered the closest setting (GGMS IDX → Appearance → brand color: its help text names buttons, selected filters, links, highlight badges and map pins; it doesn't reach the header bar, whose background follows Light or Dark (`--ggms-surface`; checked 2026-12-02)). The same goes for a font none of Appearance's font lists offers: offer the closest listed font first; if the client still wants theirs, set `--ggms-font-heading` and `--ggms-font-body` in the override, with a comment, on the site's own widgets or global classes only (for example Elementor heading and text widgets, `.ggms-text`), never on `:root`, `body`, `main` or any container that holds a GGMS IDX widget: IDX widgets read these variables, and a wrapper passes them down (checked on `/search/` 2026-12-02), so IDX keeps Appearance's font. Preview a search page signed out after the change. A font change for the whole site, IDX included, is Appearance's font lists, a setting. Tell them first that a system font such as Comic Sans isn't installed on most phones (phone visitors see a fallback), and that a web font must be licensed for websites; keep the dynamic fields the original reads, so Site Settings and post fields still fill what they can; keep FAQ schema on; reuse components without editing them.

**Later edits to a live `Client – ` copy**: the copy is a live template, so an edit in Elementor goes live when it's published. Treat it as a live save: note the copy's current revision, show the change, get approval, publish, then preview signed out (and check tracking with `?ggms_debug=1` for a header copy). No new typed phrase is needed unless the edit changes display conditions or makes the copy apply to more pages. Add a line to its Customizations entry and an undo-log entry.

**3. Record it** on the site: Site Settings → Website → Customizations (`site_customizations`), one line per fork:
`<date> · <element> · copy "<Client – name>" or Additional CSS · settings that no longer apply · approved by <admin> · switch back: <how> · undo U<n>`.
The `undo U<n>` entry in the client's undo log (`../../templates/undo-log.md`) holds the snapshot: the exact CSS block for an override; the original's name, ID and both templates' display conditions for a copy. Also note it in the session report and the profile's `buildout.site_additions`, and write a component record. GGMS update recipes and later SI sessions read this list before changing the site.

**Switching back:** read the fork's undo log entry first. For a copy, turn the original's display conditions back on and the copy's off; for an override, remove that fork's CSS block. Then delete the line in Customizations, with the client's OK, and mark the undo log entry `Undone <date>`.

## 6. Off-limits even with approval
These are structure that every client site, the Checklist and GGMS updates depend on. Use a change request:
- Edit, rename or delete anything named `ggms_` (post types, taxonomies, field groups, fields). New fields go in `client_` groups (section 4).
- Edit the template's originals in place: Elementor templates and components, global classes, variables, kit settings, or kit, header or footer Custom CSS. Fork instead (section 5).
- Restyle GGMS IDX widgets (search, listing cards, property pages, the account and user menu), including with Additional CSS: the account menu is never restyled, and other IDX look changes go to GGMS as a change request.
- Install, update or remove plugins; change GGMS IDX internals, the search, property or account pages; change Rank Math site-wide settings (except those `01-rules.md` → "Off-limits even with approval" allows) or schema of template types.
- Add third-party scripts (chat, calculators, booking, review or map widgets, pixels) to the header, footer or every page, or paste a vendor script into an HTML widget: see "Third-party tools" below.
- Change Site Settings structure, the Checklist, or the edit screen tools.

## Third-party tools (chat, calculators, booking, widgets)
A script-based tool runs on visitors' browsers, may collect their details and may need consent. Route:
1. **Check what exists:** GGMS IDX property pages may already have a mortgage calculator (`Unknown`: check a property page); forms are GGMS CRM forms (`21-crm-forms.md`); reviews come from Testimonials.
2. **Site-wide tools** (chat, a widget on every page) are added by GGMS, usually through the site's Google Tag Manager under cookie consent (tags follow `ggms_consent`). Write a change request: the tool, why, which pages, what data it collects, its consent category, the privacy policy change, and how its leads reach the CRM (a chat that keeps leads outside the CRM skips routing and follow-up).
3. **One page only:** the same request, or an acknowledged fork the client approves; never paste a vendor script SI hasn't seen documented, never one that needs an API key SI would handle.
4. **Compliance:** a lender's calculator or rate tool may need a vendor disclosure (`vendor_disclosure`, RESPA: `../../specialties/real-estate-compliance.md`); any new tool goes in the privacy policy (the client's lawyer).

## Done when
For a fork: no setting could do it; the client acknowledged the fork for that element; the copy or override shows signed out at 375 px and 1440 px with no sideways scroll; the template original is unchanged; the fork is a line in Website → Customizations with how to switch back.
For a site-only addition: the client approved the spec; the type, fields and template exist under `client_` names; an `acf/create-…` ability for the new type lists its fields with the AI description; one test post shows correctly signed out at the agreed address with no sideways scroll at 375 px; the addition is a line in Website → Customizations and has a component record.
