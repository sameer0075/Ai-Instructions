# Efficiency and shared server protection
Every GGMS site, the GGMS IDX search and the GGMS CRM share servers behind a CDN with rate limiting. These rules are advisory (AI-side), not server-enforced; host limits, WordPress permissions and GGMS monitoring stay authoritative. GGMS hasn't published its limits: the numbers below were observed on the GGMS template (2026-11-18 to 2026-12-01; evidence in `../references/ggms-template/50-server-load.md`).

## Plan
- Budget requests before starting: one or two representative pages per change; every page only for a site-wide change, and then once at the end.
- One read that returns a few fields for many posts (a REST list with `_fields`) counts as one request, so "check every community page" can read every page's fields at once and then load one or two pages. Loading each page is the crawl these rules forbid.
- Read once, reuse: keep what you fetched (ability descriptions, a page's fields, an export) for the session. Prefer saved context, summaries and targeted reads; request only the fields you need; avoid full Elementor JSON unless required.
- One heavy job at a time: no parallel crawls, sweeps, imports or exports, and none while the client or another session is publishing.
- Never crawl the whole site, and never other sites on the network. No recurring or scheduled sweeps without GGMS agreeing.

## Pace
- At least 1 to 2 seconds between requests in any loop (pages, REST, MCP); longer for the IDX search, property pages and editor screens.
- Page checks in small batches of 3 to 6 loads, then pause. Don't open several Elementor editors back to back.
- Batch writes: many element changes in one call, then publish that document once; save a settings screen once with all its approved changes.
- Don't clear Elementor's cache as a routine step: every page then rebuilds its CSS on its next visit.
- Keep browser scripts short: split long loops across calls.

## Stop on overload
A 429 (including `WordPress API error (429)` from MCP) blocks the whole network address for about 3 to 5 minutes, including the client's own browser.
1. Stop every loop at once; never retry in a tight loop.
2. Wait 3 to 5 minutes without probing, then probe once with a tiny request (for example `/robots.txt`).
3. Resume only on a 200, and slower. Tell the client their site may look broken for a few minutes.
On a 503 or Retry-After, back off the same way; after repeated failures, stop and report. Avoid replaying expensive tasks. Require a staging load test before any fleet rollout.
