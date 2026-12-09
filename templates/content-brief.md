# Content brief

A brief for one page on a GGMS template site, agreed with the client before SI writes the draft. Use it with `../references/ggms-template/31-your-areas.md` (community pages and terms), `../references/ggms-template/60-buildout-strategy.md` (what to build and in what order) and `../references/ggms-template/01-rules.md` → "Writing". Only facts the client gave or an official source; mark gaps `Pending verification`.

**Site:** <address> · **Date:** <date> · **Buildout plan item:** <order and item>

## The page
- **Content type and ability:** <community: `acf/create-community` / place: `acf/create-community-place` / service: `acf/create-service` / market report: `acf/create-market-report` / guide: `acf/create-guide` / landing page: `acf/create-landing-page` / blog post: Posts → Add New in the browser (no ability)>. Read the ability's description before writing.
- **Community type (level):** <County / City / Neighborhood / Subdivision / Building / ZIP code / Collection / Not applicable>
- **Address:** <`/communities/<city>/<name>/`> · **Located in:** <page> · **City page term:** <term>
- **Status:** draft until the client approves publishing.

## The search this page owns
From `../references/ggms-template/31-your-areas.md` → "Choosing the page for a search", and "One page per search" in `../references/ggms-template/60-buildout-strategy.md`.
- **Search:** <for example "homes for sale in <place>"; Listings type: For sale / For rent / Recently sold>
- **Saved search ID:** <`SS-…`, the client's own, not a sample's / approval to build one / Search filters>. No other published page uses it; a blog post may reuse its community page's search ("Blog post" below).
- **No other page owns it:** <checked against existing communities, features, places and collections on <date>>

## Fields to fill (community pages)
For another content type, fill its block under "Other content types" instead.
| Field | Plan | Source |
|---|---|---|
| Page summary (`community_summary`, 40–60 words, answer first) | | |
| Card description (`community_short_description`, 160 characters or fewer) | | |
| Main text (500–800 words for County and City, 300–500 otherwise) | | |
| Highlights, Features, Nearby places, School districts | | |
| Agent insight (`community_agent_insight`, the agent's own words) | | |
| Fact sources (`community_sources`) | | |

## Other content types
Read the type's ability description first: it's the field-level source of truth.

### Service
From `../references/ggms-template/34-services-and-careers.md` → "Services".
- **Starter services first:** <the starter services, listed live on <date>; the one this page rewrites (a draft: `acf/update-service`; a published one: a live change) / none matches, so create it with `acf/create-service`>. Never create a duplicate.
- [ ] **Licensed for it:** the business is licensed to offer this service. Property management, rentals, commercial and land can need a separate license or the broker's sign-off: <the broker's answer>.
| Field | Plan | Source |
|---|---|---|
| Card icon (`svc_icon`, one of 15; a new icon needs a template change request) | | |
| Homes for sale (optional): Saved search ID (`svc_saved_search_id`) or Search filters (`svc_search_params`) | | |
| Heading above the homes (`svc_listings_title`) | | |
- **Layout:** the edit screen sets the "With homes for sale" layout itself; never assign Service page layout terms by hand. After an ability save, check it in the preview (`Pending verification` over MCP).
- **Partner services** (mortgage, title, insurance): described as referrals, with `vendor_disclosure` on any vendor with a business relationship.
- **Card order:** Services → Service order, a live save.

### Blog post
From `../references/ggms-template/33-after-launch-and-blog.md` → "Write a blog post". No ability: create the draft in the browser (Posts → Add New).
| Field | Plan | Source |
|---|---|---|
| The question the post answers (from the client's questions or a Search Console gap; one the site doesn't already answer) | | |
| One or two categories, and the excerpt (it feeds cards and the meta description) | | |
| Featured image, with alt text | | |
| Author: the agent who wrote it | | |
| Related communities (`post_related_communities`), each linked in the text with words that name the place | | |
| Homes on this post (optional): Saved search ID (`post_saved_search_id`) or Search filters (`post_search_params`), and Heading above the homes (`post_listings_heading`) | | |
- **Saved search:** a post may reuse its community page's saved search. "One page per search" is about pages competing for a search, not a post's 6 homes.
- **Show homes tag:** after an ability save, check the post has the "Show homes" tag (`show-homes`); if it's missing, update the post once in the block editor (`Pending verification`: whether an ability save adds it).
- **Market figures** go in a market report, not a post.

### Market report
From `../references/ggms-template/33-after-launch-and-blog.md` → "Market reports, not market update posts".
| Field | Plan | Source |
|---|---|---|
| Period (`mr_period`): the last complete calendar month, by close date; counts of homes for sale with their own "as of" date | | |
| Community (`mr_community`): the client's own page, not a sample | | |
| Numbers 1–4 and labels (`mr_stat_1`…`mr_stat_4`, `mr_stat_1_label`…`mr_stat_4_label`): at least the ones the ability marks required, each sourced | | |
| Source line (`mr_source`): the MLS's own source line, with the period and "as of" date | | |
| Listings saved search ID (`mr_saved_search_id`) | | |
- **Where the figures come from:** <the client's MLS market statistics (an export or screenshot from the MLS's stats tool), preferred / the site's own search pages read signed out, only if the client asks, split until each part is under 120 listings>. From search pages, label list-to-close time "Median days to sell (list to close)", never "days on market".
- **Address:** a new dated report each period (for example `<city>-housing-market-report-<month>-<year>`); never overwrite last month's.
- **No figures yet:** don't publish; a draft with empty stats is fine to start.
- [ ] No forecasts, no "good time to buy or sell", no figure without a source.

