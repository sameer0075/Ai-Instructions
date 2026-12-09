# Services and careers

Field names and templates verified on the GGMS template, 2026-11-24 (services) and 2026-11-29 (careers). Check live before relying on the lists below.

## Services
### What ships
- Every service is a **Services** post at `/services/<name>/`, built from one shared template (Theme Builder single 29384; 29404 for Home valuation's form layout; 30463 when the service has homes for sale). **Published = on the site, Draft = off.**
- **Starter services** ship on every clone, and the set changes between template versions: 11 on 2026-11-24 (Buying, Selling, Home valuation, Rentals, Property management, New construction, Relocation, Luxury homes, Commercial, Investment property, Land), 14 on 2026-12-01 (adding Downsizing, First-time buyers and VA home loans), with only 3 published that day. Always list them live first (`02-connections.md` → Pathways, type `service`).
- **Never create a duplicate.** "Add 10 services" starts with the starter list: rewrite and publish the ones that match (drafts: `acf/update-service`, then publish with approval; published: a live change), and create only services that aren't there (`acf/create-service`).

### Fields and settings
- Card icon (`svc_icon`, 15 icons) shows on Home "Our services" and `/services/`. A new icon needs a template change (change request).
- **Services → Service order** sets the order of the cards (live at once: show it first). Starter services can share an order value, so save the order the client wants.
- **Homes for sale:** fill the service's Saved search ID (`svc_saved_search_id`) or Search filters (`svc_search_params`) and the heading (`svc_listings_title`); the edit screen sets the "With homes for sale" layout itself. Never assign Service page layout terms by hand. An ability save must be checked in the preview (the edit-screen script sets the flag: `Pending verification` over MCP).
- FAQ: 3–5 questions per service page, written for that service (`01-rules.md` → "Writing"); the FAQ section outputs `FAQPage` itself.
- The Services hub FAQ answers are samples to rewrite (`30-replace-samples.md` → FAQ answers).

### Compliance
- Offer only services the business is licensed for. Property management, rentals, commercial and land can need a separate license or a broker's sign-off in some states: ask the broker.
- Mortgage, title, insurance or other partner services: describe them as referrals, with `vendor_disclosure` on any vendor with a business relationship (RESPA). Never imply the business makes loans.
- Hand questions to `../../specialties/real-estate-compliance.md`.

## Careers
- **Join our team** page (`/careers/`, page 31280) and the **Careers** post type (`/careers/<position>/`). Hidden on Solo business type.
- **2 sample positions ship as drafts, never published:** "Buyer's agent" (31368, commission) and "Transaction coordinator" (31369, salary range), with `[City Name]`, `[Area]`, `[State]` placeholders. Rewrite one for a real opening (drafts: no live change) instead of creating a duplicate; leave unused samples as drafts.
- Add a position: Careers → Add position. When it's filled, set it to Draft. Positions saved over REST or an ability may miss hidden fields the edit screen fills (`Pending verification`): prefer the edit screen.
- **What a posting says comes from the client:** the role, duties, pay as they state it, license requirements, and whether it's an employee or independent-contractor role (most agent roles are contractors; never decide it). Some states and cities require a pay range in postings, and equal-opportunity wording is common: ask the client and their broker or lawyer, and hand questions to `../../specialties/real-estate-compliance.md`. No wording that prefers or excludes people by age, sex, race, religion, national origin, disability or family status ("young", "energetic team of guys").

## Done when
- No duplicate services or positions; each published service and position has its own words, FAQ and order.
- Services with homes show matching listings in the preview.

## Don't
- Don't create a service or position that already exists as a starter.
- Don't edit the service templates (29384, 29404, 30463); look changes go through `40-extending.md`.
