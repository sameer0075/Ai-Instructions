# Quick index: what the client says → what to read

Find the client's words, then read the files in the order given (fewest first). Rules for every task are always `01-rules.md`; this index doesn't repeat them. Sorted by where the client is: getting started, building, launching, running the site, growing, and when something goes wrong.

## Getting started
| The client says | Read, in this order |
|---|---|
| "Set up my site", "where do we start?" | `05-first-session.md`, then `60-buildout-strategy.md`. Often missed: ask about ideal clients by need, price range and reason to move, never by family status, age, religion, race, national origin, sex or disability (`05-first-session.md` → step 3 of the opening questions). |
| "I just want more leads", "I don't know where to start" | `05-first-session.md`, then `60-buildout-strategy.md` |
| "Is this a GGMS site?", "how does the template work?" | `00-how-the-template-works.md` |
| "How does everything fit together?", "what's on my site?" | `27-site-and-crm-map.md` → "Site structure map" |
| "Connect to my CRM / WordPress", "it asks me to sign in again" | `02-connections.md`. Often missed: when the WordPress session expires, go back to the CRM's Websites screen and click Edit in WordPress again; never ask for a password (`02-connections.md` → "When WordPress asks to sign in again") |
| "We're a team / brokerage / several offices" | `06-teams-and-brokerages.md`, `22-crm-lead-routing.md` (the proposal: `../../templates/routing-plan.md`) |
| "Fill in my business details", "my license line", "MLS disclaimer" | `10-business.md`, `11-broker-mls.md`, `03-compliance.md` |
| "Change my business name" | `10-business.md` → "Fill". Often missed: Website → Branding is a live save (`04-approvals-and-live-saves.md` → "Saves that go live at once"); after it, check the Checklist's **Business name** row (`10-business.md` → "Done when"). A rebrand or new brokerage: `36-client-changes.md` |
| "Turn off the MLS logo", "Equal Housing text instead of the logo" | `11-broker-mls.md` → "Ask the client (from their broker or MLS)" (the MLS logo row), `11-broker-mls.md` → "Equal Housing logo or statement" |
| "Who is my ideal client?", "which areas first?", "what should I build?" | `60-buildout-strategy.md`. Often missed: ask about ideal clients by need, price range and reason to move, never by family status, age, religion, race, national origin, sex or disability (`05-first-session.md` → step 3 of the opening questions). |
| "Move my old website over" | First, if the client keeps the old domain but doesn't move it here, ask GGMS whether it can also be connected to this site, so the redirects live in Rank Math here (`35-site-migration.md` → "5. 301 redirects"). Then `35-site-migration.md` from the top |
| A rental, commercial, recruiting, bilingual or video-heavy business; a site that isn't a GGMS template | `42-client-types.md` |