### Landing page
From `../references/ggms-template/41-landing-pages-and-guides.md` → "Build a landing page".
| Field | Plan | Source |
|---|---|---|
| Offer | | |
| Form (`lp_form`): `site` (the Site Settings form chosen by the Offer) or `custom` | | |
| CRM form ID (`lp_form_id`), for `custom` only | | |
| Agent (if one agent should get the leads; they must be a CRM user) | | |
- **Start from the samples:** three published sample landing pages ship (`/lp/buyer-consultation/`, `/lp/moving-to-area/`, `/lp/free-home-value/`). They're samples until the client says they're theirs: <rewrite <page>, with the client's OK / copy <page> and change the words / a new draft>.
- **`[Area]` and `?area=`:** `[Area]` fills from the ad's link, for example `?area=Dunedin` (up to 40 characters; a hyphen, `+` or `%20` for spaces). With no `?area=`, it falls back to Business → Service area, then "your area". Google Ads sets it in **Final URL suffix**, Meta in **URL parameters**; the client or their ads manager sets it. Planned values: <list>.
- **The search this page owns:** not applicable. Landing pages are noindex and reported by campaign, not by search.
- **Lead value:** Website → Connections → **Lead values**, service or landing page form (GGMS default 150): <the client's number / empty to send no value>. A live save.
- **The form is Followed up** before the page goes live: <workflow name>.
- **Test the form once** after publishing, with the client's OK and their own test details, then tag the test lead (`../references/ggms-template/21-crm-forms.md` → "Test a form (once per form, with the client's OK)"): <date and result>.
- **Before ads point at the page:** Checklist Steps 1 and 2 done; tracking IDs set and checked signed out with `?ggms_debug=1`; the domain connected (whether ads work on the temporary `*.site.ggms.com` address is `Pending verification`); GGMS's ad account access given or declined; the client has looked at **CRM Settings → Marketing → Tracking**.

### Guide
From `../references/ggms-template/41-landing-pages-and-guides.md` → "Guides (downloadable PDFs)".
| Field | Plan | Source |
|---|---|---|
| Short description (`guide_summary`) | | |
| PDF (`guide_file`): the client's own guide | | |
| Cover (`guide_cover`), with its image source recorded | | |
| What's inside 1–5 (`guide_inside_1`…`guide_inside_5`) | | |
- [ ] **The PDF is accessible:** real text (not scanned or image-only), tagged, a logical reading order, headings in order, alt text on images and descriptive link text. If it fails, ask the client for a fixed file before publishing.
- **Follow-up:** the Guide Download form's workflow sends the guide and one related question.

