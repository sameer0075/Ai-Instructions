# Checklist step "Make it yours": look, wording, menus, offices, extras and tracking

Field names verified on the GGMS template (v1.59.0) against a live ACF export, 2026-12-01. Sources: the Checklist script, the Website and Home page exports, the component records.

## Goal
Make the site look and read like the client's: Home page top, page headlines, look, menus, offices and optional extras. Nothing here blocks launch; finish Steps 1 to 4 first.

## Settings first: the list to check before any design fork
Check this list first for any look or wording request (`01-rules.md` → "Design: settings first"). Only when nothing here does it is the change a fork (`40-extending.md` → section 5).

**Settings and single pages:** Website → Layout covers card layouts, page tops and sections across the site; it has no setting for one page type's section order (a community page, a team profile). Changing that is a fork of the page type's template (`40-extending.md` → section 5).

**Not a setting (so a fork):** which route (copy or override) and which typed phrase each takes: `40-extending.md` → "When nothing controls it: a fork".
- **Header height or spacing:** Website → Header has sticky, home page top bar, menu alignment, logo position, top button and phone menu options, but no height.
- **One page type's section order:** see "Settings and single pages", above.
- **Card designs beyond the Layout choices:** the community card is the loop item "Community card" (26171 on the template).
- **The community page design:** one Theme Builder single template per Community type (on the template: County 27815, City 27805, Neighborhood 27818, Subdivision 27819, Building 27792, Collection 27731, ZIP code 27826; 26049 is only the Fallback for untyped pages; on a clone, check Elementor → Templates → Theme Builder → Single by display condition). They share "Community shared CSS" (29670), "Community scripts" (29736) and components, so a copy must keep those. A change to all types is one fork per template, each recorded.

