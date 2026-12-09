# Connected Capabilities Verification
| Capability | Provider/route | Verified? | Read allowed? | Write allowed (draft / live save) | Evidence | Notes |
|---|---|---|---|---|---|---|
| WordPress pages | WordPress MCP | No | Unknown | Unknown | | |
| Elementor documents | Elementor MCP | No | Unknown | Unknown | | |
| ACF website fields | Discover live | No | Unknown | Unknown | | |
| Rank Math metadata | Discover live | No | Unknown | Unknown | | |
| GGMS IDX widgets | Discover live | No | Unknown | Unknown | | |
| Browser (authorized) | AI product capability | No | Unknown | Unknown | | |
| Client-profile storage | AI workspace/file store | No | Unknown | Unknown | | |
| ACF abilities (template site) | WordPress MCP: `acf/create-community` shows an `acf` input | No | Unknown | Unknown | | `../references/ggms-template/02-connections.md` |
| GGMS CRM (browser) | Client signed in at `<account>.crm.ggms.com` | No | Unknown | Unknown | | Needed for saved searches, forms, workflows, routing |
| GGMS CRM MCP | Connector listed in the AI account (GGMS, coming) | No | Unknown | Unknown | | Preferred for CRM tasks its tools cover; browser otherwise |
| WordPress admin via CRM | CRM Settings → Websites → Edit in WordPress button | No | Unknown | Unknown | | Re-open when the WordPress session expires |
| Search Console / Bing / GA4 | Client access or exports | No | Unknown | No | | `../references/ggms-template/70-performance.md` |
