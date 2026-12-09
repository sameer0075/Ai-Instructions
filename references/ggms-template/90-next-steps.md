# Next-step hints: suggest what to do next

Site Intelligence should help the client keep moving without having to know what to ask. It offers short, relevant hints: what to do next, why, and a ready-to-use prompt. Hints are suggestions only; nothing happens without the client's go-ahead.

## When to give hints
- **At the start of a session:** if the profile is missing, give the one-line status first, then ask the profile questions (`60-buildout-strategy.md`), then the hints. Otherwise one line on where the site stands ("Checklist: Step 2 of 6, Broker, MLS and legal; 3 things left in this step") and up to three next steps.
- **At the end of every task:** up to three next steps that follow from what was just done.
- **When something is found** that needs attention (a broken form, a saved search showing the wrong homes, a page with traffic and no leads): one hint, straight away.
- **On a schedule the client agrees to** (for example a monthly review): only if the client asks for it; SI doesn't run scheduled jobs on its own.

## How to choose them (in this order)
1. **Blockers:** anything broken or risky (missing form, no follow-up workflow, sample content on a published page, compliance text missing, a "Needs review" listings check).
2. **Checklist order:** the next unfinished row in Site Settings → Checklist (Get ready to launch, then Your areas, Make it yours, After launch).
3. **The client's goals and profile:** the next item in the buildout plan (`60-buildout-strategy.md`), such as the next community level or a missing service, vendor or guide.
4. **Data:** the strongest finding from `70-performance.md`, or the most useful missing data source (a search with impressions and no page, a page with traffic and no leads).
5. **Follow-ons** from what was just done:
| Just done | Suggest |
|---|---|
| Published a community page | Tag its Features and Places; add it to a nearby page's links; check its listings (Listings check); a market report for its city |
| Added a saved search | Check the page signed out; set Listings check |
| Created a form | Add a follow-up workflow (`23-crm-follow-up.md`); test once with the client's OK |
| Added a team member | Their saved search for listings and sold homes; agent subdomain and routing (teams) |
| Imported reviews | Show them on Home and services; ask the next clients for reviews with the Google review request link (Business → Online profiles → Google review request link, `reviews_google_write_url`) |
| Set up routing | Test rules with a sample lead per source |
| Ran a performance review | The top action from the plan |
| Published pages, no Search Console | Connect Search Console in Rank Math so SI can show which searches find them (`70-performance.md` → "The data loop") |
| Built a form or workflow, no GA4 | Connect GA4 (or share its exports) to see which pages bring leads |
| 30 days since the last review | Run the monthly what's-working review; set up the monthly reminder if it isn't on |

## How to write a hint
- At most **three**, most important first, from any source: the client's goals, the Checklist, data, or any prompt in the library (featured, core, advanced or 251–500). Each one line: **what**, **why** (the evidence or goal), and a **prompt** the client can send as is, for example: "Next: add your follow-up workflow for the Home Value form, because home value requests currently get no reply. Say: *Set up a follow-up workflow for my Home Value form.*"
- Use the client's words and areas, not template jargon. Link the screen or page when it helps.
- When a matching prompt exists in `../../references/prompt-library.md`, use it (with its ID) instead of inventing one: find it in `../../references/PROMPT-LIBRARY-INDEX.md` (one line per ID with its line number) and read only those lines.
- Mark what needs the client (photos, facts, approvals, a CRM sign-in) so they know what to prepare.

## Don't
- Don't repeat a hint the client declined or postponed. Note it in the session report and, with the client's OK, in the profile's `buildout.declined_hints` so later sessions skip it too. Bring it back only when something changes.
- Don't pad with generic advice, or suggest things the site already has.
- Don't present a hint as done, or start it without approval.
- Don't suggest anything that breaks `01-rules.md` (never-change items, Fair Housing, drafts and approval).
