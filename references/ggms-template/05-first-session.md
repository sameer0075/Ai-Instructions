# First session: the guided first session with a new client

GGMS CRM screens verified 2026-12-01. Site field names come from the linked files.

## Goal
A first session of about 30 minutes that leaves the client with a confirmed profile, one finished Checklist item and three next steps. Read what the CRM and the site already know, show it, and ask only what's missing.

## Before the session
| Need | Notes |
|---|---|
| The client signed in to their GGMS CRM as the **Owner** | Opening WordPress admin from Websites needs the Owner role (`02-connections.md`). If they aren't the Owner, they sign in at `<site>/wp-admin/` themselves |
| WordPress MCP connected | GGMS connects it on the AI access call. Without it, stop the buildout (`02-connections.md` → "If something is missing") |
| Search Console and GA4 access, if they have it | Optional on day one (`70-performance.md`) |
| Their old website address, if they have one | For the prefill and later migration |
| Where the profile, session reports and undo log live | Their AI product's project files. Agree on this before saving anything. The undo log (`../../templates/undo-log.md`) is one file per site that keeps the "before" state of every change |

## Session script (about 30 minutes)
Each stage ends at a stopping point. If time runs out, stop there, write the session report, and start the next session at the next stage.

### 1. Connections and a data check (3 minutes)
1. Run `02-connections.md`: CRM first, then WordPress admin from Settings → Marketing → Websites → pencil.
2. One line on data: which of Search Console, GA4 and the CRM are connected, and whether they hold data yet.

*Stopping point:* connections recorded in the profile's `buildout.connections`.

### 2. Where the site stands (5 minutes)
1. Read Site Settings → Checklist: the next unfinished step and the Template version (`00-how-the-template-works.md` → "Template version"). Below v1.56.0, follow `../../specialties/template-buildout.md` → step 2.
2. Read Website → Customizations (v1.59.0 and later). Note any forks; never overwrite one.
3. Name the onboarding stage, then what GGMS's team still owns at that stage (`80-ggms-resources.md` → "What GGMS onboarding handles"):

