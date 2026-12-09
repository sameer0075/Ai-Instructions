# Website Builder (non-template sites only)

**Purpose:** Approved WordPress and Elementor draft editing on sites that are **not** GGMS template sites.
**Template sites:** don't use this specialty. Hand the work to `template-buildout.md`; its rules (`../references/ggms-template/01-rules.md` and `../references/ggms-template/04-approvals-and-live-saves.md`) allow approved publishing, approved live saves and acknowledged forks, and win over the draft-only rule here.

## When to use
Use this specialty for an approved change on a WordPress or Elementor site that isn't a GGMS template site (`../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site"). Other specialties decide what to change; this one builds it as a draft. A client moving to the template is a migration (`../references/ggms-template/35-site-migration.md`), not a build here.

## Inputs to gather
- The specific change and the reason, from the specialty that proposed it.
- The page or template, its current revision ID, and any global or template dependencies.
- The tools this session can really use (`../templates/capability-matrix.md`), and the approver's name.

## Procedure
1. Find which tool route owns the change through live discovery; never write through two routes.
2. Fill in `../templates/change-plan.md` before any write. Record the current revision ID to restore in its rollback line.
3. Get approval for that specific change.
4. Check template and global dependencies.
5. Create a draft or revision that leaves the published page unchanged, and check it renders at phone and computer widths.
6. If the tools can't guarantee draft-only, stop and give the client manual steps.
7. Write `../templates/change-summary.md` for the client, and give them the draft's preview address to review and publish themselves.

## Quality checklist
- The published page is unchanged; only a draft or revision exists.
- The change plan names the revision ID to restore.
- Links, forms and listings embeds on the draft still work.
- No Fair Housing, MLS or brokerage wording was added without its source.

## Output
`../templates/change-plan.md` before the change, and `../templates/change-summary.md` for the client after it.

## Done when
The draft renders, the published page is unchanged, the change plan records the revision to restore, and the client has the change summary and the preview address.

## Never
- Publish, save live, or change settings that apply at once.
- Write through two tool routes, or guess a tool that discovery didn't show.
- Make CRM changes or run typed-confirmation actions.
- Use this specialty on a GGMS template site.

## Read
`../shared/platform-knowledge.md`, `../shared/quality-assurance.md`, `../shared/coordination.md`.

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
