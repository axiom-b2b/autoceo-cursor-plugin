# AutoCEO for Cursor

Thin public Cursor Marketplace plugin. Points Cursor at AutoCEO’s remote MCP — **no credentials in this repository**.

## What it does

Connects Cursor to `https://autoceo.io/mcp` so organisation **owners** on an active **trial or paid** AutoCEO plan can use Business Memory, content drafts, inbox drafts, CRM, and invoices from chat.

AutoCEO stays the system of record. Drafts by default. Publish and send need the same explicit confirm as in-app (`PUBLISH_NOW` / `SEND_NOW`). Same AI-task meters as in-app Rex. Not a free Magic Moment starter; not silent publish/send/spend.

## Install (Marketplace)

1. Install **AutoCEO** from the Cursor Marketplace (after listing is live).
2. Complete AutoCEO OAuth (Dynamic Client Registration + PKCE).
3. Sign in with the AutoCEO **owner** email/password → pick workspace → Allow.
4. Confirm tools appear (~20+). Smoke: “Who am I in AutoCEO?”

## Install (private / before marketplace)

Add to project or user `mcp.json`:

```json
{
  "mcpServers": {
    "autoceo": {
      "url": "https://autoceo.io/mcp"
    }
  }
}
```

Private URL alone is enough for customers; marketplace is discovery only.

## Docs & policy

- Connect guide: https://autoceo.io/connect
- Privacy: https://autoceo.io/privacy
- Terms: https://autoceo.io/terms
- Support: hello@autoceo.io · https://autoceo.io/contact

## Auth

OAuth 2.1 with Dynamic Client Registration. This plugin package contains **only** the public MCP URL — no client IDs, no private material, no fixed headers.

## License

MIT — packaging only. AutoCEO SaaS remains a paid/trial product at autoceo.io.
