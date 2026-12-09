# Realtor.com Research Data Intelligence — optional shared component #14

## Purpose and scope
Use the official Realtor.com **Residential Real Estate Data Library** as a potential **secondary, aggregated housing-market research source** for market reports, ZIP/county/metro trend comparisons, location-page content briefs and client-facing interpretation. This does **not** replace current GGMS IDX/MLS listing inventory, closed-sales statistics, appraisals, or client CRM data. Do not treat Realtor.com metrics as identical to local MLS measures.

**Template sites:** a Market report's figures come from the client's MLS first (`../references/ggms-template/33-after-launch-and-blog.md` → "Market reports, not market update posts"). Realtor.com figures are context only, each with its period, geography and the rights check below, and never go in the report's stat fields.

## Official sources
- Library / datasets / data dictionary / source update dates: https://www.realtor.com/research/data/
- Asset Sharing Guide (attribution guidance linked from the library): https://rdceconomics.wpengine.com/wp-content/uploads/2023/02/realtor-research-asset-sharing.pdf
- General Terms of Use (rights and reuse restrictions): https://www.realtor.com/terms-of-service/

## Available source categories (verify current coverage on each use)
- Weekly **national** housing inventory.
- Monthly inventory: **national, state, metro, county, ZIP**; current and historical CSV series.
- Monthly market hotness: **metro, county, ZIP**.
- Examples of data-dictionary metrics include median listing price, active/new inventory, median days on market, price reductions, and market-hotness supply/demand scores. Confirm the exact column names and definition for each actual file; do not invent columns.
- This library is **aggregated for-sale market data**. It does not support arbitrary neighborhood, subdivision, condo-building or parcel-level figures by itself. A ZIP can span multiple neighborhoods or cities.

## Legal and publication gate — mandatory
1. The library requests credit to **Realtor.com Economic Research** and a backlink to its Research/Data Library for digital use. Attribution alone must NOT be interpreted as a grant of unrestricted commercial redistribution, systematic data ingestion, derivative product creation, or AI reuse. Its general Terms of Use contain broader restrictions.
2. Before GGMS uses downloaded datasets for **automated import, replicated market dashboards, recurring mass-generated pages, distribution to many clients, or automated public publication**, seek explicit license/legal review and any required written permission. Respect applicable attribution, storage, and retention conditions.
3. Until those rights are confirmed, default to **human-initiated research using accessible source pages and permitted excerpts**, preparing internal analysis and draft recommendations for review. Do not scrape the site or automate a fleet-wide CSV harvest. If data is supplied by a client, verify they have usage rights before publishing derived content.
4. Clearly separate verified public source facts, any approved derived calculation, interpretations, and unsupported inferences. Never imply that a citation by itself grants reuse rights.

## Data workflow (authorization and source access permitting)
1. Identify client city/county/ZIP/metro and use **official geographic identifiers**; do not extrapolate ZIP metrics to a subdivision or neighborhood.
2. Confirm intended use (internal analysis vs publication), reuse permission, applicable geography, available dataset, and data period. Check the live library's latest update statement.
3. If authorized to process a CSV: retrieve from the library's **current official download link** or analyze a user-provided approved copy. Never assume historical direct S3 links are stable. Inspect the file, header, geographic keys, date columns, units, null flags and dictionary first.
4. For a trend, prefer historical series with matched geography and units; note that Realtor.com can **revise historical data** and geographic definitions. Do not mix monthly and weekly frequencies or ask an AI to fill gaps by inventing estimates.
5. Small geographies and partial listing coverage can be volatile. Report coverage limitations, avoid unqualified causal conclusions, and never confuse *listing prices* with *closed sale prices*.
6. Return a dated **Market Evidence Record** (see `../templates/realtor-market-evidence.md`), with source URL, period, geography, metric definition, numbers actually observed, caveats, calculations, status of licensing review, and publication suitability.
7. Route recommendations to Content Strategist (brief), Local Presence (geography), Listing Intelligence (IDX comparison), Data Analyst (metric interpretation), SEO/Copywriter (writing), and Real Estate Compliance (risk/rights review). No autonomous publishing.

## Efficiency and safety
- Prefer an existing validated client-provided dataset or cached authorized snapshot over re-downloads.
- Avoid repeated whole-country, all-ZIP, or historical downloads per client. Do not create scheduled polling in the Skill.
- Respect server budgets, provider usage rights, geographic precision, and editorial approval.
- If license, source access, or data inspection is unavailable: explain limitation and offer **manual/source-linked research only**; never claim a dataset was fetched.

## Example acceptable requests
- “Compare available county inventory trends using an approved monthly inventory CSV.”
- “Draft a Tampa metro market-update outline, citing the time period and metrics verified in Realtor.com Research.”
- “Identify whether we have sufficient licensed ZIP-level evidence for a market report—do not publish.”
