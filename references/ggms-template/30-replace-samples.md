# Checklist step 3, Your people and reviews: team, reviews, vendors, About (and FAQ answers, Step 2)

Verified on the GGMS template, 2026-11-30, template v1.57.1.

**First, always:** changing a published page's address (its slug, its parent or its Located in) makes Rank Math add a 301 by itself. After the change, read the redirections (`rank-math/get-redirections`); before launch, offer to move that 301 to the redirect trash (`04-approvals-and-live-saves.md` → "Changing a published post's address makes a redirect by itself"). Testers miss this often.

## Goal
Every template site ships with sample people, reviews, vendors, About wording and FAQ answers so the pages look complete. All of it must be replaced with the client's own, or moved to Draft or Trash, before launch. Sample content is easy to spot: names and words in square brackets (`[Team Member Name 1]`, `[Business Name]`, `[Area]`), `example.com` emails, `555` phone numbers, and review titles that start `[Sample]`.

## What the Checklist checks
Checklist → Get ready to launch → "Step 3: Your people and reviews" (rows Team members, Reviews, Preferred vendors, About you). On current template versions the FAQ answers are the **Common questions** row in Step 2, Broker, MLS and legal; this file still explains how to rewrite them:
| Row | Turns done when |
|---|---|
| Team members | No team member has a bracketed name, the sample photo or an `example.com` email |
| Testimonials | No published testimonial title contains `[Sample]` |
| Preferred vendors | No vendor has a bracketed name, company or offer, a sample photo or logo, or an `example.com` email or website |
| About section | Site Settings → Home page → About is hidden, or its text has no `[`…`]` |
| About page | The About page headline, intro and story have no `[`…`]` |
| FAQ answers | The client confirms they read every FAQ answer for their state and brokerage (a switch on the row) |

The Team members row also holds "Listings on agent pages": a team member with the sample saved search `SS-U5LZ7A` shows someone else's listings.

## Ask the client
| Fact | Notes |
|---|---|
| Who's on the team | For each person: name as it should show, position, phone, email, license number and states, portrait. Bio from their own notes. Solo agent: one member, the agent |
| Real reviews | Each review's exact words, reviewer's name as they allow it, date, review type (buyer, seller…), where it was posted, and the reviewer's permission. Never write or reword a review |
| Vendors they recommend | Only vendors the business approved. Name, company, category, contact, logo or headshot, and whether the brokerage has any business relationship with them (RESPA) |
| About | A few sentences about the business, the photo and three numbers (only real ones with a source), the story and values |
| FAQ answers | Their state's and brokerage's rules for the topics the sample answers cover (down payments, buyer agreements, closing costs, HOA rules) |

