# Launch: going live on the client's own domain (no old site)

Use this when a client with **no old website** is ready to go live: the site moves from its temporary `*.site.ggms.com` address to the client's own domain, and search engines may index it. It gathers the launch steps from `12-get-found.md` and the files it points to, in order. A client moving from an old website (same domain or a new one) follows `35-site-migration.md` → "6. Launch day: switching the domain" instead, because redirects, old hosting and email need planning first.

## Who does what
| Step | Who |
|---|---|
| Connect the domain | GGMS (an onboarding item, `80-ggms-resources.md` → "What GGMS onboarding handles (so SI doesn't duplicate it)"); the client signs in at their registrar and approves the timing |
| Approve the launch and the indexing switch | The site admin signed in to this session, with a typed confirmation (`01-rules.md` → "Who approves") |
| Search Console, Bing, Business Profile | The client, in their own accounts |
| Prepare, check and report | SI. SI doesn't set the date, make DNS changes or ask for any password |

## 1. Before-launch gate
- **Checklist Steps 1 and 2 must be done** (Your business; Broker, MLS and legal). Otherwise Google indexes sample business details and sample broker and MLS wording.
- Steps 3 to 5 should be done too. If the client wants to launch with items open, list them; the client may launch after seeing the list, and SI records that decision in the session report (`12-get-found.md` → "Rules").
- Sample content is gone or in Draft: team, reviews, vendors, About and FAQ answers (`30-replace-samples.md` → "Fill").
- Every form has a follow-up workflow and was tested once with the client's OK (`21-crm-forms.md` → "Test a form (once per form, with the client's OK)").
- Tracking IDs are set, or the client has a plan for them (`71-tracking-setup.md` → "Setting up tracking").
- Suggest the client adds GGMS's addresses to their marketing accounts and gives GGMS delegate access at their registrar, so GGMS can fix DNS without a password (`72-give-ggms-access.md` → "Give GGMS access").
- Pick a quiet day with someone available afterwards, not just before a weekend or holiday.

## 2. Connect the domain
- The Checklist's **Connect your domain** row (Step 6) checks that the site's address no longer ends in `.site.ggms.com`. Its fix is in the CRM: Settings → Marketing → Websites → **Manage domain**. The Websites screen is Owner-only (`05-first-session.md` → "Teams and brokerages").
- Manage domain opens a setup wizard. The client first signs in where they bought the domain (GoDaddy, Namecheap…), ticks "I've logged in and accessed website setup" and continues. The later screens give the DNS changes to make (`Pending verification`: whether they ask for name servers or records; not read past the first screen).
- It can take 24–48 hours, and GGMS then handles SSL.
- **Email:** replacing name servers moves every DNS record, including email. Ask whether the client gets email at that domain, and involve GGMS before they switch (`Pending verification`: whether GGMS copies existing MX and TXT records).
- SI never asks for the registrar password. Full wording: `12-get-found.md` → "Rules".

## 3. After the domain shows the site
1. The domain opens this site over `https`.
2. Read `rank-math/get-redirections`. The template's account redirect (302: saved-searches; sites cloned on older template versions may also have auth, sign-in, sign-up, verify-email, recover-password, change-password and dashboard) points at a full temporary address. If they still do after the switch, tell GGMS (`Pending verification`: whether the switch rewrites them). Never edit them.
3. **Check the sitemap:** open `/sitemap_index.xml` signed out and check each sitemap it lists opens. A listed sitemap that returns "not found" is a GGMS issue: report it, and don't change Rank Math's sitemap settings. An empty `video-sitemap.xml` that returns "not found" isn't a launch blocker.

## 4. Turn on indexing
- The Checklist's **Show up in Google** row checks Settings → Reading → "Discourage search engines from indexing this site" is off. While the site is on its temporary address, the row shows "Waiting for your domain".
- Turn it on only after the domain works. Switching it on while the site is on `*.site.ggms.com` lets Google index the temporary address.
- It's a live, site-wide save and a sensitive activity: show the summary (what Google will see change, how to switch back), then the signed-in site admin types `TURN ON INDEXING` (`07-typed-confirmation.md` → "Typed confirmation for sensitive activities"; save steps in `04-approvals-and-live-saves.md` → "Saves that go live at once").
- Turning it off again after launch can drop pages from Google for weeks. Offer safer routes first (`12-get-found.md` → "Rules").

