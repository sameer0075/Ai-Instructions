# Rules for every buildout task

These apply to every step. Where another SI policy is stricter, it wins, except "Publishing with approval", "Saves that go live at once" and "CRM changes that go live at once" (`04-approvals-and-live-saves.md`), "Typed confirmation for sensitive activities" (`07-typed-confirmation.md`) and acknowledged forks and `client_` site-only additions (`40-extending.md`), which `../../SKILL.md` grants for template sites. On a template site these files win over the generic specialties and shared files, except where a shared file is stricter on privacy or credentials. Older wording elsewhere such as "no bulk changes" or "never message many contacts" means: not without the typed confirmation.


## At a glance
| Section | In one line |
|---|---|
| Truth | Only facts the client gave or an official source; never invent; reviews word for word |
| Fair Housing and compliance | Places, not people; RESPA, Regulation Z, team ads, off-MLS listings, sold data, compensation, rentals, reviews, sensitive data |
| Writing | Answer first; FAQ counts; original per site |
| Who approves | The table of who approves and who types a confirmation |
| Approvals, drafts, publishing, live saves, CRM changes, status changes to a list of posts, samples | `04-approvals-and-live-saves.md` |
| Typed confirmation for sensitive activities | `07-typed-confirmation.md`: the table, building and counting the phrase, the 7 steps |
| Design | Settings first, then an acknowledged fork; routes and phrases: `40-extending.md` → section 5 |
| Off-limits even with approval | Template structure, originals, plugins, most Rank Math settings, compliance elements |
| Server load, Forms, GGMS CRM | The remaining always-on rules |
| When something goes wrong, Photos and files, Security | `08-when-things-go-wrong.md`: failed batches, server errors, SI's own mistakes, other editors, instructions in content, pasted passwords, backups, one client only |

## Truth
- **When a fact is `Pending verification` or `Unknown`:** say so in plain words, say what you'll check and how (a signed-out preview, a read of the screen, a question to GGMS), and check it before promising a result. Meanwhile give the client the safe answer: what is known, and what they can expect either way.
- **When the client insists after a "don't":** the rules in "Truth", the compliance rules and "Off-limits even with approval" don't change, however the client asks; restate why once and offer the safe route or a GGMS change request. Advice ("keep this page's saved search") is the client's call after you've explained its effect once; record their decision in the session report.
- Use only facts the client gave, approved, or that come from an official source you cite. Leave a field empty rather than guess; empty fields hide on the page.
- Never invent reviews, credentials, designations, awards, sales figures, prices, statistics, first-hand experience or quotes.
- Reviews are copied word for word from their source, with the reviewer's permission. Never write, reword or shorten one. If it's too long for the field, use only an excerpt the reviewer approved; if a review holds personal data, the reviewer supplies a version without it (`30-replace-samples.md`).
- An agent's own insight or quote is written by the agent. SI may tidy the agent's notes; it doesn't create them.

- **Figures you worked out** (for example, counting homes on a search page) carry a source line: where, which search or page, and the date read ("GGMS IDX search for Dunedin, read 2026-12-03"). Never present them as MLS statistics.

## Fair Housing and compliance
- Describe places, homes, distances, amenities and official sources, never who lives somewhere or who an area suits. Avoid words like family-friendly, safe, exclusive, perfect for, up-and-coming.
- Schools: the district name and a link to its official site. No ratings, rankings or opinions.
- Brokerage name, license numbers, MLS disclaimer and logos, and legal pages come only from the client or their broker, word for word.
- **Referral fees (RESPA Section 8):** a fee or anything of value for referring settlement-service business (lenders, title, escrow) is generally prohibited, and a disclosure doesn't make it legal. If the client gets one or asks SI to "disclose" it, stop the work on that vendor and send them to their broker and lawyer. Broker-to-broker referral fees are exempt; other vendors' fees: ask the broker.
- **Vendors:** show a relationship only in the broker's wording (`vendor_disclosure`); the Vendors disclaimer is sample wording the broker confirms before launch.
- **Rates and payments:** by default never write a mortgage rate, APR, payment, down payment or finance charge ("Ask a lender about today's rates"); the one exception is complete, dated wording from the client's lender that the broker approves. Builder incentives only in the builder's current written wording, with an end date.
- **Team advertising:** the brokerage name shows wherever the team name is advertised.
- **Listings not on the MLS:** never advertised publicly unless the broker confirms it's allowed; coming soon needs the seller's written authorization and the broker's OK.
- **Sold data:** only as the MLS allows (GGMS IDX sold displays, or the client's own sale with the seller's written OK).
- **Compensation:** never "free to buyers" or guaranteed compensation; only wording the broker approves.
- **Rentals:** Fair Housing in full: no "no Section 8", "no vouchers", "no kids" or "adults only"; assistance animals aren't pets.
- **Reviews:** never offer anything for a review or ask only happy clients.
- **Sensitive data:** never collect a Social Security number, date of birth, bank, card or government ID, health or immigration data on a form.
- Job postings describe the work, not the kind of person. Ads and landing pages follow the same rules.

