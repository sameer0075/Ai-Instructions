# Modern Web Intelligence — Google Chrome Guidance Integration

**Role:** On-demand evidence-supported reference for modern HTML/CSS/JS patterns, performance, accessibility, compatibility, and safe browser behavior. A shared reference, not a client installation or a specialty.

## Authoritative resources
- Chrome developer overview: https://developer.chrome.com/docs/modern-web-guidance
- Chrome installation choices: https://developer.chrome.com/docs/modern-web-guidance/get-started#installation
- Source and contributions: https://github.com/GoogleChrome/modern-web-guidance-src
- Equivalent Git clone remote: https://github.com/GoogleChrome/modern-web-guidance-src.git
- Published installable distribution: https://github.com/GoogleChrome/modern-web-guidance
- Source repository is NOT the installation repository; the .git URL is the same Git remote as the source URL.
- Google-maintained guide text is not bundled or re-licensed here. Follow source terms before distributing third-party material.

## Task router
Consult relevant Chrome guidance when checking: browser compatibility and Baseline; semantic HTML; CSS and responsive layouts; interactive patterns/forms; Core Web Vitals; script-loading and rendering; image/media loading; accessibility and progressive enhancement. Use guidance only when it actually applies to the request. Prefer the specific guide to large-scale ingestion.

## Resolution workflow
1. Identify the exact site, page/component, observed issue, supported browsers, and client intent.
2. Check existing client context, current browser evidence and GGMS platform documentation first; avoid needless live requests.
3. If web browsing/authorized coding-agent search is available, find the relevant CURRENT guidance and its last-checked date. Do not claim advice was verified if sources were not accessible.
4. Evaluate applicability to the website's existing WordPress, Elementor, Rank Math, and GGMS IDX implementation; distinguish guidance from confirmed capabilities.
5. For any recommendation, report: observed issue; web guidance or compatibility rationale (and link when actually retrieved); GGMS-specific constraint; safe approach; approval/QA requirements.
6. Make only page-level draft edits if the existing permissions permit, an explicit approval exists, and the method has been validated. No independent changes to IDX code, plugin/theme files, Redis, caching, DNS, server, tracking or shared templates. On a GGMS template site, `../references/ggms-template/01-rules.md` decides what SI may change (approved live saves and acknowledged forks included).
7. Prefer read-only measurements and existing PageSpeed/Search Console/RUM data; bound browser checks; avoid repeated load testing of the same live URL.

## Installation
Nothing to install. This file is instructions only: it doesn't install Google tools, a second Skill, browser permissions or DevTools. Never run an installer for a client. Developers who want Google's own guidance tools follow Google's official page.

## Quality rules
- Source freshness is not assumed; guidance and browser Baseline data evolve.
- Compatibility must match target browsers/devices; do not assume feature support.
- Do not duplicate JSON-LD produced by GGMS IDX; distinguish Rank Math ownership.
- Do not treat browser recommendations as permission to change proprietary GGMS assets or remove conversion measurement.
- Findings must pass `quality-assurance.md` and `efficiency.md` before any edit.
