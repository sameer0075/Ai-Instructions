# Working without overloading the servers

The limits SI follows on every GGMS site are in `../../shared/efficiency.md`. This file holds the evidence behind them (observed on the GGMS template, 2026-11-18 to 2026-12-01; GGMS hasn't published its limits) and the template-specific details.

## Why it matters
- Every GGMS site, the GGMS IDX search and the GGMS CRM run on shared servers. A heavy AI session slows other clients' sites too.
- GGMS sites sit behind a CDN with rate limiting. Too many requests in a short time return **HTTP 429** for about 3 to 5 minutes, for the **whole network address**: the client's own browser on the same connection breaks at the same moment, and their site looks down to them.
- Elementor rebuilds a page's CSS on the first visit after a publish, so checking many pages right after edits is the most expensive moment.

## What happened on the template (evidence)
| What the session did | Result |
|---|---|
| Checked 3+ pages with repeated loads after every publish | 429; the owner's browser view of a page broke too |
| Downloaded about 150 Elementor CSS files at about 4 per second | 429 after about 60 files |
| About 25 MCP edit and publish calls plus about 20 page loads in a few minutes | MCP calls failed with `WordPress API error (429)`; cleared after about 3 minutes |
| Opened 4 Elementor editors in about 40 seconds | wp-admin returned 429 for about 3.5 minutes |
| Looped through 13 REST saves in one browser script | The script timed out halfway; the rest needed a second, smaller batch |
| Read one `acf/create-community` ability description | About 80 KB in one reply: read it once per session and reuse it |

## Write in batches
- Put many element changes into **one** `elementor/manage-elements` call (up to 50 operations), then publish that document once.
- Import media by URL in batches of up to 5 (the upload tool's limit), one batch at a time.
- Save each Site Settings screen once with all its approved changes, not field by field.
- **Don't clear Elementor's cache** (Elementor → Tools → Clear Files & Data, or the `clear-cache` tool) as a routine step: every page on the site then rebuilds its CSS on its next visit. Only when GGMS or the client asks.

## The CRM counts too
- The CRM screens and the GGMS IDX listing search share the same servers. Open CRM screens one at a time and let each load.
- Don't page through large CRM lists (contacts, area groups, templates) to "look around"; search or filter for what you need.
- Don't send test forms or test workflows repeatedly: each one creates real records and runs real steps.

## When something fails
**A 429:** follow "Stop on overload" in `../../shared/efficiency.md`.

**Not a rate limit, so don't hammer it:**
- A 404 on an `elementor/css/…` file right after a publish: Elementor is rebuilding it. It returns after one page view.
- A page that looks unstyled after a publish: a stale failed stylesheet in the browser. Reload once before assuming a design bug.
- "503 Back-end server is at capacity" in the browser console: the GGMS CRM tracking beacon, not the website.
- Pages that take 3 to 5 seconds to draw the first time: uncached pages from the GGMS server. Wait; don't reload repeatedly.
