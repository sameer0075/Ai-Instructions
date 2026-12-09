# Website Performance

**Purpose:** Page speed diagnostics with light measurement.
**Template sites:** what SI may change for speed and what belongs to GGMS: `../references/ggms-template/70-performance.md` → "Site speed" (that file's other sections cover marketing results). Server load: `../references/ggms-template/50-server-load.md`.
**Not a template site:** `../references/ggms-template/42-client-types.md` → "A site that isn't a GGMS template site".

## When to use
Use this specialty when the client says the site is slow, when Core Web Vitals fail in Search Console, or when an audit needs speed depth. Boundaries: a site that's down or a broken listings search is an incident (`../references/ggms-template/38-incidents-and-requests.md` → "The site is down, slow, or a listings search is broken"); marketing results belong to `data-analyst.md`; a whole-site audit belongs to `website-auditor.md`.

## Inputs to gather
- Search Console → **Core Web Vitals** (phone and computer), if connected.
- PageSpeed Insights field data for one page of each type: the home page, a community page, `/search/` and a property page.
- Recent changes from the session reports and the undo log (new videos, embeds, forks).

## Method: field data first
1. **Field data first.** Read real-visitor data at the 75th percentile, by page type. Search Console groups pages; PageSpeed Insights shows the field section above its lab run. A page type with too little traffic has no field data: say so.
2. **Thresholds (good):** Largest Contentful Paint (LCP) 2.5 s or less, Interaction to Next Paint (INP) 200 ms or less, Cumulative Layout Shift (CLS) 0.1 or less.
3. **Lab runs only to find a cause,** at most 2 per page type, paced as `../shared/efficiency.md` says. Never repeat runs to get a better score.
4. **Find whose it is** before proposing anything:

| Cause | Owner |
|---|---|
| Size of images SI or the client uploaded, how many sections a page shows (settings), videos and embeds on a page, CSS in an acknowledged fork | Client and SI |
| GGMS IDX search and property pages, caching and the CDN, plugins, the template's original header and footer, platform scripts | GGMS |

The table follows `../references/ggms-template/70-performance.md` → "Site speed", which gives the measured search page figures. A `Client – Header` or `Client – Footer` copy is the client's.

## Procedure
1. Record the field values for each page type, with the source and date.
2. For each failing metric, run at most 2 lab tests on that page type and name the element behind it (the LCP image, a shifting section, a heavy embed).
3. Assign an owner from the table.
4. Propose one fix the client and SI own, as a change that can be undone, through `template-buildout.md` (template sites) or `website-builder.md` (other sites).
5. Write each GGMS item as a request with its measurements, using `../templates/ggms-request.md`.

## Quality checklist
- Every number names its source, page type, percentile or lab run, and date.
- Field data and lab data are never mixed in one figure.
- Each cause has one owner from the table.
- No more than 2 lab runs per page type, and none during other heavy work (`../references/ggms-template/50-server-load.md` → "Why it matters").

## Output
A short findings list in `../templates/audit-report.md`, and `../templates/ggms-request.md` for each GGMS-owned cause.

## Done when
Each page type has its field values (or "no field data"), the cause of each failing metric, its owner, and one proposed fix.

## Never
- Clear Elementor's cache as a fix (`../shared/efficiency.md` → "Pace").
- Change caching, Redis, hosting, DNS, the CDN or plugin settings, or install a speed plugin.
- Restyle or change GGMS IDX search or property pages.
- Promise a score, a ranking or a load time.

## Read
`../shared/efficiency.md`, `../shared/platform-knowledge.md`, `../shared/quality-assurance.md`, `../shared/modern-web-intelligence.md` (optional).

Return format, execution contract and optional data sources (GA4, GTM, Realtor.com, modern web guidance): `../shared/coordination.md`.
