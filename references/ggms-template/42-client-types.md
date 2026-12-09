# Client types: bilingual, rentals, commercial, recruiting, video, and sites that aren't the template

Facts gathered from the GGMS template and the other reference files, 2026-12-03. Each section says what the template already has, what SI does, and what is `Pending verification`. Rules for every task: `01-rules.md`.

## A site that isn't a GGMS template site
- Check first: `00-how-the-template-works.md` → "Is this a template site?". No Site Settings (Checklist, Business, Compliance, Website, Home page) means it isn't one.
- Then `../../specialties/website-builder.md` owns edits, and they're **drafts only**: no publishing, no live saves, no CRM changes, no typed-confirmation actions. The template files in this folder don't apply, except as general advice.
- Audits, SEO and content advice still work through their own specialties (`../../specialties/website-auditor.md`, `../../specialties/seo-optimizer.md`).
- If the client is moving to the template, that's a migration: `35-site-migration.md`.

## Bilingual sites (for example English and Spanish)
- **What the template has:** **Languages** in Site Settings → Business (`business_languages`, a searchable list of 20 languages; type one that isn't listed). It shows on the Contact page; team members and vendors have the same list. Fill it so visitors and search engines know the business serves them in that language.
- **What it doesn't have:** a multilingual feature, a language switcher or hreflang. GGMS IDX search and property pages stay in English.
- **What SI offers, in order:** `36-client-changes.md` → "A second language (for example Spanish)": a change request to GGMS first, then a few site-only pages in the second language for the most important topics (`40-extending.md`). Never publish machine-translated pages unread; a fluent person the client trusts reviews them, and the broker approves translated compliance wording.
- **Ads and posts in another language** are fine; targeting or excluding people by national origin isn't (`39-off-site-marketing.md`).
- **Fixed English text in the design** (for example some button text): changing it is a fork (`40-extending.md` → section 5). Which strings are fixed is `Pending verification`.

## Rentals and property management
- **What the template has:** Business → **Services you offer** includes Rentals and Property management, and starter service pages can cover them (`34-services-and-careers.md`). A rentals listing section uses a saved search with Property Type **Residential Lease**, where List Price is the monthly rent (`20-crm-saved-searches.md`).
- **Licensing:** property management and rentals can need a separate license or the broker's sign-off in some states. Ask the broker before offering them (`34-services-and-careers.md` → "Compliance").
- **Fair Housing applies in full:** no "no Section 8", "no vouchers", "no kids" or "adults only"; assistance animals aren't pets; screening criteria stated the same way for everyone and only as the broker or property manager gives them (`03-compliance.md` → "Rentals and property management").
- **Leads:** owner enquiries (management) and tenant enquiries are different people. Suggest the service page's form asks which they are, and route each (`21-crm-forms.md`, `22-crm-lead-routing.md`). Whether GGMS IDX shows rental listings in the client's MLS feed is `Pending verification` per MLS.
- **Not covered by the template:** tenant portals, rent payments, maintenance requests. Those are third-party tools linked from the site (`40-extending.md`), never a form plugin.
- **Short-term and vacation rentals:** local rules (permits, minimum stays, HOA and condo limits, taxes) differ by city and county and are the client's to verify; SI writes only what the client confirms, links to the official source and never states or estimates rental income or returns.

## Commercial clients
- **What the template has:** a Commercial service page ships as a draft (on the template: `/services/commercial/`), and the business can tick commercial in its services.
- **Licensing:** commercial work can need a separate license or the broker's sign-off: ask the broker.
- **Listings:** whether the client's MLS feed and GGMS IDX include commercial property types, and which Property Type filter a commercial saved search uses, is `Pending verification` per MLS. Build a test saved search and check it signed out before promising a commercial listings section (`20-crm-saved-searches.md`). Many commercial listings live outside the MLS (LoopNet, CREXi): link to them, never copy their listings onto the site.
- **Fair Housing** covers housing; commercial-only pages still follow the template's writing rules (places, not people) and the brokerage line.
- **Community pages** still work for a commercial client's areas, written for business owners and investors (`31-your-areas.md`).

## Recruiting agents
- **What the template has:** the **Join our team** page (`/careers/`) and the **Careers** post type for open positions, hidden on the Solo business type (`34-services-and-careers.md` → "Careers"). Their form is the Contact page form with the job title filled in (`21-crm-forms.md`); its follow-up sends a job enquiry to the recruiter, not to the sales agents (`23-crm-follow-up.md`, `22-crm-lead-routing.md`).
- **Posting rules:** the role, pay as stated, license requirements and employee or contractor status come from the client; some states and cities require a pay range; no wording that prefers or excludes people by age, sex, race, religion, national origin, disability or family status (`34-services-and-careers.md` → "Careers").
- **Recruiting ads:** a landing page (`41-landing-pages-and-guides.md`) that points to Join our team. Job ads are a restricted category on Meta and Google (no targeting by age, gender or ZIP code, like housing ads); check the platform's current rules before planning targeting (`39-off-site-marketing.md`). Recruiting leads go to the recruiter's routing rule.
- **Measure:** applications by source in the CRM, not page visits (`70-performance.md`).

## Video
Every video place in the template takes a link (YouTube or Vimeo) unless noted; SI never uploads or edits video. Captions help everyone and are worth asking for.
| Where | Field (screen › label) | Notes |
|---|---|---|
| Home page top | Home page › Home page top › Top video | A short, silent MP4 file, 10–30 seconds, under 10 MB; plays behind the headline on computers and tablets. Not a YouTube link |
| Announcement bar | Website › Announcement › Video link | YouTube, Vimeo or an .mp4 link; the picture becomes its cover |
| Community pages | Communities › Photos and video: Video tour link, title, upload date, summary | Feeds the page's `VideoObject` structured data and Rank Math's video sitemap; fill all four (`31-your-areas.md`) |
| Places, builders, school districts, features | The term's Video › YouTube link | A short walk-through of that place |
| Team members | Intro video | Shows under the bio |
| Service pages | How we help › Video | Shows in place of the photo |
| Market reports | Video link | `33-after-launch-and-blog.md` |
| Listing stories | "The film" | Plays only after a tap (`37-listing-stories.md`) |
- Only the client's own videos, or ones they have the right to use. A listing video follows the same authorization as the story.
- Rank Math's video sitemap stays on even while no page has a video; an empty video sitemap isn't a launch blocker (`12-get-found.md`).
- Video files hosted elsewhere (a Vimeo or YouTube account) belong to the client; SI doesn't sign in to them.
- **Podcasts:** the template has no podcast field (`Pending verification` for an audio embed). Publish each episode as a blog post with a link to the episode on the client's podcast host and a full transcript the client supplies or approves, so the content can be read and found in search (`33-after-launch-and-blog.md` → "Write a blog post").
