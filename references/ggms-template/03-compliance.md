# Fair Housing and real estate compliance (detail)

The detail behind `01-rules.md` → "Fair Housing and compliance". The short rules there always apply; this file explains them and gives the exact limits. Questions go to `../../specialties/real-estate-compliance.md`, the client's broker and their lawyer.

## First, always
- **Referral fees** from settlement-service vendors (lenders, title, escrow) are never published, "disclosed" or written up: stop and send the client to their broker and lawyer.
- **An affiliated business arrangement** (the client or broker owns part of a lender, title or insurance company) needs its own written disclosure to the consumer at referral. The broker handles it; the site shows only the broker's wording in `vendor_disclosure`. Mention this whenever a client wants to feature a company they or their broker own part of.

- **A compliance gap** (a missing or wrong compliance element, found by SI or reported by the client): record it as one `../../templates/finding.json` with `observed_at`, `evidence`, `freshness`, `owner` and `checklist_step`, show it as a blocker, and route the fix (a setting, a broker question in `../../templates/broker-request.md`, or a GGMS request).
- **Rewards to consumers for referrals** (gifts, gift cards, payments to past clients or friends): only what the state's rules and the broker allow; ask the broker first (`25-crm-past-clients-and-sphere.md` → "Asking for referrals").

## Referral fees (RESPA Section 8)
- Paying or accepting a fee, kickback or anything of value for referring settlement-service business (mortgage lenders, title, escrow, settlement agents, and other settlement services) is generally prohibited, and a disclosure doesn't make it legal.
- If the client says they get a referral fee from a settlement-service provider, or asks SI to say so, stop the work on that vendor: don't write, publish or "disclose" it; tell them to talk to their broker and lawyer first.
- Fees between real estate brokers and agents for referrals (cooperative brokerage) are exempt from Section 8; fees from other kinds of vendors (movers, contractors, stagers) may be governed by state law and brokerage policy: ask the broker before showing any of them.

## Vendor relationships SI may show
(only with the broker's wording): an ownership interest or affiliated business arrangement (which also needs its own written disclosure to the consumer at referral, handled by the broker), a family or employment tie, or a marketing arrangement the broker has approved as compliant. Fill `vendor_disclosure` with that wording; ask about relationships, don't assume there are none. Questions go to `../../specialties/real-estate-compliance.md` and the client's lawyer.

## The template's Vendors disclaimer
(`vendors_disclaimer`, Vendors → Page settings) is sample wording. On current template versions it says the business doesn't accept referral fees from settlement-service providers and describes other relationships on the provider's profile; older sites have a line that can read as if a disclosed referral fee is fine. Either way the broker confirms or rewrites it before launch.

## Rates, payments and incentives
- By default, never write or publish a mortgage rate, APR, monthly payment, down payment amount or percentage, number or length of payments, or finance charge. Under Truth in Lending (Regulation Z, 12 CFR 1026.24) a payment amount, down payment, number or period of payments, or finance charge in an ad triggers full disclosures, and any rate must be stated as an APR.
- Use "Ask a lender about today's rates" instead. The one exception: only if the client's lender supplies complete compliant wording, dated, and the broker approves, may it appear as given.
- Builder incentives and promotions appear only in the builder's current written wording, with its conditions and an "as of" or end date; remove them when they expire.

## Team advertising
the brokerage name appears wherever the team name is advertised (header or logo area, footer, landing pages, ads), as the state's rules and the broker require. On a Team site, check the header and footer show the brokerage name (the footer's license line, or the header brokerage logo setting); if only the team name shows, flag it for the broker.

## Listings not on the MLS
never advertise a listing publicly (a page, Listing story, landing page, post or ad) unless the broker confirms it's on the MLS or allowed under the MLS's rules (NAR's Clear Cooperation Policy generally requires a listing marketed to the public to be submitted to the MLS within one business day; office exclusives aren't marketed publicly). Coming soon and pre-market stories need the seller's written authorization and the broker's OK.

## Sold data
sold prices and days on market show only as the MLS allows: through GGMS IDX's own sold displays, or for the client's own closed sale with the seller's written OK. Rules differ in non-disclosure states and by MLS; ask the broker before adding sold figures anywhere else.

## Commission and compensation wording
never write "free to buyers", "we charge buyers nothing", "the seller pays our fee" or any guaranteed compensation. Compensation is negotiable and buyer agreements are in writing (NAR settlement, 2024); use only wording the broker approves.

## Rentals and property management
Fair Housing applies in full.
- Never "no Section 8", "no vouchers" (source of income is protected in many states and cities), "no kids", "adults only", "perfect for singles or couples", or occupancy limits beyond local law.
- Assistance animals aren't pets (no pet fees or deposits for them).
- State screening criteria the same way for everyone and only as the client's broker or property manager gives them.

## Reviews and incentives
never offer, suggest or write a request that gives anything for a review, or asks only happy clients (review gating). Ask every client the same way; Google and Zillow forbid incentives, and the FTC rule (16 CFR Part 465) bars rewarding positive reviews.

Showing only some reviews ("only my 5-star reviews") is allowed, but the site must not say or suggest it shows all of them: no average, star summary or review count built from the chosen ones (`30-replace-samples.md` → "Rules").

## Edited and AI images
Listing and marketing photos show the home as it is.
- **Label** virtually staged photos and AI edits on the image or in its caption (for example "Virtually staged").
- **Never change material features:** don't remove power lines, change a view, add rooms, replace flooring or hide damage.
- **Follow the MLS's rules** for edited photos; they differ by MLS, so ask the broker.
- **Keep the original** photo next to the edited one, and show it where the MLS or broker requires.
- Some states require a disclosure for altered listing images: ask the broker which rule applies.

## Wire fraud warning
Show a standard notice on the site and in closing emails that the business never sends wiring instructions by email, and to call a known number before wiring money. The wording comes from the broker, word for word; SI doesn't write it as final.

## Sensitive data on forms
never collect a Social Security number, date of birth, bank or card number, government ID, health, immigration or similar data on a site or CRM form. Send those needs to the lender's secure portal.