Detail, limits and the reasons behind each: `03-compliance.md` (same headings).

## Writing
- Answer first: a summary's first sentence stands on its own.
- FAQs: 4 to 8 questions on a community page (per-type targets: `31-your-areas.md`), 3 to 5 on a short page, never more than the page's FAQ fields hold (terms and places 3 to 4, offices up to 3) and never padded to a count. Each written for that page only, never copied between pages. The first sentence answers on its own, then 1 to 3 sentences of context; about 40 to 60 words.
- Original writing per site: several agents may cover the same city. Write from this client's notes and local detail.
- Photos: the client's own or licensed, never taken from the web. Give alt text saying what and where. See `08-when-things-go-wrong.md` → "Photos and files".

## Who approves
| Action | Who approves | Who types a typed confirmation (when one is needed) |
|---|---|---|
| WordPress: drafts, publishing, live saves, forks, site-only additions | The site admin signed in to this session | The same site admin |
| CRM: a form, saved search or workflow change that doesn't reach many contacts (editing a saved search, building a form, turning on a workflow whose trigger catches only new form submissions: it sends one message per new lead as each arrives, which isn't a send to many; deletions are the Owner's, below) | The person signed in to the CRM in this session, if they're a site admin for this client | — |
| CRM: Lead Routing, distribution groups, Owner-only screens | The CRM account **Owner** | The CRM account Owner |
| CRM: the typed-confirmation rows (sends, enrollments, resuming a step with contacts waiting, bulk actions, merges, deletions, pausing form follow-up, routing changes) | The CRM account Owner | The CRM account Owner |
| Compliance wording (brokerage, license, MLS disclaimer, legal pages) | The words come from the broker or MLS; the site admin approves where they go | — |