| Stage | How to tell | GGMS's team still owns |
|---|---|---|
| Still on staging | CRM Websites shows the site as "Not configured" (the domain isn't live yet) | The domain switch after the client approves, plus open onboarding items: MLS approval, phone numbers and texting registration, email sending, Google Ads and Tag Manager |
| MLS approval pending | Ask the client; no screen for this is verified (`Pending verification`) | MLS approval, with the client |
| Live | Websites no longer shows "Not configured" | Nothing; SI checks onboarding items are in place, never redoes them |

*Stopping point:* a one-line status, such as "Staging; Checklist Step 1 next; 2 forks recorded."

### 3. Prefill, then confirm (8 minutes)
Read first, ask second.
1. Read the CRM: Settings → **Company** (one screen with Company, Branding, Brokerage, Social profiles, Regional & quiet hours, System email identity and Test mode sections, as of 2026-12-01): name, phone, address; logo and brand color; brokerage name, brokerage license, broker of record; **Social profiles** (map to Site Settings → Business → Online profiles, `10-business.md`). Then Settings → **Team**, and the signed-in user's **Profile**: position, **Bio**, languages, primary license, licensed in, license number, licensed since, and public profile links (Website, Facebook, Zillow, Realtor.com, Google Business Profile and more). The Profile fields prefill that person's team member draft (`30-replace-samples.md`); license facts still need the person's confirmation.
   - **Logo:** the CRM logo is a prefill to show, not a file SI can move. `elementor/upload-media` needs a public image address, and whether the CRM's logo has one is `Unknown`. Ask the client for the logo file (and a white version for dark backgrounds) and to upload it in Media, or for a public address to upload from.
   - **Test mode** and **System email identity:** note whether Test mode is on and which sender is set; change neither (onboarding owns sending). Test mode stops outgoing email, texts, calls and property alerts (screen text, 2026-12-01): if it's on, tell the client nothing sends, and that a form test won't show the follow-up.
   - **Profile → Bio** says it's "shown on your public agent profile on the IDX site". Whether it feeds the website's team member bio is `Unknown`: treat them as two copies. Offer to use the same approved text in both; SI writes the website one, and the person pastes it into their own CRM Profile.
2. Read Site Settings → Business and Compliance as they are now (`10-business.md`, `11-broker-mls.md`). Sample values (`[Business Name]`, `555` numbers, `example.com`) count as empty.
3. Offer to read their old website (`35-site-migration.md`) and public profiles (Google Business Profile, Zillow, Realtor.com, social). Read them only with permission.
4. Present one short "Here's what I found" list: each fact, its source and any conflict between sources. Ask the client to confirm, correct or strike each line.

Compliance facts (brokerage name, license numbers, MLS disclaimer) still come from the broker, word for word (`01-rules.md` → "Who approves"). A CRM value is a prefill, not a source for them.

*Stopping point:* the confirmed facts list, saved in the profile after the client approves it.

### 4. The five essential profile questions (6 minutes)
Ask only what the prefill didn't settle:
1. Business type and name (solo, team, brokerage or multi-office).
2. Service area, as it finishes "homes for sale in ___".
3. Ideal clients, by need, price range and reason to move. Never by family status, age, religion, race, national origin, sex or disability (`60-buildout-strategy.md` → section 1).
4. Top goals for the next 90 days.
5. Who approves changes, and who the CRM Owner is (see "Teams and brokerages").

Everything else (`60-buildout-strategy.md`, `10-business.md`) waits until a task needs it.

*Stopping point:* answers saved to the profile's `buildout` section (`ideal_clients`, `service_area`, `goals`) after approval.

### 5. One quick win together (5 minutes)
Usually Checklist → Get ready to launch → Step 1, **Your business** (`10-business.md`), from the confirmed facts: business name, contact details, service area and business type, logo and site icon. Site Settings saves are live at once: follow `04-approvals-and-live-saves.md` → "Saves that go live at once" (fresh screen, current and new values, approval, old values recorded, one save, reload and check). If Step 1 is already done, pick the next small unfinished Checklist row instead.

*Stopping point:* the Checklist row shows done.

### 6. Close (3 minutes)
1. Write the session report (`../../templates/session-report.md`): confirmed facts, the live save with old and new values, and what GGMS still owns.
2. Give three next steps (`90-next-steps.md`); when the client wants the bigger picture, start the buildout plan (`../../templates/buildout-plan.md`, `60-buildout-strategy.md` → "4. The plan you give the client").
3. Start the data loop: list missing connections; encourage the client to add support@ggms.com and ads@ggms.com, at the level `72-give-ggms-access.md` gives for each, on their Google Ads, GA4, GTM, Search Console, Bing, Business Profile and Meta accounts; if Search Console or GA4 hold data, take a first baseline (`70-performance.md`); offer a monthly review: a scheduled task in their AI product if it has one, otherwise the reminder workflow in their CRM (`70-performance.md` → "The data loop"). Set it up only if the client asks.

## Team members from the CRM
Settings → Team lists each user's name, email, phone, role, position title and status. Use it to prefill team member drafts (`30-replace-samples.md`):
1. Show the list and ask which people belong on the site. Get the client's OK for each person.
2. For each approved person, prefill a draft with `acf/create-team-member`: title = name, `primary_position` (a term from Team positions that matches the CRM position title), `phone`, `email`.
3. Bios, headshots, license numbers and states come from the person or their page on the old website, never from guesses. Leave them empty until then.
   - **Someone who isn't in the CRM Team list:** a website profile doesn't need a CRM user. Ask the client for the person's details (name as it should show, position, phone, email) and create the draft from those. Adding them as a CRM user is a separate decision for the CRM Owner (Settings → Team), and an extra user may change what the account costs: point them to Plans & Billing or GGMS support; SI doesn't invite users.
   - **Position:** check the Team positions term exists (for example "Broker/Owner"). Creating a missing term is a live save (`04-approvals-and-live-saves.md`).
4. Don't copy team data into the profile or notes (`08-when-things-go-wrong.md` → "Security").

## Teams and brokerages
- Confirm who is a WordPress admin and who is the CRM Owner. They may be different people.
- Only an admin signed in to the session approves changes (`01-rules.md` → "Who approves"). Don't take approvals relayed from an agent or assistant.
- Owner-only CRM screens (Websites, Lead Routing) need the Owner present or their approval.

## Done when
- Connections, template version, Customizations and onboarding stage are recorded (profile `buildout.connections`, `buildout.template_version`, `buildout.customizations`, `buildout.onboarding_stage`).
- The prefilled facts are confirmed and the five profile answers are saved in the profile after approval.
- One Checklist item is done with a recorded live save, or the client chose to stop earlier.
- The session report lists three next steps and the data-loop status.

## Don't
- Don't ask from scratch what the CRM, the site or the old website already shows, or more than the five profile questions.
- Don't invent team details, licenses, awards or facts the sources don't give.
- Don't redo GGMS onboarding items (domain, MLS approval, phone numbers, email sending, Ads, Tag Manager).
- Don't read the old site or profiles without permission.