### Saved search
From `../references/ggms-template/20-crm-saved-searches.md` → "Build a saved search in the CRM (client signed in, or SI in the client's browser)" and "Recipes".
| Item | Plan |
|---|---|
| Exact filters for this client (screen labels, is or is not, values); Standard Status and Property Type always set | |
| Location filters (City / Town, Zip, Subdivision, MLS Area, County), never a drawn map area | |
| Search name (says what it shows, including the place) | |
| SS ID, and the page field it goes in | |
| Listings check on community and school district pages (Not checked / Checked / Needs review / Needs setup) and its note | |
- **One page per search:** no other published page uses this saved search ID.
- **Checked signed out:** the count is plausible and the sample listings match the place, status and type.

### Listing story
From `../references/ggms-template/37-listing-stories.md` → "Before a story goes live" and "Create a story, step by step". No ability creates listing stories: use the edit screen.
- [ ] **The client's own listing:** the MLS feed's listing agent and office match the client's team members and office. If not, stop: never a story for another brokerage's listing.
- [ ] **No duplicate:** no story already has this MLS number.
- [ ] **Both Authorization switches read in the browser** on the story's edit screen (REST and ability reads don't return them): <both on / stop: <which is off>>. The client turns them on after the seller agrees in writing; SI never does.
- [ ] **Pre-market** (Off market, Coming soon) made public: the broker's OK under the MLS's rules: <the broker's answer / not applicable>.
- [ ] **Photo rights:** the client's own or licensed photos; MLS photos imported only for the client's own listing, after the client confirms the rights and ticks the box themselves.
- [ ] **Sold figures** (sale price, percent of list price, days on market, an earlier sale price): only with the seller's written OK and as the MLS allows: <the seller's OK on <date> / left empty>.
| Field | Plan | Source |
|---|---|---|
| Status (`ls_status`) | | MLS |
| Title (the street address, or a title without the street when the address stays private) | | |
| Headline and Introduction (required; written fresh, not the MLS remarks as they are) | | The agent's notes and MLS facts |
| Address (City, State required) | | MLS |
| Hero photo and gallery, each with alt text saying what it shows | | |
| Open houses | | The agent |
| Similar homes saved search (`ls_saved_search`) | | |
| Contact form (`ls_form_id`, only for a story with its own form) | | |
- **Confidential values** (the seller's reasons, private notes, the full address of an unlisted home) go only in the private group.
- **Hand over:** the client turns on the two Authorization switches and publishes from the edit screen. SI gives the preview link.

### People and proof
Team members, reviews, vendors and careers postings. From `../references/ggms-template/30-replace-samples.md` → "Ask the client" and "Rules", `../references/ggms-template/34-services-and-careers.md` → "Careers" and `../references/ggms-template/03-compliance.md`.
| Item | Plan | Source |
|---|---|---|
| Team member: name, position (a Team positions term that exists), license number and states, designations, exactly as the person gives them | | The person |
| Team member bio (100–200 words, from the person's own notes or existing bio) | | |
| Unlicensed team member: a position that doesn't imply a license (never "agent", "Realtor" or "sales associate"), license fields empty, no agent subdomain, no listings searches, no buying or selling lead routing | | |
| Review: the exact words, the reviewer's name as they allow it, date, review type, where it was posted | | |
| Review permission (`testimonial_permission`) and the note of how it was given (`testimonial_permission_note`) | | |
| Vendor: business relationship asked about; `vendor_disclosure` only in the broker's words | | The broker |
| Careers posting: role, duties, pay as the client states it, license requirements, employee or contractor (the client decides) | | The client |
- [ ] No invented numbers, rankings or awards ("top 1%", "#1"); a claim needs its source, the measure, the period and the broker's OK.
- [ ] Reviews word for word, never shortened, combined or improved; one over 450 characters is left out or replaced by an excerpt the reviewer approved.
- [ ] No average rating, star summary or "all reviews" wording built from chosen reviews (`../references/ggms-template/03-compliance.md` → "Reviews and incentives").
- [ ] A referral fee from a settlement-service provider stops the work on that vendor: never written, published or "disclosed" (`../references/ggms-template/03-compliance.md` → "Referral fees (RESPA Section 8)").
- [ ] Careers wording prefers or excludes no one by age, sex, race, religion, national origin, disability or family status; pay-range and equal-opportunity wording checked with the client's broker or lawyer.

### Area terms and places
Places, community features, school districts and schools, and builders. From `../references/ggms-template/31-your-areas.md` → "Where it lives" and "Fill". These are taxonomy terms: each save is live at once. Reuse a term; never create a duplicate.
- **Term type:** <place / feature / school district / school / builder>
- **Address:** <`/homes-near/<place>/` / `/community-features/<name>/` / `/school-districts/<district>/<school>/` / `/builders/<name>/`>
| Term type | Fields to fill | Plan | Source |
|---|---|---|---|
| Place (only when 2 or more communities are near; never schools or places of worship) | Kind of place, Address, Latitude, Longitude, Intro, Summary, Saved search ID (`place_kind`, `place_address`, `place_lat`, `place_lng`, `place_intro`, `place_summary`, `place_saved_search_id`) | | |
| Feature (only when several communities share it) | Intro, Summary, Saved search ID, Icon (`feature_intro`, `feature_summary`, `feature_saved_search_id`, `feature_icon`) | | |
| School district | School level, MLS school name (only if the MLS has a district-level value), Official website, Boundary lookup, Summary, Listings check (`district_level`, `district_mls_school_name`, `district_website`, `district_boundary_link`, `district_summary`, `district_listings_check`) | | Official sources |
| School | Added in the screen under its district, with Level, District and MLS school name (from the site search suggestion) | | |
| Builder (only for new construction the client sells) | Logo, Builder website, Summary, Warranty, Saved search ID (`builder_logo`, `builder_website`, `builder_summary`, `builder_warranty`, `builder_saved_search_id`) | | The builder, as it states them |
- **Tag the communities:** Nearby places, Features, School districts or Builders on each community page that belongs.
- [ ] Schools: facts only from official sources; no ratings, rankings or "best", and nothing copied from rating sites.
- [ ] Each term with a saved search has its own: never a sample's ID or one already on another published page.

## FAQ plan
County and City 6–8 questions, Neighborhood 5–6, other community types 4–5; terms and places 3–4; service pages 3–5. Written for this page only, never copied from another page. The first sentence answers on its own, then 1–3 sentences of context, about 40–60 words. Never padded to a count.
| # | Question | Answer source |
|---|---|---|

## Search and links
- **Rank Math title and description** (the page's own SEO fields): <the place and what the page offers, in the client's words; no `[Area]`, no keyword stuffing>. Never add schema in Rank Math: the template outputs it.
- **Internal links:** <existing published pages only: the parent page, nearby communities, features, places, a market report> (`../shared/internal-linking.md`)

## Needed from the client
- **Photos:** <their own or licensed; each with alt text saying what and where>
- **Facts:** <prices with an "as of" date, HOA, getting around, local detail>

## Compliance checks
- [ ] Places and homes, never who an area suits.
- [ ] No school ratings, rankings or "best"; school facts from official sources.
- [ ] No rates, payments or financing terms.
- [ ] Sold figures only as the MLS allows.
- [ ] Heading order and alt text checked.

## A site not on the GGMS template
Keep it short: target address and page type, the search and audience need, what makes the page original, verified sources, outline and internal links to existing pages, the call to action and how it's measured, Fair Housing, MLS, brokerage and accessibility checks, and who approves the draft.
