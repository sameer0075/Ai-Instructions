# GGMS Site Intelligence v2.0 — Client install and first use
1. **Install the Skill.** Import the one-Skill ZIP through your AI product's supported Skills feature. Don't upload any other GGMS package as if it were the Skill. Installers for other AI products need their own validation.
2. **Sign in to your GGMS CRM** yourself, in your browser (`<account>.crm.ggms.com`). Site Intelligence never asks for passwords or tokens, and you never paste them into chat.
3. **WordPress admin:** Site Intelligence opens it from the CRM (Settings → Websites → your site's "Edit in WordPress" button; if a pop-up is blocked, click the button yourself once). No WordPress password is needed.
4. **Connect WordPress MCP** for your site in your AI account and approve its scopes; the ZIP can't configure it. Elementor MCP is optional and used only for approved site-only designs and design forks.
5. **Optional:** allow your AI product's browser features; connect Google Analytics, Google Tag Manager or other data sources (below) only if you want those reports.
6. **First prompt:**
   - GGMS standard template site (it has Site Settings → Checklist): send prompt **251**, "Start my template buildout", which checks connections, reads your Checklist and proposes the next steps.
   - Other GGMS sites: "Run GGMS Site Intelligence onboarding for my connected site. Inspect permissions without making changes."
7. Complete your business profile and keep the profile file somewhere you control.
8. Start read-only. Site Intelligence writes drafts after you approve a change, and publishes or saves live settings only after you approve that page or that exact change.
9. **Optional activation:** only through the verified link GGMS gives you.

## Optional Google Chrome Modern Web Guidance
Already referenced by the Skill; most users install nothing. Coding-agent users may install it with `npx modern-web-guidance@latest install` (https://developer.chrome.com/docs/modern-web-guidance/get-started#installation). Don't paste commands into a regular chat and expect an install.

## Optional GA4 connector
For live Google Analytics reports, configure Google's official Analytics MCP yourself with `GOOGLE-ANALYTICS-MCP.md` (Google Cloud API, GA4 Viewer permission, read-only). The Skill never installs or authenticates it.

## Optional Google Tag Manager MCP
For tag and trigger reviews, optionally connect Stape's third-party GTM MCP with `GOOGLE-TAG-MANAGER-MCP.md`. It passes GTM API requests through Stape. GGMS policy is **read-only**: Site Intelligence never publishes GTM or changes permissions.
