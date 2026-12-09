# Optional Google Analytics MCP setup — Claude Desktop / Cowork

**Official references:**
- https://developers.google.com/analytics/devguides/MCP#prerequisites
- https://developers.google.com/analytics/devguides/agent-skills
- https://github.com/googleanalytics/google-analytics-mcp (equivalent clone URL ends in `.git`)

## Requirements
- Python >=3.10 and `pipx` or `uv`/`uvx` installed on the computer running the MCP server.
- Google Cloud project with `analyticsadmin.googleapis.com` and `analyticsdata.googleapis.com` enabled.
- User/service-account **Viewer** access to the correct GA4 property.
- Application Default Credentials (ADC) with `https://www.googleapis.com/auth/analytics.readonly` (plus `cloud-platform` scope when using the official user ADC login example), authenticated locally and stored outside the Skill ZIP.
- Verify consent, site/GA4 property association, and available plan/environment features. Local Claude Desktop MCP configuration is **not proof of Cowork access**; verify inside the exact Cowork session.

## Claude Desktop local MCP configuration
From Google's setup guide: edit `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS (or `%APPDATA%\Claude\claude_desktop_config.json` on Windows). **Merge** the entry below into the existing `mcpServers` map; do not replace WordPress/Elementor servers.

```json
{
  "mcpServers": {
    "analytics-mcp": {
      "command": "pipx",
      "args": ["run", "analytics-mcp"],
      "env": {
        "GOOGLE_APPLICATION_CREDENTIALS": "/ABSOLUTE/PATH/TO/ADC-OR-SERVICE-ACCOUNT.json",
        "GOOGLE_CLOUD_PROJECT": "YOUR_GOOGLE_CLOUD_PROJECT_ID"
      }
    }
  }
}
```

Google's published package is `analytics-mcp`. Prefer the packaged release over GitHub's development main branch. **Do not add `--allow-write`.** Never bundle service-account JSON files, OAuth tokens, or passwords in distributed GGMS files. Restart Claude Desktop after configuration and verify the Analytics MCP server can list only the approved GA4 property.

## Tests
1. Confirm GA4 server appears as connected in the **actual intended AI/Cowork environment**.
2. Read account summaries and identify the correct client property without exposing others.
3. Request a low-volume report for a short, specified historical period; confirm timezone and source.
4. Ask what GA4 key events/custom dimensions exist; do not assume GGMS registration tracking is configured.
5. Confirm no write-enabled Analytics tools are exposed or invoked, and report limitations.
6. Remove or disable the connector if unnecessary; credentials stay in authorized local storage.

## Optional Google AI Agent Skills (coding-agent environments)
Google documents `npx skills add google/skills/skills/analytics --agent=claude-code` for Claude Code, and variants for Codex/Cursor/Antigravity. These are useful for building GA4 API integrations but are **not automatically installed** by uploading the GGMS Claude Skill to Claude Desktop/Cowork.