| The client wants to change | Setting |
|---|---|
| Brand colour, Light or Dark, corners, card style, fonts, text size | GGMS IDX → Appearance (site-wide: the screen's intro mentions GGMS widgets, but its colour and fonts set the `--ggms-` variables every page reads; checked signed out 2026-12-01). The brand colour sets `--ggms-primary` (buttons, selected filters, links, highlight badges, map pins). Light or Dark sets the surfaces, including the header bar's background (`--ggms-surface`), so the brand colour never reaches the header bar (checked on an inner page 2026-12-03; for a coloured header bar, see the "Build rules for both" paragraph in `40-extending.md` section 5) |
| Logo, tagline, white logo | Website → Branding |
| A bar or pop-up message | Website → Announcement |
| Sticky header, Home top bar, top button, menu and logo position, full-screen and phone menus | Website → Header (a "header" request often means the page top under it too: also check Website → Layout's page top style, height and alignment) |
| Where the search page map opens (the service area) | Business → Map → **Search map area**: move and resize the box, or type the four edges (live on Save; clones start on the template's Pinellas box, so set it at setup). Never edit the search page in Elementor for this |
| Page width, section spacing, empty sections, page top style, height and alignment, card layouts (communities, services, steps, reviews, blog, questions, bottom cards) | Website → Layout |
| Headlines and intros of six main pages | Website → Page headlines |
| Buy and Sell cards at the bottom of pages | Website → Bottom of pages |
| Communities page sections, blog byline, Home value page and report, Contact form heading | Website → Pages |
| Home page words, photo or video, height, alignment, search area, About layout, which sections show | Home page (each tab has "Show this section") |
| Menu items | Appearance → Menus |

### Website → Header and Layout: every option (read from the live field group, 2026-12-03)
Check these before calling anything a fork. If a client's screen shows other options, their template version differs: follow the screen.

| Section | Option | Choices (template default first) |
|---|---|---|
| Header → Top bar | Sticky header | Sticky · Shows on scroll up · Scrolls away |
| | Home page top bar | Solid · Transparent · Frosted |
| | Top button text and link | Text (Search homes) and link (/search/) |
| Header → Menu on computers | Menu alignment | Right · Left · Center · Full-screen menu |
| | Logo position | Left · Centered |
| | Full-screen menu (when chosen) | Show Search bar, Contact details, Featured communities; each heading's words; the communities link text |
| Header → Menu on phones and tablets | Phone menu | Drop-down · Slide-in panel |
| | Call button | Show · Hide |
| | Text us button | Off · On |
| Layout → Whole site | Page width | Standard · Wide · Extra wide |
| | Section spacing | Comfortable · Compact · Spacious |
| | Empty sections | Hide them · Show "coming soon" |
| Layout → Page tops | Style | Photo behind text · Photo beside text · Theme color · No photo |
| | Height | Standard · Compact · Tall |
| | Headline alignment | Left · Center |
| Layout → Section layouts | Communities | Cards · Photo tiles · Spotlight |
| | Services | Cards · Icon list |
| | Steps | One row · Cards |
| | Reviews | Card row · One at a time |
| | Blog | Cards · Featured · List · Photo tiles |
| | Questions | Lines · Two columns · Side heading |
| | Bottom of pages | Two cards · One band |

Not settings (so a fork or an override): header height, number of card columns (an override, `40-extending.md` → "2. Build it the safe way for the element."), card sizes, menu font, colours beyond GGMS IDX → Appearance.

## Ask the client
| Fact | Notes |
|---|---|
| Home page headline, intro, seller line | Their words |
| Top photo or video | Their own or licensed; the video is an uploaded file |
| Offices (Multi-office brokerage) | Each office's name, address, phone, email, hours, photo, intro |
| Extras | Landing pages, guide PDFs, open positions, agent videos (YouTube or Vimeo) |
| Tracking IDs | From their own Google, Meta and Contentsquare accounts |

## Where it lives
Site Settings and taxonomy term saves are live at once (`04-approvals-and-live-saves.md` → "Saves that go live at once").

| Checklist row | Screen → tab | Field (label on screen) | Field name |
|---|---|---|---|
| Top photo, Top video | Home page → Top | Top photo, Top video | `home_hero_image`, `home_hero_video` |
| Headline and intro | Home page → Top | Headline, Intro | `home_hero_title`, `home_hero_subtitle` |
| Seller line | Home page → Top | Seller line (blank hides it) | `home_seller_line` |
| Closing section | Home page → Closing | Headline, Text | `home_closing_title`, `home_closing_text` |
| Top button | Website → Header | Top button text, Top button link | `header_button_label`, `header_button_link` |
| Home value link | Website → Pages | Home value link (blank uses the site's own page) | `home_value_url` |
| Page top words | Website → Page headlines | Headline, Intro per page | `pt_<page>_title`, `pt_<page>_text` (contact, team, vendors, reviews, blog, communities; Reviews has no intro) |
| Sharing picture | Rank Math → Titles & Meta → Global Meta → OpenGraph Thumbnail, 1200 × 630 | | Rank Math setting |
| Page photos | Featured image on the About page, each service and each market report | | Post featured image |
| Colors and light or dark look | GGMS IDX → Appearance (`admin.php?page=ggms-idx-appearance`) | | Plugin setting |
| Menus | Appearance → Menus: Main Menu; Footer: Buy, Footer: Sell, Footer: Company (each footer menu is one footer column) | | WordPress menus. Adding, removing or reordering links in a column is a menu change (a live save); a new footer column is a footer layout change: a `Client – Footer` copy as an acknowledged fork (`40-extending.md` → section 5), or a change request |
| Office pages | Team → Offices → an office (term) | Address, Phone, Email, Office hours, Photo, Intro, Saved search ID, FAQs | `office_address`, `office_phone`, `office_email`, `office_hours`, `office_photo`, `office_intro`, `office_saved_search_id`, `office_faq_N_q` / `_a` (N = 1–3) |
| Agent videos | Team → a member → About tab | Intro video | `team_intro_video` |
| Landing pages | Landing pages; `acf/create-landing-page` | Read the ability | `lp_…` fields, URL `/lp/<name>/` |
| Free guides | Guides; `acf/create-guide` | Short description, PDF, Cover, What's inside 1–5 | `guide_summary`, `guide_file`, `guide_cover`, `guide_inside_1`…`5` |
| Join our team | Pages → Join our team (`/careers/`); positions: `acf/create-career` | | `careers_…` (page), `career_…` (position) |

Other rows: Office hours, map, Recognition, Social and Review links, White logo, Tagline → `10-business.md`; Extra logos → `11-broker-mls.md`; Offices in Google → `12-get-found.md`; Home About and FAQ → `30-replace-samples.md`.

## Fill
1. **Home page.** Top: headline, intro, seller line (or blank), photo with alt text. Then Closing. No `[Area]` left.
2. **Page headlines.** Each headline says what the page is for (it's the page's main heading). Empty hides it.
3. **Look.** Show the Appearance, Header and Layout options first; save each screen once with all the changes the client approved for it. After a Light or Dark change, check the logo on dark backgrounds.
4. **Menus.** Keep item classes (`ggms-multi-only`, `ggms-if-team`, `ggms-menu-mobile-only`, `ggms-menu-call`). Don't add sub-items under Services; that list is automatic.
5. **Offices** (Multi-office only). Fill each office term, tag team members with their office, add `/offices/` to a menu.
6. **Extras.** New landing pages, guides and positions are drafts (`04-approvals-and-live-saves.md` → "Publishing with approval"). The template ships three published ready-made landing pages (Buyer consultation, Moving to [Area], Free home value): the client copies one and changes the words, or rewrites or drafts one with their OK (`04-approvals-and-live-saves.md` → "Sample or the client's?"). On a landing page `[Area]` is a working token, not sample text: `?area=Dunedin` in the ad's link fills it (up to 40 characters; hyphen, `+` or `%20` for spaces), and with no area it falls back to Business → Service area, then "your area". Google Ads sets it in **Final URL suffix**, Meta in **URL parameters** ([Landing pages](https://www.ggms.com/help/landing-pages/)). Replace or trash the sample guide PDF. Solo agent: set Join our team to Draft.
7. **"No longer linked to Site Settings"** (Page top words, Home page words): someone edited the words in Elementor. Ask GGMS to relink; don't edit the template (`40-extending.md` → section 6).

## Tracking and consent
Tracking IDs, the consent model, tracking links and what to check before ads: `71-tracking-setup.md` → "Tracking and consent". Pasting an ID is a live save the client approves; replacing or removing one that collects data, or changing the consent model, needs a typed confirmation (`07-typed-confirmation.md`).

## Accessibility
- **Never say the site is ADA or WCAG compliant**, or that a change makes it so. Say what was checked and what was found.
- **The platform's accessibility widget:** every page loads the UserWay widget (`cdn.userway.org/widget.js`, added by the platform after the footer, outside Elementor; seen 2026-12-02). It's platform code, not a template setting (who manages it is `Pending verification`: ask GGMS): don't restyle, move or remove it, don't add another overlay, and never cite it as making the site compliant (overlay compliance claims have drawn regulator action).
- **SI may fix, as normal approved changes:** alt text on images (say what and where), link and button wording in content SI writes ("Ask about Dunedin", not "Click here"), heading order in content SI writes, colour contrast through Appearance settings, and captions or transcripts the client supplies for their videos.
- **Goes to GGMS** (change request, `40-extending.md`): template components, the template's own header and footer (on an acknowledged `Client – Header` or `Client – Footer` copy, SI may make the fix as part of that fork, `40-extending.md`), menus' behaviour, GGMS IDX search, property and account pages, and the cookie notice.
- An audit uses `../../specialties/website-auditor.md` (basic accessibility checks); keep it to a sample of page types and report by page type.
- The Accessibility page (`/accessibility/`) is a legal page: its wording comes from the client or their lawyer (`11-broker-mls.md`). On current template versions its "What we do" paragraph is a bracketed sample ("[List only what you have checked…]"); older sites state as fact that every page works with a keyboard and images have descriptions. Treat either as sample text the client's lawyer must approve or replace.

### Accessibility checks
A short list based on WCAG 2.2 level AA for content SI writes or checks. Passing it isn't a compliance claim: report what was checked, on which pages, and what was found.

| Check | What to look for | Where it applies |
|---|---|---|
| Alt text | Each meaningful image says what it shows; decorative images have empty alt text | Every page type, listing story photos, guides |
| Link and button text | Says where it goes ("Read the Dunedin market report"), never "Click here" | Content SI writes, emails |
| Heading order | One main heading, then levels in order with none skipped | Pages, posts, community pages, guides |
| Contrast | Text readable against its background; fix through GGMS IDX → Appearance, not typed colours | Site-wide, after a Light or Dark change |
| Form labels and errors | Every field has a visible label, and errors say how to fix them | CRM forms (the CRM builds the form; report problems to GGMS) |
| Keyboard and visible focus | Every link, menu and button works with Tab and Enter, and shows where focus is | Spot-check each page type; template problems go to GGMS |
| Target size | Buttons and links are big enough to tap (at least 24 by 24 CSS pixels, or spaced apart) | Content SI adds, on a phone |
| Captions and transcripts | Videos have captions; audio has a transcript, both from the client | Video fields, podcasts |
| Reflow | The page reads at 320 px wide without sideways scrolling | Every page type on a phone |

## Done when
Make it yours has no `todo` rows, and each `check` row is fixed or the client chose to leave it. Signed out: no `[Area]` on Home; menu links open the right pages.

## Don't
- Don't edit the Home page, page templates, header or footer in Elementor to change words or looks; use the settings above or a fork. The one exception is the FAQ text on the Services and Communities hub pages, which has no fields: the steps are in `30-replace-samples.md` → "Where it lives" (text only, saved as a draft, then published with approval).
- Don't change Rank Math site-wide settings beyond what a Checklist row names (sharing picture, office pages in the sitemap); change those only with approval, one save at a time (`04-approvals-and-live-saves.md`).
- Don't type colours or fonts into pages; Appearance controls them.
