# MovingRated AI

<img src="assets/icon.png" alt="MovingRated AI" width="96" height="96">

**The AI desk for moving companies.** MovingRated AI is the connector for the MovingRated Pro moving-company software. Connect it to Claude, ChatGPT, Grok, Cursor or any MCP client and ask about your leads, quotes, bookings, jobs and follow-ups in plain words. You stay in control of what it can read and change.

- Connector URL (remote MCP, Streamable HTTP): `https://crm.movingrated.com/mcp`
- Sign-in: OAuth 2.0 with PKCE. Your client discovers it automatically from `https://crm.movingrated.com/.well-known/oauth-protected-resource`.
- You need a MovingRated Pro account. The connector only reads and changes your own company's account.

## Set up

**Claude / ChatGPT / Grok (chat apps):** add a custom connector and paste the connector URL above. Sign in when asked.

**Cursor, Claude Code and other MCP clients:** add this to your MCP config (also in `.mcp.json` in this repo):

```json
{
  "mcpServers": {
    "movingrated-ai": {
      "type": "http",
      "url": "https://crm.movingrated.com/mcp"
    }
  }
}
```

## What you can ask

- "Who are my newest leads?"
- "Show tomorrow's booked jobs and crew."
- "What follow-ups are due today?"
- "Add a note to the Johnson quote."

## Privacy and support

- Support: <https://crm.movingrated.com/support> (support@movingrated.com)
- Privacy policy: <https://crm.movingrated.com/privacy>
- Terms of use: <https://crm.movingrated.com/terms>
- Website: <https://pro.movingrated.com>

## Publisher

Aurum Transfers Limited, Ocho Rios P.O., St. Ann, Jamaica.

This repository holds only the connector listing and client configuration. It contains no application code and no credentials. License: MIT.

<!-- mcp-name: com.movingrated.crm/movingrated-ai -->