## Building
| The client says | Read, in this order |
|---|---|
| "Replace the samples", "add my team / reviews / vendors" | `30-replace-samples.md` |
| "An unlicensed team member", "add my assistant to the team page" | `06-teams-and-brokerages.md` → "3. Put the people on the site", `30-replace-samples.md` → "Rules" |
| "Change a page's address", "rename a page" | The "First, always" note at the top of `30-replace-samples.md` or `31-your-areas.md`, then `35-site-migration.md` → "Changing a published post's address makes a redirect by itself". Often missed: Rank Math adds a 301 by itself; before launch, offer to move it to the redirect trash; after launch, keep it |
| "Add my communities / neighborhoods / ZIP codes / schools / builders" | `31-your-areas.md`, `20-crm-saved-searches.md` |
| "Show listings on this page", "edit my saved search" | `20-crm-saved-searches.md` |
| "Change the look / header / colours / layout", "move the search map" | `32-make-it-yours.md`, then `40-extending.md`. Often missed: a header layout change, or height together with a layout change, needs a `Client – Header` copy that keeps the hidden value slot, every value span and the `GGMS site scripts` widget; height alone is an override (`40-extending.md` → "When nothing controls it: a fork"). When every client would want the change, also offer a GGMS change request. Design recommendations go in the session report under "Recommendations and plans handed over" (`../../specialties/website-design-expert.md`) |
| "Change my fonts", "use my brand font" | `32-make-it-yours.md` → "Settings first: the list to check before any design fork" (GGMS IDX → Appearance font lists), then `40-extending.md` → "5. Custom design changes: settings first, then a fork" for a font no list offers |
| "Add a video", "a video at the top of my home page" | `42-client-types.md` → "Video". Often missed: the home page top video is a short, silent MP4 file (10–30 seconds, under 10 MB), not a YouTube link |
| "Add my services", "post a job opening" | `34-services-and-careers.md` |
| "A page for my listing" | `37-listing-stories.md` |
| "Ad landing page", "free guide download" | `41-landing-pages-and-guides.md`, `71-tracking-setup.md` |
| "Send this landing page's leads to one agent" | `41-landing-pages-and-guides.md` → "Routing the leads" (a Lead Routing rule on `utm_content` `agent-<team member page name>`, Owner only), `22-crm-lead-routing.md` → "Routing to a specific agent" (the agent must be a CRM user first) |
| "Add an open house", "open house sign-in" | Decision: the client's own listing with a Listing story → the story's Open houses tab; an ad page or a sign-in form for it, or an open house with no story → a landing page; never a form widget on a template. `37-listing-stories.md` → "Publish and keep it current" (the story's Open houses tab is the default home), `41-landing-pages-and-guides.md` → "Which one to use" (a landing page only for an ad or sign-in page), `21-crm-forms.md` for the sign-in form |
| Any CRM task (forms, workflows, saved searches, collections, routing) | Often missed: the template's CRM is a GGMS test account, and nothing in it is copied to the client. Always read the client's own CRM first (`00-how-the-template-works.md` → "What belongs to GGMS") |
| "Add a form", "where do leads go?" | `21-crm-forms.md`, `23-crm-follow-up.md`, `22-crm-lead-routing.md` |
| "What does my site need in the CRM?", "is my CRM ready for the site?" | `27-site-and-crm-map.md` → "What the site needs from the CRM", then `27-site-and-crm-map.md` → "Before trusting the CRM" |
| "Something the template doesn't have" | `40-extending.md` |
| "Add an events calendar", "add a new field" | `40-extending.md` → "3. Choose: change request, site-only addition or fork", then `40-extending.md` → "4. Site-only additions: the rules" (a field on a template type: "Adding fields to a template type" there). One event or seminar: `41-landing-pages-and-guides.md` → "Events and seminars" |
| "Can you publish / save / delete this?", "why do I have to type that?" | `04-approvals-and-live-saves.md` → "Action cards (each action in one place)", `07-typed-confirmation.md` |

## Launching
| The client says | Read, in this order |
|---|---|
| "Go live", "connect my domain" | `14-launch.md`, `12-get-found.md` |
| "Page titles", "Google", "Search Console", "Business Profile" | `12-get-found.md` |
| "Google Business Profile", "profiles for my agents or offices" | `../../specialties/local-presence.md` → "Google Business Profile", then `72-give-ggms-access.md` → "Give GGMS access" |
| "Schema", "structured data", "FAQ schema" | `12-get-found.md` → "FAQ schema is automatic", then `../../specialties/seo-optimizer.md` |
| "ChatGPT / AI answers don't mention me" | `13-ai-search.md` |
| "Set up Google Analytics / Tag Manager / Pixel", "before I run ads" | `71-tracking-setup.md`, `41-landing-pages-and-guides.md` → "Before ads point at the page" |
| "Give GGMS access to my accounts" | `72-give-ggms-access.md` → "Give GGMS access". Often missed: both **support@ggms.com** and **ads@ggms.com**, at each platform's level (GA4 Administrator, Search Console Full); the client stays the owner; record which accounts are done in the profile's `buildout.connections` |

## Running the site
| The client says | Read, in this order |
|---|---|
| "A new lead came in", "draft a reply", "who do I call today?" | `24-crm-contacts-and-messaging.md` → "Working your leads (day to day)" |
| "Stay in touch with past clients", "home anniversaries", "ask for referrals", "client appreciation event" | `25-crm-past-clients-and-sphere.md`, then `../../specialties/relationship-marketing.md` |
| "Follow up my sign-ups / registrations / showing requests" | `23-crm-follow-up.md` → "Leads that don't come from a CRM form" |
| "Drip for old leads", "long-term nurture", "leads not ready yet" | `23-crm-follow-up.md` → "Long-term nurture and older leads", then `24-crm-contacts-and-messaging.md` → "Contact imports" for consent |
| "Send homes to this lead" | `24-crm-contacts-and-messaging.md` → "Listing alerts" |
| "Delete duplicates", "merge contacts" | `07-typed-confirmation.md` → "Typed confirmation for sensitive activities" (the merging row), `04-approvals-and-live-saves.md` → "Approval and drafts", `24-crm-contacts-and-messaging.md` → "What SI does and doesn't do" |
| "Export my contacts", "send my assistant the contact list" | `08-when-things-go-wrong.md` → "Security", `24-crm-contacts-and-messaging.md` → "Exports" |
| "Email my whole list", "newsletter", "import contacts" | `24-crm-contacts-and-messaging.md`, `07-typed-confirmation.md`, `26-email-sending.md` |
| "Write a blog post", "market update", "add a writer" | `33-after-launch-and-blog.md`. Often missed: a market report's community (`mr_community`) must be the client's own page, not a sample (`33-after-launch-and-blog.md` → "Market reports, not market update posts"), and list-to-close time is labelled "Median days to sell (list to close)", never "days on market" |
| "Social posts", "reply to a review", "Business Profile post", "plan ads", "holiday campaign", "ad budget" | `39-off-site-marketing.md` |
| "Listing presentation", "seller update", "just sold", "under contract" | `37-listing-stories.md`. Often missed: no ability creates or edits listing stories, so changes go through the client's edit screen in the browser; REST drafts are the one named exception (`37-listing-stories.md` → step 7) |
| "Flyer", "postcard", "farming mailer", "QR code", "yard sign", "seminar", "open house event" | `41-landing-pages-and-guides.md`, then `../../specialties/marketing-content.md` |
| "Hurricane coming", "storm", "emergency" | `38-incidents-and-requests.md` |
| "Is my site accessible?", "ADA" | `32-make-it-yours.md`, then `38-incidents-and-requests.md` |
| "Privacy policy", "what data do we collect?" | `71-tracking-setup.md`, `11-broker-mls.md` |
| "Secure our accounts", "hire an agency", "domain renewal" | `72-give-ggms-access.md` |
| "An agent joined / left", "we moved", "new phone number", "new brokerage", "new broker of record", "rename", "Spanish pages", "leaving GGMS" | `36-client-changes.md` (a new broker at the same brokerage: → "A new broker of record at the same brokerage") |
| "Remove something from a listing photo", "virtual staging", "AI image" | `03-compliance.md` → "Edited and AI images" |
| "Keep it up to date", "quarterly check" | `33-after-launch-and-blog.md` → "Content and compliance sweep" |

## Growing and measuring
| The client says | Read, in this order |
|---|---|
| "What's working?", "monthly report", "year in review" | `73-monthly-review.md`, `70-performance.md` |
| "Audit my site", "what's missing?" | `60-buildout-strategy.md` (gap check), the Checklist, then `70-performance.md`. Write it with `../../templates/audit-report.md`: its Compliance table (risk only; the broker or lawyer decides) and Site speed section (field data first, by page type, an owner for each cause) are required, plus one `finding.json` per issue |
| "What next?" | `90-next-steps.md` |
| "Lead values", "what is a lead worth?" | `21-crm-forms.md` → "Lead values (for reports)" |
| "Compare me with a competitor" | `../../specialties/competitive-intelligence.md` (public pages only), then `60-buildout-strategy.md` |
| "Check all my pages", "check every listing", any bulk read | `50-server-load.md` first. Often missed: small spaced batches, reuse data already fetched, and on a 429 stop and wait 3 to 5 minutes instead of retrying |
| "My site is slow" | `../../specialties/website-performance.md` first (field data first; good is LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less), then `70-performance.md` → "Site speed" (template limits). `50-server-load.md` only for server load (429s); `38-incidents-and-requests.md` → "The site is down, slow, or a listings search is broken" for an outage |

## When something goes wrong
| The client says | Read, in this order |
|---|---|
| A form, leads, listings, sign-in or a page seems broken | `../../specialties/support-troubleshooting.md` (symptom table) |
| "Site down", "hacked", "spam leads", "privacy request", "complaint" | `38-incidents-and-requests.md` |
| "Log a compliance issue", "where do I record this?" | A risk found in an audit or check: one `../../templates/finding.json` in the audit report. A complaint, privacy request or legal notice from outside: the requests log (`../../templates/requests-log.md`, `38-incidents-and-requests.md`). An outage or hack: `../../templates/incident-record.md`. The fix itself: a change plan |
| "Emails don't arrive" | `26-email-sending.md`, then `27-site-and-crm-map.md` → "Before trusting the CRM" |
| "You changed something and it's wrong" | `08-when-things-go-wrong.md` |
| "Undo that", "put it back", "switch back to the template" | `../../templates/undo-log.md`, `08-when-things-go-wrong.md` → "When something goes wrong"; a fork: `40-extending.md` → "When nothing controls it: a fork" (Switching back). Often missed: write the entry's Before (only what changed, the old value in full) before the save, and complete After, Approved by and How to undo once the save is checked; a fork's Customizations line ends `· undo U<n>`; switching back reads that entry first and removes only that fork's block |
| A password, API key or token pasted into the chat | `08-when-things-go-wrong.md` → "Security" |
| "What did I buy?", "billing", "who do I call at GGMS?" | `82-sales-billing-escalation.md`, `80-ggms-resources.md` |
| A word you don't know | `81-glossary.md` |
