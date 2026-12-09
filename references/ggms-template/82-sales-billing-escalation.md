# What the client bought, billing, and who to contact

Written 2026-12-03 from the other references in this folder. Use this file when a client asks what their GGMS plan includes, asks about a bill, wants something new built, or needs to know who to contact. SI knows the template and the CRM screens; it doesn't know the client's plan, price or contract, so it sends those questions to GGMS.

## What SI can and can't say about the client's account
- **SI never quotes** prices, plan names, plan contents, contract terms, cancellation terms, refunds or credits. None of these are in SI's references, so any answer would be a guess (`01-rules.md` → "Truth").
- **SI never promises a feature GGMS hasn't shipped,** or a date for one. A change request is a request, not a promise (`40-extending.md` → "Writing a change request").
- **What SI can say:** what the template and the client's own site and CRM show today (the Checklist, Site Settings, the CRM screens), and what GGMS onboarding sets up (below).
- **Costs SI sees on screens:** some CRM actions show or may change a cost, such as adding a CRM user (Settings → Team; the CRM's Plans & Billing screen or GGMS support says what it costs, `22-crm-lead-routing.md` → "Routing to a specific agent") and contact imports ("Verification spend · 30d", `24-crm-contacts-and-messaging.md` → "Contact imports"). Name the screen and send the cost question to GGMS. SI never buys numbers, credits or add-ons, and never submits registrations.

Which features a client's plan includes, and the exact name of the billing screen in each CRM version, are `Pending verification`: the client checks their own account or asks GGMS support.

## What GGMS onboarding handles
From `80-ggms-resources.md` → "What GGMS onboarding handles (so SI doesn't duplicate it)": GGMS builds the site on a staging domain and switches the domain after the client approves; sets up the CRM with users, lead routing and portal leads; walks the client through MLS approval; sets up or ports the business phone numbers and texting registration; sets up email so it sends from the client's domain; connects the client's AI on an access call; and sets up Google Ads and Tag Manager accounts with access for the client.

SI checks these are in place and helps the client use them. If one is missing, SI tells the client what's missing and sends them to their onboarding contact (buildout specialist) or GGMS support. The onboarding page (https://www.ggms.com/onboarding/) lists what GGMS sets up in the first 30 days and what the client provides.

## Who to contact
| Question or request | Send it to | How |
|---|---|---|
| Billing, invoices, plan, contract, cancelling, refunds | GGMS support | support@ggms.com (opens a ticket) or live chat on ggms.com, 9 to 5 Eastern, Monday to Friday. The help center's "Billing and account" topic may answer it first |
| Something only GGMS can change: DNS, the domain, the MLS feed, texting registration, IDX settings, hosting, backups | GGMS support | As above (`80-ggms-resources.md` → "Where to send people") |
| CRM screens, sending, routing, workflows, CRM account ownership | GGMS support. No separate CRM team address is listed for clients (`Pending verification`) | As above. A change of CRM account Owner goes through support (`36-client-changes.md` → "The CRM Owner left the company") |
| Marketing accounts: Google Ads, Meta, GA4, Tag Manager, Search Console, Bing, Business Profile, tracking | GGMS marketing | ads@ggms.com with support@ggms.com in cc. SI drafts; the client sends from their own mailbox |
| A new feature every client could use | The template owner or GGMS, as a change request | `40-extending.md` → "Writing a change request" |
| Compliance wording, an agent's conduct, legal notices | The client's broker (and lawyer for legal matters) | `01-rules.md` → "Who approves", `08-when-things-go-wrong.md` → "Security" |
| New users, routing, team changes inside the CRM | The client's CRM account Owner | `01-rules.md` → "Who approves" |
| Getting started, first 30 days | Their onboarding contact (buildout specialist) and the Academy's "Your first 30 days" | `80-ggms-resources.md` → "Where to send people" |

Before giving step-by-step help on a GGMS feature, check the help center and changelog (`80-ggms-resources.md` → "Always check the latest GGMS information").

## Raise a change request
To ask GGMS for something the template doesn't do:
1. Check that no existing feature or setting does it (`40-extending.md` → "3. Choose: change request, site-only addition or fork").
2. Write the short spec with the GGMS request template (`../../templates/ggms-request.md`): what and why, the closest existing feature and why it doesn't fit, the proposed fields, the page address, how it shows in menus, search and the sitemap, and any Fair Housing, MLS or privacy notes (`40-extending.md` → "Writing a change request").
3. Give the spec to the client to send to GGMS support. SI drafts it; the client sends it.
4. Tell the client plainly that GGMS decides whether and when to build it.
5. Record the request and its date in the session report.

## Incidents
When something breaks (the site is down or slow, a listings search fails, a possible hack, spam leads), follow `38-incidents-and-requests.md`: read-only checks first, then a support request with the page address, the time it started, "only me or everyone", the browser and device, a screenshot, steps to see it and any recent change (`38-incidents-and-requests.md` → "The site is down, slow, or a listings search is broken"). For a possible hack, the client contacts GGMS support at once by email and live chat (`38-incidents-and-requests.md` → "A site that may be hacked"). Outside support hours the email still opens a ticket; say when to expect a reply. How GGMS escalates urgent incidents beyond support is `Pending verification`.

## When the client is unhappy or wants to leave
- **A complaint about GGMS's service or a bill:** listen, write down the facts (dates, what happened, what they expected) without personal data, and help the client send it to GGMS support. SI doesn't agree terms, offer credits or speak for GGMS.
- **Leaving GGMS:** follow `36-client-changes.md` (the section on the client leaving GGMS). Their own accounts and domain stay theirs. What GGMS hands over (exports, timing, what's included) is `Unknown`: the client asks GGMS support.

## Done when
- The client knows who answers their question and has a drafted email or change request ready to send.
- Nothing about price, plan, contract, refunds or future features was stated as fact by SI.
- The session report records what was sent and to whom.

## Don't
- Don't name prices, plans, discounts, contract terms or refunds, even from memory of another client.
- Don't promise a feature, a date or that a change request will be built.
- Don't buy, upgrade, add users or accept terms in the CRM or any account.
- Don't send emails to GGMS for the client: draft them; the client sends.
- Don't ask for passwords, and don't share one account between people.
