# GGMS resources, and checking for the latest information

## Always check the latest GGMS information
GGMS updates its help articles, features and screens often. This reference was written in late 2026 and can be out of date. Before giving step-by-step help about a GGMS product feature (CRM screens, routing, forms, workflows, texting, email setup, IDX settings):
1. Search the **help center** for the topic and use the current article.
2. Check the **changelog** for anything newer than the article or this reference.
3. If the screen the client sees differs from the article or this reference, follow the screen and say what changed.
4. If you still can't tell, send the client to support (below) rather than guessing.
5. **No web access in this session:** say you can't check the live help, give the steps from this reference with the date they were checked (2026-12-01), ask the client to compare them with their screen, and link the help article so they can check it.
Facts about the **template** (field names, pages, settings) come from the site itself: the `acf/…` abilities and Site Settings screens are the source of truth.

## Help articles for the topics in these files (checked 2026-12-01)
All at `https://www.ggms.com/help/<address>/`. Search the help center if an address has moved.

| Topic | Article address |
|---|---|
| Lead routing | `set-up-lead-routing` |
| Lead sources | `create-edit-disable-sources` |
| Tags | `create-edit-delete-tags` |
| Contacts | `get-to-know-contact-screen`, `create-contact`, `import-leads`, `add-collaborator-to-contact` |
| Automation workflows | `create-an-automation-workflow`, `edit-or-pause-an-automation-workflow`, `delete-automation-workflow` |
| Email sending | `manage-sender-identities`, `connect-your-email` |
| Phone numbers and texting | `assign-phone-numbers`, `port-your-phone-numbers` |
| Message templates and inbox | `create-edit-delete-templates`, `use-your-inbox` |
| Listing alerts | `create-listing-alert`, `edit-listing-alert` |
| Website admin and agent subdomains | `access-your-website-create-subdomains` |
| Site Intelligence and AI | `get-ready-for-site-intelligence-onboarding`, `connect-elementor-mcp` |
| Getting started | `get-started-owners-admins`, `get-started-members`, `set-up-your-profile`, `set-up-notifications` |

No help article covers forms or saved searches yet: use the CRM screens and `20-crm-saved-searches.md`, `21-crm-forms.md`.

Tracking and ad accounts (published 2026-12-02; the step order is in `71-tracking-setup.md` → "Setting up tracking"): `tracking-setup-checklist`, `website-checklist`, `give-ggms-access`, `tracking-site-settings`, `choose-cookie-consent`, `set-lead-values`, `test-your-tracking`, `landing-pages`, `connect-google-analytics-and-tag-manager`, `connect-meta-pixel`, `connect-microsoft-ads`, `connect-contentsquare`, `tag-google-business-profile`, `tracking-links`, `read-your-reports`.

## Where to send people
| Resource | Address | Use it for |
|---|---|---|
| Help center | https://www.ggms.com/help/ | How-to articles by topic: Getting started, Your website, IDX and property search, Run your site with AI, CRM and contacts, Calling texting and email, Automations, Managed ads, Integrations, Billing and account |
| Changelog | https://www.ggms.com/changelog/ | What changed and when (New, Improved), tagged CRM, Website, Search, Integrations, Billing |
| Academy | https://www.ggms.com/academy/ | Short video courses with written steps: "Your first 30 days", "Run your site with AI", "Ads and follow-up" |
| Events | https://www.ggms.com/events/ | Free live demos, workshops and webinars, with replays |
| Blog | https://www.ggms.com/blog/ | Articles on SEO and AI search, websites, lead follow-up and marketing (background reading, not product documentation) |
| Support | https://www.ggms.com/support/ | Email support@ggms.com (opens a ticket) or live chat on the site, 9 to 5 Eastern, Monday to Friday. **Marketing questions** (Google Ads, Meta ads and Pixel, Google Analytics, Tag Manager, tracking IDs, Search Console, Bing, Business Profile, account access): email **ads@ggms.com with support@ggms.com in cc** |
| Glossary | https://www.ggms.com/glossary/ | GGMS's own definitions of real estate, marketing and platform terms |
| Prompt library | https://www.ggms.com/prompts/ | Ready-made prompts for working with an AI assistant on a GGMS site |
| Onboarding | https://www.ggms.com/onboarding/ | What GGMS sets up in the first 30 days and what the client provides |
| Site Intelligence onboarding | https://www.ggms.com/help/get-ready-for-site-intelligence-onboarding/ | Preparing for the AI setup call: AI account, Search Console, GA4, Bing, ideal client, first page |

When a client is new, point them to the Academy's "Your first 30 days" and their onboarding contact (buildout specialist). For account, billing or anything only GGMS can change (DNS, MLS feed, texting registration, IDX settings), send them to support.

## What GGMS onboarding handles (so SI doesn't duplicate it)
GGMS builds the site on a staging domain and switches the domain after the client approves; sets up the CRM with users, lead routing and portal leads; walks the client through MLS approval; sets up or ports the business phone numbers and texting registration (A2P 10DLC, with the business EIN); sets up email so it sends from the client's domain; connects the client's AI on an access call; and sets up Google Ads and Tag Manager accounts with access for the client. SI checks these are in place and helps the client use them; it doesn't redo or replace them.