## Where it lives
| Content | Screen or ability | Field names |
|---|---|---|
| Team members | Team; abilities `acf/create-team-member`, `acf/update-team-member` | Title = name; featured image = portrait; content = bio; `primary_position` (term from Team positions; check the term exists first, because creating a missing one is a live save: `05-first-session.md`), `phone`, `email`, `license_number`, `licensed_in`, `languages`, `specialties`, `service_areas`, `designations`, profile links (`facebook_url` … `realtor_url`, `google_business_url`), `team_saved_search_id` and `team_sold_saved_search_id` (`20-crm-saved-searches.md`), `team_visibility` (term "Hide from the Meet the Team page") |
| Testimonials | Testimonials; `acf/create-testimonial`, `acf/update-testimonial` | `testimonial_quote` (word for word, up to 450 characters), `testimonial_name`, `testimonial_date`, `testimonial_role` (Buyer, Seller, Buyer and seller, Landlord, Tenant), `testimonial_source` (Google, Zillow, Realtor.com, Facebook, Email, Other), `testimonial_source_url`, `testimonial_permission` (yes), `testimonial_permission_note` (not shown). All but the URL and note are required; an update resends them all |
| Vendors | Vendors; `acf/create-vendor`, `acf/update-vendor` | Title = vendor or company; featured image = headshot or logo; content = about; `vendor_company`, `vendor_job_title`, `primary_category` (Mortgage Lender, Title & Escrow, Home Inspector and 23 more), `phone`, `email`, `website_url`, `vendor_offer`, `license_number`, `vendor_nmls_id`, `vendor_disclosure` (RESPA), `vendor_visibility` |
| Vendors page disclaimer | Vendors → Page settings (screen only) | `vendors_disclaimer`: the default says the business doesn't accept referral fees from settlement-service providers and that other relationships are described on each provider's profile (`01-rules.md` → "Fair Housing and compliance"). Keep it only if that's true; the broker confirms or rewrites it |
| About section on Home | Site Settings → Home page → About (screen only; live at once) | `home_about_show`, `home_about_title`, `home_about_text`, `home_about_stat_N_number` / `_label` (N = 1–3), `home_about_stats_note` (the numbers' source), `home_about_photo` |
| About page | Pages → About (screen only: pages have no ACF abilities) | `about_title`, `about_intro`, `about_story_title`, `about_story`, `about_values_title`, `about_value_N_title` / `_text` (N = 1–3). Photo and numbers come from Home page → About |
| FAQ answers: Home | Site Settings → Home page (screen only; live at once) | `home_faq_title`, `home_faq_N_q` / `_a` |
| FAQ answers: each service page | Services; `acf/update-service` | `svc_faq_title`, `svc_faq_N_q` / `_a` |
| FAQ answers: Join our team | Pages → Join our team (screen only) | `careers_faq_title`, `careers_faq_N_q` / `_a` |
| FAQ answers: Services and Communities hub pages | Text in the page's FAQ section in Elementor, not in fields | SI writes the new questions and answers and, with the client's OK, puts them in over the Elementor MCP (it saves a draft), keeps the accordion's FAQ schema on, then publishes with approval (`04-approvals-and-live-saves.md`). Or the client pastes them in. Change only the text, not the section's design |

## Fill
1. **Team.** The sample members are published, so updating one is a live change (`04-approvals-and-live-saves.md` → "Changing a post that's already published"): show each member's current and new values and get approval per profile, or create new members as drafts, publish with approval, then move the samples to Trash with the client's OK. Updating in place keeps their order. **Fewer people than samples** (for example two people and three samples): update or replace one sample per person, set the rest to Draft (they hide from the site and can be reused for a later hire), and move them to Trash only with the client's OK. Clear a sample `team_saved_search_id` unless it's the person's own. Solo agent: keep one member; set the other two to Draft. **No people yet** on a Team site: the person asking is usually an agent, so start with their own profile. If they want no team shown yet, set the samples to Draft and the Meet the Team page to Draft too, as for vendors, and remove its menu link as a live save (`04-approvals-and-live-saves.md` → "Saves that go live at once"), or the client does (`Pending verification`: what `/team/` shows with no members).
2. **Testimonials.** Create one testimonial per real review, as a draft; publish after the client approves each (`04-approvals-and-live-saves.md` → "Publishing with approval"). Then move every `[Sample]` testimonial to Trash, with the client's OK. No real reviews yet: set the samples to Draft; the review sections hide until one is published.
3. **Vendors.** Same as team: replace or trash the three samples. No vendors: set the Preferred Vendors page to Draft and remove its footer link as a live save (`04-approvals-and-live-saves.md` → "Saves that go live at once"), or the client does. Fill `vendor_disclosure` only for the relationship types `01-rules.md` → "Fair Housing and compliance" allows (ownership or an affiliated business, family or employment, a broker-approved marketing arrangement), in the broker's wording. A referral fee from a settlement-service provider stops the work on that vendor: never written, published or "disclosed".
4. **About.** Home page → About first (the About page reads its photo and numbers), then the About page fields. The About numbers ship as samples without brackets ("18 years in Pinellas", "600+ clients helped", "$250M in homes sold", and their source note "Sample numbers for the template…"). On current template versions the Checklist's About section row flags them; on older sites it doesn't. Replace each with the client's own sourced number or clear it. Hide the Home section if the client has nothing yet.
5. **FAQ answers.** Read every sample answer on each page that has FAQs (Home, Services hub, each service page, Communities hub, Join our team, community pages). Rewrite any answer that doesn't fit the client's state, brokerage or market, following the FAQ rules in `01-rules.md`. The client turns on the row's switch once they've checked them.

## Rules
- Reviews: word for word, with the reviewer's permission and the review's real date and source. Never write, combine, shorten or "improve" one. A review can't be shortened to fit; leave out a review over 450 characters or ask the client which real excerpt the reviewer approved.
- **Reviews from a portal** (Zillow, Google, Realtor.com, Facebook): the reviewer's permission covers showing their words, but the portal's own terms may limit copying review text from its pages (`Pending verification` for each portal). Tell the client, and offer the safer routes: ask the reviewer to send the review to the client directly (then source Email or the portal, with the date it was posted), and link the portal profile with the Online profiles buttons (`reviews_zillow_url`, `reviews_google_url`, `10-business.md`). Never copy reviews in bulk from a portal page. The client decides; record their choice in `testimonial_permission_note`.
- **Choosing which reviews to show** ("only my 5-star reviews") is fine, but the site must not say or suggest it shows all or most reviews. The FTC's consumer review rule (16 CFR Part 465) bars presenting shown reviews as representing all reviews when some were left out because of their rating. So: no average rating, star summary or review count unless it covers every review; no "all reviews" wording. The `/reviews/` page has a "Recent reviews" heading (template, 2026-12-01): tell the client it could read as every recent review, and offer a setting if one changes it, otherwise a change request (`40-extending.md`). Hand questions to `../../specialties/real-estate-compliance.md`.
- **"Write my bio" / "team bio":** ask which one: a person's team member profile (content of their Team post, 100–200 words), the About story (Home page → About and the About page fields), or the Meet the Team page intro. Write from the person's own notes or their existing bio (old site, CRM Profile → Bio), never from scratch.
- People: names, positions, licenses, designations and awards only as the person gives them. No invented numbers ("top 1%", "500 homes sold").
- **Team members who aren't licensed** (an assistant, coordinator or marketing role): a position that doesn't imply a license (never "agent", "Realtor" or "sales associate"), license fields empty, no agent subdomain, no listings or sold-homes searches, and no lead routing for buying or selling. The broker decides what they may do; state rules apply.
- **Rankings, awards and production numbers** ("#1", "Top producer", "$250M sold"): only with the source, who was compared, the measure and the period, written next to the claim or in the source note, and the broker's OK. Production numbers from MLS data follow the MLS's rules for using its statistics. A claim without a source isn't published.
- **Asking for reviews:** ask every client the same way after closing, with the review link from Business → Online profiles (`reviews_google_write_url`, `reviews_zillow_url`). No incentive, no asking only happy clients, and no routing unhappy clients somewhere else (`03-compliance.md` → "Reviews and incentives"). A one-to-one request is a normal message; a request to many clients at once is a send to many (typed confirmation, consent).
- **Reviews with personal data** (a phone number, email, address, or someone else's full name): never publish the personal data. Ask the reviewer for a version without it, or leave the review out; record the approval in `testimonial_permission_note`. The reviewer supplies or approves the corrected text; SI doesn't edit it.
- Stats on About: only numbers the client can back, with the source in `home_about_stats_note`.
- Vendors: only vendors the business approved; ask about any business relationship before leaving `vendor_disclosure` empty; what may go there, and the referral-fee stop, follow `01-rules.md` → "Fair Housing and compliance".
- **Listing story samples** (`37-listing-stories.md`): "[Sample] …" 31604 and 31605 (published) and 31606 (draft), and any other story titled "[Sample]…" (list them live), are samples too; include them in any sample clean-up.
- Deleting: move samples to Trash, not permanent delete, and only with the client's OK. The sample titles say "(delete before launch)": that's the template's reminder, and Trash meets it. Emptying the Trash is permanent: list what's in each Trash first, then only with a typed confirmation (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities", for example `EMPTY TRASH 41 ITEMS`). Clones made before 2026-12-01 ship with items already in the Trash (22 to 41: test pages, older pages, sample posts, old Elementor kits), so a clone's Trash can hold things the client never put there. The template's own Trash was emptied on 2026-12-01. Route and approval for a list of posts: `04-approvals-and-live-saves.md` → "Status changes to a list of posts".

## Samples and lists of posts
The short versions are in `04-approvals-and-live-saves.md` → "Approval and drafts".

**"Replace all the samples": the inventory.** Read each list live first, then work in Checklist order:
| What | Where it's handled |
|---|---|
| Sample team members, reviews, vendors, About numbers | This file |
| FAQ answers on the Services and Communities hub pages | This file → "Where it lives" |
| Sample communities and Clearwater | `31-your-areas.md`. Each rewritten or rebuilt community gets its own saved search: never the sample's ID or an ID already on another published page (`60-buildout-strategy.md` → "2. Community levels: build the area top-down, then deepen where the clients are" ("One page per search")) |
| Starter services and the 2 sample positions | `34-services-and-careers.md`. Starter services aren't samples to trash: rewrite and publish the ones the client offers; a starter the client doesn't offer stays a draft (or goes back to Draft, a live change if it's published). The 2 sample positions are draft samples |
| Listing stories titled "[Sample]…" | `37-listing-stories.md` |
| The 3 sample landing pages | `41-landing-pages-and-guides.md` |
- **Sample or the client's?** A published post whose title or address is a template sample is sample content until the client says it's theirs. Ask before rewriting or replacing it. The samples:
  - `[…]` in the title, or an address such as `community-name-1`, `county-name`, `zip-code`, `building-name`, `collection-name`;
  - the template's sample City page **Clearwater** (`/communities/clearwater/`, at `city-name` before 2026-12-01) and the sample pages inside it, unless the client works in Clearwater and says the page is theirs;
  - the template's three sample landing pages, whatever their titles: `/lp/buyer-consultation/`, `/lp/moving-to-area/` and `/lp/free-home-value/`;
  - the sample terms `[Builder Name]`, `[Office Name]`, `[School District Name]` and its child `[School Name]`, and the city and region terms whose address part is still `city-name` or `region-name` (`31-your-areas.md` → "Fill");
  - Listing stories titled "[Sample]…" (`37-listing-stories.md`), the About numbers ("Fill", step 4, above), and every post this file lists as a sample.
- **"Build and publish" a page that already exists as a published sample:** don't build a second page that competes with it. Offer two routes: rewrite the sample as the client's (a live change, field by field), or set it to Draft and build a fresh draft to preview. Either way, give the page its own saved search: never reuse the sample's ID or an ID already on another published page (`60-buildout-strategy.md` → "2. Community levels: build the area top-down, then deepen where the clients are" ("One page per search")). Changing a published page's title, address (slug) or Located in is a live change too; Rank Math adds a 301 from the old address by itself: read it and report it. For a template sample address changed before launch, offer to move that 301 to the redirect trash (it never had visitors); an address the client's own launched site used keeps its 301 (`35-site-migration.md` → "Changing a published post's address makes a redirect by itself"). If the sample has pages inside it (the sample Clearwater City page), list them first and follow `31-your-areas.md` → "Repurposing a page that has pages inside it": rewrite, move or set each one to Draft with the client's OK, since they keep Clearwater words, titles and Located in.
- **Status changes to a list of posts** (sample team, reviews, vendors to Draft or Trash):
  1. Show the named list for each post type and get approval for that list (more than 10 posts in one request: a typed confirmation, `07-typed-confirmation.md` → "Building the phrase").
  2. Change only those posts in WordPress admin → that post type's list → tick only the listed posts (never the select-all box; clear any list filter first) and count them against the list → **Bulk actions → Bulk edit** (some list screens say **Edit**) → Apply → **Status: Draft → Update**, or **Bulk actions → Move to Trash**.
  3. The same menu holds Rank Math actions (Set to noindex, Redirect, Remove redirection and others): never pick those here.
  4. The same route changes the author of a named list of posts (Bulk edit → Author).
  5. Record each post ID and its old status, then check the affected pages signed out.

  An approved named list of posts isn't a "bulk change" in the SKILL's sense; anything beyond the list is.

## Done when
The Step 3 rows (and Step 2's Common questions) show done, and signed out: `/team/` and each profile show real people; Home, Buy, Sell, Home value and `/reviews/` show only real reviews (or hide); `/vendors/` shows real vendors (or the page is a draft); `/about/` and the Home About section have no `[`…`]` words.
