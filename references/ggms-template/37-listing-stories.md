# Listing stories: a page per home the client markets

Built in the template (2026-12-01; Fill from MLS added 2026-12-02). Field and screen names verified on the GGMS template.

## What it is
- **Post type Listing stories** (`listing_story`), one page per home at `/ls/<address>/`, from pre-market to sold, and the list page **Listing stories** at `/listing-stories/` (at `/ls/` on older template versions; story pages stay at `/ls/<address>/`) (named so since v1.65.0: it's a selection, not every listing the agent has; never call it "our listings" or imply it shows them all). The footer's Buy column links it. Admin: Listing stories → Add Listing Story.
- **Status drives the page** (Status field, terms in Listing statuses `ls_status`): Off market, Coming soon, For sale, Under contract, Pending, Sold, Withdrawn, Expired, Canceled. Each status changes the main button, the contact card and the form (Sold shows the Home value form and "The story behind the sale").
- **Samples** ship on every clone: "[Sample] … (delete before launch)" for sale (31604, published), sold (31605, published) and coming soon (31606, draft). List the stories live first: any title starting "[Sample]" is a sample (the set can grow between versions, for example draft 31634 on 2026-12-02; ask about any story the client doesn't recognise). They're samples (`04-approvals-and-live-saves.md` → "Sample or the client's?"); move them to Trash with the client's OK before launch.

- **The design (v1.65.0):** an editorial page with a full-screen hero, photo mosaic, "The story behind the sale", "Life in <city>", timeline and agent block. Optional photos `ls_feature_photo` and `ls_area_photo`. The display serif is one variable, `--ggms-ls-display`; pointing it at the site's heading font is a fork recorded in Website → Customizations (`40-extending.md` → section 5).
- **Before linking to `/listing-stories/`** (menus, ads, emails): since v1.66.1 the footer's "Listing stories" link hides until at least one story the page lists (Coming soon, For sale, Under contract, Pending or Sold) is published, so visitors aren't sent to an empty page. Links SI or the client add elsewhere don't hide: publish at least one real story first.

- **Media (v1.66.0):** "The film" plays a YouTube or Vimeo link in its own section, loading only after a tap. **Floor plans** (`ls_floorplans`, Photos tab, up to 6): each plan's Title in the Media Library becomes its tab name ("First floor"); the older single Floor plan field still works when the new one is empty. **3D tour:** a Matterport, iGuide, Kuula or Zillow 3D Home link plays inside the page after a tap; other tour links open in a new tab. Use only the client's own or licensed films, plans and tours (the photographer or tour company may own them).
- **Structured data is automatic (v1.66.0):** each story describes itself as a `RealEstateListing`, with an `Offer` only for a For sale home with a public price, and the street address only when the story shows the street. Never add listing schema in Rank Math or by hand.

## Before a story goes live
1. **Only the client's own listings,** or ones they're authorized to market. Under **Authorization (private)**, both switches go on only after the seller has agreed in writing. The edit screen locks Publish until then, but REST, ability, bulk and Quick Edit saves skip that lock: before any publish, read both switches on the story's edit screen in the browser (the private group has REST off, so REST and ability reads don't return them) and stop if either is off. Without the browser, don't publish a story; ask the client to publish it from the edit screen. SI never turns those switches on for the client: the client confirms the seller's written agreement themselves.
2. **Pre-market (Off market, Coming soon) made public** needs the broker's OK under the MLS's rules (`01-rules.md` → "Listings not on the MLS").
3. **Fill from MLS** (the panel at the top of the edit screen): look up the client's own MLS number, check the table, tick the authorization box, fill, then review every field. Reusing MLS remarks and photos on the agent's own page depends on the client's MLS rules (`Pending verification`): ask the broker.
4. **Photos:** the client's own or licensed (`08-when-things-go-wrong.md` → "Photos and files").
5. **Sold story figures** (sale price, percent of list price, days on market with its source, showings, offers, closing date): only with the seller's written OK and as the MLS allows (`01-rules.md` → "Sold data"). Each hides when empty. **An earlier sale price** (what the home last sold for, or "bought in 2019 for…") follows the same rule: the seller's written OK and the MLS's rules for showing past sales. Public records aren't a substitute for that OK; if either is missing, leave it out.
6. **Confidential values** (the seller's reasons, private notes, full address of an unlisted home) go only in the private group: the public group's fields can be read over the REST API even when the page doesn't show them.
7. **Similar homes:** a saved search in `ls_saved_search` (`20-crm-saved-searches.md`); the contact form is the site's Contact form unless the story names its own (`ls_form_id`).
8. Promotional labels ("Just listed", "Price improvement") show only with a matching status and hide after their Show until date.

## Create a story, step by step
1. **Check for a duplicate:** list the stories (signed in, `wp/v2/listing_story?status=publish,draft,pending,private,future&context=edit&_fields=id,title,acf.ls_mls_number`). If one has the MLS number, update it.
2. **From a listing URL on the site,** the MLS number is the last part of the address: `/property/FL/Clearwater-Beach/108-BAYSIDE-DRIVE/33767/TB8570310/` → `TB8570310`.
3. **Check it's the client's listing:** the MLS feed's `listAgentFullName` and `listOfficeName` should match the client's Team members and office. If not, stop and ask: never build a story for another brokerage's listing.
4. **Title** = the street address (it sets `/ls/<name>/`), or a title without the street when the address stays private. Set the address before publishing: a slug change on a published story adds a Rank Math 301.
5. **Fill from MLS** on the edit screen (it takes the MLS number or the listing link, warns when the listing agent and office don't match the client, and can import the photos), which is the route to use. Without the button (for example to check facts before writing), read the same public listings search the site's own search page uses (`POST {apiBaseUrl}/public/listings` with a `listingId` filter, as the page sends it, no key; read only). Write the words fresh from the facts and the agent's notes; don't publish the MLS remarks as they are.
6. **Tabs in order:** Status, Words (Headline, Introduction required), Property, Address (City, State required), Photos and video (Hero photo box, gallery with alt text), Open houses, Timeline, Sold story, Agent and form (Listing agent).
7. **REST writes** (only when the edit screen can't be used: no ability creates listing stories, so this is the one named exception to `02-connections.md` → "Never"; signed-in tab, drafts only, the edit screen preferred): create as `draft`; `ls_status` is the term ID (read `wp/v2/ls_status`: a client site's IDs differ from the template's 866–874); send `null`, not `""`, for empty number fields; later updates send every required field with its current value.
8. **Hand over:** give the client the preview link and say what's left for them: the two authorization switches and Publish (step 1 of "Before a story goes live").

GGMS keeps a fuller internal walkthrough (not part of this Skill); everything SI needs is in this file.

**Photos from the MLS:** on the edit screen, **Fill from MLS → Import photos** copies the listing's MLS photos (1600 px) into the Media Library, adds them to the Gallery in MLS order and sets the Hero photo if it's empty. It needs both ticks: "This is our listing…" and "We own these photos or are licensed to use them on our own website". Only for the client's own listing, and only after the client confirms the photo rights (`08-when-things-go-wrong.md` → "Photos and files"); the client ticks that box, not SI. Afterwards, give each photo alt text saying what it shows (the import writes "Photo N of <address>") and remove any that shouldn't be public.

## Publish and keep it current
- Drafts first; publish with approval (`04-approvals-and-live-saves.md` → "Publishing with approval"). Status changes later (For sale → Under contract → Sold) are live changes: show the old and new status, and keep the price and dates from the MLS.
- Open houses show only on For sale and hide when past; take them down if the open house is canceled. The story's Open houses tab is the default home for the listing's open houses; a landing page is only for an ad or sign-in page (`40-extending.md`).
- A Withdrawn, Expired or Canceled story hides its price and offers a contact button; leave it or set it to Draft with the client's OK.

## Listing presentation
When the client prepares to meet a seller, SI can draft a short section or handout (`../../templates/listing-presentation.md`) on what the site does for a listing: a story page at `/ls/<address>/` with photos, film, floor plans and a 3D tour, a contact form that reaches the agent, and the open houses on the same page.
- Use only the client's real stories (published, with the seller's OK), real figures with their source (`03-compliance.md` → "Sold data") and real reviews shown word for word with permission (`30-replace-samples.md` → "Rules").
- No promises of a sale price, a number of days on market, buyer numbers or results. No "we sell homes faster" claims without a source the broker approved.
- Don't describe the Listing stories page as every listing the agent has.

## Seller update report
A weekly note the agent sends the seller, drafted by SI (`../../templates/seller-update.md`) from numbers it can read:
- **Story page views:** from GA4, for the story's address, if GA4 is connected (`70-performance.md`); name the period and say consent can leave some visits uncounted.
- **Inquiries:** the count of CRM contacts from the story's form this week (counts only, no contact details). A story using the shared Contact page form can't be counted apart from other contact leads: give it its own form (`ls_form_id`) when the client wants this number.
- **Tracking-link clicks:** from the tracking links the client made for the listing's posts and emails (`71-tracking-setup.md` → "Setting up tracking").
- Leave out IDX property page views or saves that SI can't verify. No promises or forecasts; the agent adds showing feedback and their own advice.

## When it goes under contract or sells
1. **Status:** change the story's Status to Under contract, Pending or Sold (a live change: show the old and new status; dates and price from the MLS).
2. **Post:** draft an "under contract" or "just sold" post for the client to publish (`39-off-site-marketing.md` → "Compliance for every post").
3. **Sold price and figures:** only with the seller's written OK and as the MLS allows (`03-compliance.md` → "Sold data").
4. **Open houses:** remove any still listed on the story's Open houses tab.

## Don't
- Don't write rates, payments or incentives on a story (`03-compliance.md` → "Rates, payments and incentives").
- Don't edit the template (31609) or the `/listing-stories/` page (31615) design; look changes go through `40-extending.md`.