## 5. Tell search engines and update profiles
- **Search Console:** the client connects it in Rank Math → General Settings → Analytics, signing in with their own Google account, and submits the sitemap there. Bing Webmaster Tools can import a verified Search Console site.
- Once verified, encourage the client to add support@ggms.com and ads@ggms.com (`72-give-ggms-access.md` → "Give GGMS access").
- **Business Profile:** the client sets the website link to the live domain, tagged as `71-tracking-setup.md` → "Setting up tracking" gives (step 11). The site's sample Business Profile map is GGMS's own: replace it in Business → Map (`10-business.md`).
- **Meta:** if the client runs Meta ads or has a Pixel, add Meta domain verification to the launch list and draft the request to ads@ggms.com, cc support@ggms.com. GGMS does it; SI never adds the meta tag or DNS record (`12-get-found.md` → "Rules").

## 6. Launch-day signed-out checks
Open each in a private window, signed out, and record the results in the launch report (`../../templates/launch-report.md`):
- [ ] Home page and one community page show the client's own title and description, with no `[Area]`.
- [ ] Every page's footer shows the right brokerage, license line and MLS disclaimer (`11-broker-mls.md` → "Done when"); on a Team site, the brokerage name shows wherever the team name does (`03-compliance.md` → "Team advertising").
- [ ] The Contact page shows the right name, phone, email and address (`10-business.md` → "Done when").
- [ ] `/team/`, `/reviews/` and `/vendors/` show real people, real reviews and real vendors, or are hidden.
- [ ] Menu links open the right pages.
- [ ] Tracking works: test in a private window, because signed-in visits count as internal (`71-tracking-setup.md` → "Setting up tracking"). The Checklist's **Data connections** row (After launch) shows Google Analytics as added.
- [ ] One CRM form and the listings search work on the new domain (forms and listings call the CRM with the site's domain; whether they follow the switch by themselves is `Pending verification`).
- [ ] The Checklist shows "Your site is live at <domain>" at the top.

## 7. The first week
- Read Search Console's indexing report reason by reason before changing anything (`12-get-found.md` → "Search Console's "why pages aren't indexed""). Don't request indexing of many pages at once or resubmit sitemaps repeatedly.
- Read lead routing's **Routing history** and acceptance rate; leads landing on the fallback often mean a missing rule (`22-crm-lead-routing.md` → "Check it").
- Check that GGMS accepted the access invites and Meta verification, and record the status in `buildout.connections`.
- Start the After launch rows: blog author and categories (`33-after-launch-and-blog.md` → "The Checklist rows").
- Changing a published page's address now adds a 301 by itself; after launch, keep it (`04-approvals-and-live-saves.md` → "Saves that go live at once").
- Expect no useful numbers yet: the first review makes sense after 2–3 weeks of Search Console data, 30 days after launch (`70-performance.md` → "Before launch, or with no data yet"). Offer the monthly review (`70-performance.md` → "The data loop").

## Done when
- Checklist Steps 5 and 6 are done, and "Your site is live at <domain>" shows at the top.
- Indexing is on, with the typed confirmation, the old value and the date recorded in the session report and undo log.
- The account redirects were read after the switch, and anything still on the temporary address was reported to GGMS.
- The signed-out checks above pass, or each failure is reported.
- Search Console is connected, or the client has a date to do it.

## Don't
- Don't turn indexing on before the domain shows the site and the client says it's ready.
- Don't make DNS changes, set the launch date or ask for registrar, Google or Microsoft passwords.
- Don't edit the account redirects or change Rank Math's sitemap or site-wide settings.
- Don't use this file for a client with an old site: use `35-site-migration.md`.
- Don't redo GGMS onboarding items (domain, MLS approval, phone numbers, email sending, Ads, Tag Manager).