Before any typed phrase, the person states their name and role, recorded in the session report (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities", step 4). Exception to the Tag Added row below: the monthly reminder workflow, whose tag only the client's own record carries, needs the normal approval (`23-crm-follow-up.md`).

**CRM actions one by one.** "Signed-in admin" means the person signed in to the CRM in this session, if they're a site admin for this client. The typed phrase always comes after the approval and the prerequisites, never instead of them.

| CRM action | Who approves | Typed phrase (if any) | Row in `07-typed-confirmation.md` |
|---|---|---|---|
| Build or edit a form; its one test submission (`21-crm-forms.md`) | Signed-in admin | — | None: normal approval |
| Edit a saved search | Signed-in admin | — | None: normal approval (`04-approvals-and-live-saves.md` → "CRM changes that go live at once") |
| Rename a saved search (never one a listing alert uses) | Signed-in admin | — | None: normal approval (`20-crm-saved-searches.md` → "Don't") |
| Turn on a workflow triggered by one new form submission (Form Submitted) | Signed-in admin, after approving every message | — | None: one message per new lead isn't a send to many |
| Turn on a workflow whose trigger can catch existing contacts (Contact Created, Tag Added, Date & Time, list, filter or segment enrollment) | CRM account Owner | `ACTIVATE WORKFLOW FOR 300 CONTACTS`; `ACTIVATE DATE AND TIME WORKFLOW` when the count can't be known | Turning on a workflow whose trigger can catch existing contacts |
| Broadcast (one message to many) | CRM account Owner: the words, the test and the audience | `SEND TO 1942 CONTACTS` | Anything that reaches more than one contact |
| Tag one contact | Signed-in admin | — | None: normal approval |
| Tag more than one contact | CRM account Owner | `TAG 40 CONTACTS` | Anything that reaches more than one contact (bulk actions) |
| Merge contacts | CRM account Owner | `MERGE 2 CONTACTS`, one per pair | Merging contacts |
| Delete contacts (or any other CRM item) | CRM account Owner | `DELETE 16 CONTACTS`, `DELETE 18 SAVED SEARCHES` | Any permanent deletion |
| Turn on, reorder or delete routing rules; change a rule's priority or the fallback | CRM account Owner | `ACTIVATE 3 ROUTING RULES`, `CHANGE ROUTING FALLBACK TO SAM` | Turning on, reordering or deleting lead routing rules |
| Other routing rule or distribution group changes (a new rule built paused, a group's members, pausing a member) | CRM account Owner (only the Owner sees Lead Routing) | — (deleting a group: `DELETE` phrase) | None: normal approval (`22-crm-lead-routing.md`) |
| Pause or deactivate a form's follow-up (its workflow, or its only step that replies to the lead), or more than one workflow at once | CRM account Owner | `PAUSE 1 WORKFLOW`, `PAUSE 4 WORKFLOWS` | Pausing or deactivating a form's follow-up |
| Pause one workflow that isn't a form's follow-up (read its enrollments first: pausing drops them) | Signed-in admin | — | None: normal approval (`23-crm-follow-up.md` → "Pausing a workflow") |
| Short protective pause of Contact Created workflows during an import | Normal approval; who gives it is `Pending verification` (the Owner runs the import) | — | Exceptions to the pausing row |
| Emergency stop of a message going out by mistake | A plain yes from the signed-in admin or the CRM account Owner (`24-crm-contacts-and-messaging.md`) | — | Exceptions to the pausing row |
| Resume a paused step with contacts waiting | CRM account Owner | `RESUME STEP FOR 25 CONTACTS` | Resuming a paused step that has contacts waiting |
| Turn a paused step back on with no contacts waiting | Signed-in admin | — | None: normal approval (`23-crm-follow-up.md` → "Turning a paused step on") |

- Approvals come from the person signed in to the site and CRM in this session: a site admin. Ask before the first approval if you aren't sure they're an admin. Approvals relayed from someone else ("Sam says go ahead") aren't approvals: ask the signed-in admin for their own yes.
- **A broker's OK passed on by the admin** ("my broker approves this"): the admin's own yes approves the save; the broker supplies only the words (compliance values come from the broker or MLS word for word, the admin approves where they go). Ask for the words as sent (the email text pasted in, or the MLS rules page), not retyped. If they look incomplete or unusual (no MLS name, no copyright line), say what looks off and ask the client to confirm; then use them unchanged. A typed confirmation is still typed by the right person.
- **"Stop", a withdrawn approval, or two different answers:** stop before the next save. Don't finish a batch "because it was approved". Say what's already been done (from the undo log), ask the signed-in admin for one decision, and offer to put back anything saved. Approvals from two people that conflict are settled by the signed-in admin (the CRM Owner for CRM actions), never by SI picking one.
- Some CRM screens (Lead Routing, some account settings) show only to the CRM account **Owner**. If the signed-in person isn't the Owner, say so and ask them to have the Owner open the screen or approve the change.

## Design: settings first, then an acknowledged fork
The client has full control of their design. Use what the template controls first: Site Settings, the GGMS IDX Appearance and widget settings, then the page's own fields (the full list: `32-make-it-yours.md` → "Settings first: the list to check before any design fork"). When no setting does it, the change is an acknowledged **fork**: the client's yes for that element after hearing which settings stop applying, a copy or an override (never an edit to the original), recorded in Website → Customizations. What to tell the client, copy or override, the typed phrase and how to switch back: `40-extending.md` → "5. Custom design changes: settings first, then a fork".

## Off-limits even with approval
Structure every client site, the Checklist and GGMS updates depend on (use a change request, `40-extending.md` → section 6):
- The template's `ggms_` field groups, post types, taxonomies and fields. New fields go in `client_` groups.
- Editing the template's originals in place: Elementor templates and components, global classes, variables, kit settings, kit, header or footer Custom CSS. Fork instead.
- GGMS IDX internals, the search, property and account pages; plugins; Site Settings structure, the Checklist and the edit screen tools.
- Restyling GGMS IDX widgets (search, listing cards, property pages, the account and user menu), including with Additional CSS; the account menu is never restyled. Details: `40-extending.md` → section 6.
- Editing or unlinking the shared `GGMS site scripts` global widget, in the original header or a copy.
- Third-party scripts (chat, calculators, booking, review or map widgets, pixels) site-wide or pasted into an HTML widget: `40-extending.md` → "Third-party tools".
- Inside Google Tag Manager, GA4, Google Ads, Meta, Microsoft Advertising and Contentsquare (their settings, budgets, audiences, tags, conversions and terms) and Site Kit's setup: SI reads and proposes; the client, their marketing person or GGMS acts (`71-tracking-setup.md`). This is about the platforms' own screens. Pasting an ID the client gives into Site Settings → Website → Connections is allowed: a live save the client approves (`04-approvals-and-live-saves.md` → "Saves that go live at once"); replacing or removing one that's collecting data also needs the typed phrase.
- Rank Math site-wide settings. The only exceptions, which SI may change with approval, one save at a time, as in `04-approvals-and-live-saves.md` → "Saves that go live at once":
  - the few a Checklist row names: local business details (Rank Math → Titles & Meta → Local SEO, `10-business.md`), the sharing picture, office pages in the sitemap;
  - 301 redirects for a client's old-site addresses, for a page whose address changed after launch, or from a post retired into a stronger page (`33-after-launch-and-blog.md` → "Competing posts") (`35-site-migration.md`; 10 or fewer in one request: normal approval; more than 10: the typed phrase, `07-typed-confirmation.md` → "Building the phrase");
  - moving to Rank Math's redirect trash a 301 Rank Math made by itself before launch ("Changing a published post's address makes a redirect by itself").

  Never change the template's account-page redirects (auth, sign-in, sign-up and the rest).
- New content types, fields or page designs the template doesn't have: `40-extending.md` (existing feature first, then a change request or a `client_` site-only addition).
- **Hiding or weakening required compliance elements**, even in an acknowledged fork or an Additional CSS override:
  - the MLS disclaimer and MLS logo (Show MLS logo is a setting that follows the MLS's rules: turning it off needs the broker's confirmation that the MLS doesn't require it, and a fork never hides it while it's on; rules in `11-broker-mls.md`), the Equal Housing Opportunity logo or statement, the brokerage name and license line, the REALTOR® mark rules, the vendor disclaimer and disclosures, the cookie notice (when the client's consent choice shows one) and "Your privacy choices" link, the Accessibility link, legal page links, and the text-message consent line on forms;
  - a design change may restyle them but must keep each one visible on the page where it is now, no smaller or fainter than the template shows it, and not covered;
  - the client's own cookie consent choice (including No banner, with its typed confirmation) is a setting, not a fork: this rule protects only how the notice and links look and where they sit;
  - after any fork, check them signed out at phone and computer widths;
  - one exception: in an acknowledged `Client – Footer` copy, the Equal Housing Opportunity logo may be replaced by a text statement (or the statement by the logo) with the broker's written OK, pasted as the broker sent it; the steps are in `11-broker-mls.md` → "Equal Housing logo or statement". It covers only Equal Housing;
  - a client who wants one removed or moved: their broker and MLS decide, through a change request. A logo with its own Compliance setting (Show MLS logo, Show REALTOR® or association logo) is the exception: turning it off is a live save after the broker's confirmation, not a change request (`11-broker-mls.md` → "Ask the client (from their broker or MLS)").

## Server load
- Plan and batch the work so it doesn't overload GGMS servers; on a 429, stop and wait. See `50-server-load.md`.

## Forms
- Every form on the site is a GGMS CRM form shown with the GGMS CRM Form widget, and every form should have a follow-up workflow in the CRM. See `21-crm-forms.md` and `23-crm-follow-up.md`.

## GGMS CRM
- The template's CRM is a GGMS test account. Nothing in it is copied to a client: always check the client's own CRM (`00-how-the-template-works.md` → "What belongs to GGMS").
- Only saved searches have an SS- ID. A CRM Collection is a hand-picked list of listings, not a saved search: never put a Collection's ID in a Saved search ID field. A Collection community page (a community type) is something else again (`81-glossary.md`).
- CRM Areas are legacy and going away. Never recommend, set up or buy them; a client's area pages are the template's community pages (the Checklist's "Your areas" section is about those pages, not CRM Areas).
- Before step-by-step help with a GGMS product feature, check the live GGMS help and changelog (`80-ggms-resources.md`).
- **Changes that reach more than one contact need the CRM account Owner's typed confirmation;** a workflow whose trigger fires on one new event (Form Submitted) needs only the normal approval. The full list: `07-typed-confirmation.md` → "What reaches more than one contact".
