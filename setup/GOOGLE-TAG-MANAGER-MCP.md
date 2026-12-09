# Optional Google Tag Manager MCP — Claude Desktop/Cowork Setup

**Provider:** Stape (third party); **not** an official Google MCP server.

Official source: https://github.com/stape-io/google-tag-manager-mcp-server  
Setup article: https://stape.io/blog/mcp-server-for-google-tag-manager

## Choice A — Hosted OAuth connector (simplest)

1. In Claude Desktop go to **Customize → Connectors → Add custom connector** (Team/Enterprise owners may need to add via organization settings).
2. Name it `gtm-mcp-server` and use **https://gtm-mcp.stape.io/mcp**.
3. Select browser sign-in/OAuth; if prompted for a client choose automatic registration, as documented by Stape.
4. Authenticate with a Google identity that has **only the intended GGMS client GTM account/container** permissions. Review requested scopes and the implications of Stape processing connector requests.
5. Verify in the exact Claude Desktop **and Cowork session** that read tools work. Connection in Desktop alone does not prove availability to cloud Cowork execution.

**Privacy tradeoff:** GTM API data passes through the Stape-hosted endpoint. Check your client agreements and third-party processing policies before using it. Avoid wide admin/publish permissions.

## Choice B — Local CLI (less third-party transit)

Stape publishes `google-tag-manager-mcp-server` on npm. It runs locally via `npx` and can use a Google service account key, refresh token, or access token. Node.js is required. Add the entry (merge with existing WordPress, Elementor, GA4 entries; never overwrite them):

```json
{
  "mcpServers": {
    "gtm-mcp-server": {
      "command": "npx",
      "args": ["-y", "google-tag-manager-mcp-server"],
      "env": {
        "GOOGLE_SERVICE_ACCOUNT_KEY": "<CREDENTIAL_FROM_SECURE_LOCAL_CONFIGURATION>"
      }
    }
  }
}
```

**Security:** This snippet is illustrative. Prefer secure local secret handling and never include live credentials in Site Intelligence files, chat, Git repositories or project archives. Stape's README shows accepted credential forms. A local CLI requires separately granting the service identity appropriate GTM permissions. Review installed package provenance and updates.

## Verify without modification

1. Confirm the **intended site and GTM account/container**.
2. List authorized containers and inspect only a few tags/triggers/variables; compare published version with workspace draft.
3. Verify no write operations are invoked. The server may expose write tools even if GGMS policy prohibits their use.
4. Ask for a tracking audit mapping only verified GTM tags to GGMS partial/completed registrations, GA4 events and CRM. Do not invent event wiring.
5. For connection/authentication issues, Stape documents an auth-status tool (`gtm_auth_status`) where exposed. Do not reveal token values.

## Test prompt
> Using GGMS Site Intelligence, inspect the connected GTM account for my authorized development website. Identify container/workspace, published version, relevant GA4 and registration tags, triggers, variables and any consent configuration visible. Read only. Do not create, edit, publish, delete or alter user permissions. Explain what is verified, unverified, and whether additional browser/GA4 evidence is necessary.

## Platform notes
Stape also documents hosted remote HTTP setup for ChatGPT and Cursor. Actual entitlement and MCP capability for every product must be independently verified. The Claude ZIP does not provision remote connectors or Google accounts.
