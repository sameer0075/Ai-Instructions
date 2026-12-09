# How the GGMS standard website template works

Verified on the GGMS template, 2026-11-30, template v1.56.0. Re-checked on v1.62.3, 2026-12-01 (live test 2): the Header, Layout, Connections and Customizations fields and the Home value form fallback still matched. A file's "verified on v1.5x" line is the version it was written against; anything else may have changed since, so trust the live screen or ability over this reference when they differ.

## Is this a template site?
It is when WordPress admin has a **Site Settings** menu (Checklist, Business, Compliance, Website, Home page) and the post types below exist (`acf/create-community`, `acf/create-service` and so on appear among the abilities). If not, don't use this reference.

## The big idea
- Every client site starts as a copy (clone) of one template site. The design, page templates and settings screens are shared by every client.
- **Words go in fields, not in page layouts.** Fixed Elementor templates build each page from fields (ACF fields and Site Settings). Fill the fields; never edit the page designs, templates or styles.
- **Empty fields hide.** Leaving a field empty removes its line or section from the page. That's better than a guess.
- **The Checklist is the to-do list.** Site Settings → Checklist checks the live site and shows what still holds template sample text, in build order.

## Where things live
| What | Where | How SI writes it |
|---|---|---|
| Business name, tagline, logo, site icon | Site Settings → Website → Branding (stored as WordPress settings) | Browser on that screen (its Save changes button) |
| Business details, contact, online profiles, recognition | Site Settings → Business | Browser on that screen, or exact values for the client to paste |
| Broker, license, MLS disclaimer and logos, legal and privacy | Site Settings → Compliance | Same. Compliance facts come only from the client or broker |
| Look, header, menus, page headlines, form IDs, tracking | Site Settings → Website | Same |
| Home page sections | Site Settings → Home page | Same |
| Community pages | Communities post type, `/communities/<city>/<name>/` | `acf/create-community` / `acf/update-community` |
| Places, builders, school districts, features, cities, regions, lists | Community taxonomies. Places, builders, school districts and features have their own pages; cities and regions only group communities (no public page); lists curate them (Featured puts a community on the hub and in the footer) | `acf/create-community-place` and the like |
| Services | Services post type, `/services/<name>/` | `acf/create-service` |
| Team members | Team post type, `/team/<name>/` | `acf/create-team-member` |
| Reviews | Testimonials post type (shown on Home, services and `/reviews/`) | `acf/create-testimonial` |
| Preferred vendors | Vendors post type, `/vendors/<name>/` | `acf/create-vendor` |
| Free guides (PDFs) | Guides post type, `/guides/<name>/` | `acf/create-guide` |
| Market reports | Market reports post type, `/market-reports/<name>/` | `acf/create-market-report` |
| Open positions | Careers post type, `/careers/<name>/` | `acf/create-career` |
| Landing pages for ads | Landing pages post type, `/lp/<name>/`, hidden from search | `acf/create-landing-page` |
| Listing stories | Listing stories post type, `/ls/<address>/` | No ability: the edit screen in the browser (`37-listing-stories.md`) |
| Blog posts | Posts, with optional related communities and homes for sale | Browser, Posts → Add New (there's no blog-post ability: `33-after-launch-and-blog.md`) |
| Listings on a page | A GGMS CRM saved search ID in the page's Saved search ID field | See `20-crm-saved-searches.md` |
| Forms on a page | GGMS CRM forms, chosen in Site Settings → Website → Connections | See `21-crm-forms.md` |

Each `acf/…` ability carries a description of its content type and every field's label, help, choices and limits. Read the ability before writing; it's the field-level source of truth.

The whole map (every post type, setting, template part and what each needs in the CRM): `27-site-and-crm-map.md`.

## Main pages
Home `/`, Services `/services/` (Buying, Selling, Home valuation and any the client adds), Communities `/communities/`, Homes near local places `/homes-near/`, Meet the Team `/team/`, About `/about/`, Reviews `/reviews/`, Contact `/contact/`, Blog `/blog/`, Free guides `/guides/`, Market reports `/market-reports/`, Preferred Vendors `/vendors/`, Our offices `/offices/` (multi-office brokerages), Join our team `/careers/` (teams and brokerages). Listing search and property pages belong to GGMS IDX (`/search/`, `/property/`): don't edit them.

## Business type changes the site
Site Settings → Business → Business type (Solo agent, Team, Brokerage, Multi-office brokerage) changes wording and which pages show. Set it first; for example Join our team hides on Solo sites and Our offices shows only on Multi-office sites.

## Edit screens
Each content type's edit screen has **Show: Essentials | All fields**. Essentials is what most pages need; All fields adds extras. When guiding a person, start with Essentials. The **Copy field guide** link on each screen copies the full field list; SI doesn't need it when it has the abilities.

## Template version
Site Settings → Checklist (`/wp-admin/admin.php?page=ggms-site-overview`; a guessed address such as `page=ggms-checklist` says you aren't allowed to access it) shows the Template version (for example v1.56.0) and the applied updates, in a panel that starts collapsed: open it. The Checklist takes 10 to 15 seconds to run its checks; wait for it rather than reloading. Read it in the browser at the start of a buildout. This reference needs v1.56.0 or later: from v1.56.0, the `acf/…` abilities carry every content field and an AI description of each content type.

## Customizations (forks)
From v1.59.0, Site Settings → Website ends with a closed **Customizations** section whose box is labelled "Changes outside Site Settings" (`site_customizations`): one line per design change the client made outside the settings (a `Client – …` copy or an Additional CSS override). Read it at the start of a buildout. Those elements are on their own path: settings and template updates no longer change them (`40-extending.md` → section 5).

## What belongs to GGMS, not the client
- GGMS IDX: listing data, search pages, property pages and their schema. Don't edit or duplicate them.
- GGMS CRM: forms, saved searches, lead routing and contacts live in the client's CRM account. SI can guide the client there (see the CRM files).
- **The template's CRM is a GGMS test account.** Don't assume anything in it (forms, workflows, saved searches, collections, templates, routing rules, sources) exists in a client's CRM. GGMS onboarding sets up each client's CRM; the form IDs on the site are connected to the client's forms then. Always check the client's own CRM, and treat the template's sample IDs (saved searches such as `SS-U5LZ7A`, form IDs) as not working on a client site.
