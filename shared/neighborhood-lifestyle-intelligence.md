# Neighborhood and lifestyle intelligence

**Template sites first:** school districts and schools carry official names, the district's website and boundary lookup, facts only: no ratings, rankings, test scores or "best" (`../references/ggms-template/31-your-areas.md`). Places never include schools or places of worship. This file's sources never override that.

**Purpose:** Support verified, neutral real-estate website content about school districts/nearby schools, walkability, mobility, and amenities. This is a shared reference, not an extra client Skill, required API, or automatic data ingestion system.

## Source routing
- **School assignments and boundaries:** Prefer official school district address lookup or a specifically licensed authoritative data source. A nearby-school result is NOT a verified assignment. Document source, address scope and last verification date.
- **School ratings sites (for example GreatSchools):** never copy, quote or summarise their ratings, rankings or data; their terms forbid it, and the template shows no ratings. Link to the district's official school-zone lookup instead.
- **Walk Score:** not part of the template. A widget is a third-party tool under its own license and branding rules. On a GGMS template site, a third-party widget follows `../references/ggms-template/40-extending.md` → "Third-party tools" (a change request, or an acknowledged single-page fork). The APIs/data products are separate. Do not invent Walk/Bike/Transit Scores, redistribute, cache beyond terms, strip branding or assume multisite use is permitted.
- **Independent amenities:** Use verified factual sources for transit stops, parks, shopping and amenities; dates/geographic precision matter.

## Workflow
1. Identify precise target geography (parcel/address, building, neighborhood, city, district), intended page type, and user purpose.
2. Check which data source is authorized and available in the current session; do not assume a URL or widget constitutes API access.
3. Retrieve the minimum information necessary, within provider rights and GGMS server-efficiency limits.
4. Label nearby vs assigned, approximate vs exact, dated vs current, and whether measurement/coverage exists.
5. Run Fair Housing neutrality checks; avoid steering, demographic inference and unsupported ratings or desirability language.
6. Draft recommendations or pages with appropriate attribution and limitations, and record the evidence in `../templates/neighborhood-lifestyle-evidence.md`. On template sites, content posts get a session-report line instead; elsewhere, new/updated Elementor components need approval, QA, and component documentation.
7. Do not automate third-party ingestion, mass republishing or production widget placement until usage rights and implementation are approved by GGMS.

## Cross-specialty consumers
- `../specialties/local-presence.md`: local geography/amenity accuracy.
- `../specialties/listing-intelligence.md`: address and IDX page context; no IDX schema overwrite.
- `../specialties/content-strategist.md`: neighborhood guides and sourcing.
- `../specialties/seo-optimizer.md`: factual local content and link targets.
- `../specialties/website-builder.md` (non-template sites; template sites: `../specialties/template-buildout.md`): optional reusable sections, safe draft workflow.
- `../specialties/real-estate-compliance.md`: Fair Housing and factual school assignment checks.
- `../specialties/data-analyst.md`: maintain source/coverage/period evidence.

**Release status:** Guidance and prompts packaged. Provider API credentials, licensed data rights, widget production integration, and GGMS template mappings are NOT included or validated.
