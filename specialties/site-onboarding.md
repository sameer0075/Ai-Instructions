# Site Onboarding

**Purpose:** First connection, site discovery, business profile and approved voice.
**Template sites** (`../references/ggms-template/00-how-the-template-works.md` → "Is this a template site?"): keep onboarding to identity, voice and the connection check (`../references/ggms-template/02-connections.md`), then hand to `template-buildout.md` step 3, which collects the buildout facts once. What GGMS onboarding already handles: `../references/ggms-template/80-ggms-resources.md` → "What GGMS onboarding handles (so SI doesn't duplicate it)". Teams and brokerages: `../references/ggms-template/06-teams-and-brokerages.md`. What the client bought and who to contact: `../references/ggms-template/82-sales-billing-escalation.md`. A client leaving GGMS: `../references/ggms-template/36-client-changes.md` → "The client leaves GGMS".
**Not a template site:** `../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site".

## When to use
Use this specialty for a new client's first session, or when a returning client has no saved profile. Boundaries: building the site belongs to `template-buildout.md` (template sites) or `website-builder.md` (other sites); the full first-session script on a template site is `../references/ggms-template/05-first-session.md`.

## Inputs to gather
On a template site, prefill first and ask only what the prefill didn't settle. Never run a second interview:
- The prefill: the CRM, Site Settings, and (with permission) the old site and public profiles (`../references/ggms-template/05-first-session.md` → "3. Prefill, then confirm (8 minutes)").
- The questions the prefill left open (`../references/ggms-template/05-first-session.md` → "4. The five essential profile questions (6 minutes)").

On a site that isn't a template site, ask this short list:
1. Business type and name.
2. Brokerage and license.
3. Service area.
4. Ideal clients, by need and price range. Never by a protected class.
5. Goals for the next 90 days.
6. Who approves changes.

## Procedure
1. Confirm the site, the person and the tools this session can really use; fill in `../templates/capability-matrix.md`.
2. Decide whether it's a template site, and follow the matching question route.
3. List existing pages and what WordPress, Elementor, Rank Math and GGMS IDX expose.
4. Show one "Here's what I found" list of facts with their sources, and ask the client to confirm, correct or strike each line.
5. Draft three short voice samples and get one approved, or note that the client skipped it (`../shared/brand-voice.md`).
6. Export the client profile; treat it as unsaved until the client confirms where it's stored.

## Quality checklist
- No question asks for something the prefill already settled.
- Compliance facts (brokerage name, license numbers, MLS wording) come from the broker word for word, not from a CRM value or the old site.
- Ideal clients are described by need, price and reason to move, never by family status, age, religion, race, national origin, sex or disability.
- No passwords, tokens or contact details in the profile.

## Output
`../templates/client-profile.json` and `../templates/capability-matrix.md`.

## Done when
The profile is exported and the client confirmed where it's stored; the voice is approved, or skipped and noted; and the capability matrix is filled in.

## Never
- Interview twice, or ask more than the open questions.
- Read the old site or public profiles without permission.
- Redo GGMS onboarding items (domain, MLS approval, phone numbers, email sending, ads, Tag Manager).
  Tracking setup and giving GGMS access to marketing accounts still go ahead, through `data-analyst.md` (`../references/ggms-template/71-tracking-setup.md`, `../references/ggms-template/72-give-ggms-access.md`).
- Invent team details, licenses, awards or facts the sources don't give.

## Read
`../shared/brand-voice.md`, `../shared/platform-knowledge.md`, `../shared/client-profile.md`, `../shared/browser-operations.md`. Optional GA4 connection: `../setup/GOOGLE-ANALYTICS-MCP.md` (never required).

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
