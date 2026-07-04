---
name: setup-chatbakers-mcp
description: >
  Connect and verify the ChatBakers MCP server so agents can read AI visibility,
  citation, competitor, prompt, and topic data. Use when setting up ChatBakers in
  Claude Code, Claude Desktop, Cursor, or any MCP-capable agent, or when ChatBakers
  MCP calls fail with authentication or connection errors.
---

# Setup ChatBakers MCP

## Get a key

Create an API key at [app.chatbakers.com](https://app.chatbakers.com) under Settings, then Organization, then API keys. The key (`cbk_live_...`) is displayed once at creation, so store it immediately.

Agencies managing multiple client organizations can instead create one `cbk_agency_live_...` key under Agency settings, then API keys.

## Configure

For agents that speak HTTP MCP directly (Claude Code, Cursor, and most others):

```json
{
  "mcpServers": {
    "chatbakers": {
      "url": "https://app.chatbakers.com/mcp",
      "headers": { "Authorization": "Bearer cbk_live_YOURKEYSECRET" }
    }
  }
}
```

Claude Desktop only reads stdio configs, so wrap the endpoint with `mcp-remote`:

```json
{
  "mcpServers": {
    "chatbakers": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://app.chatbakers.com/mcp",
        "--header",
        "Authorization: Bearer cbk_live_YOURKEYSECRET"
      ]
    }
  }
}
```

Agency keys additionally send an `X-Client-Org-Slug` header naming the client organization; switch clients by changing that header value.

Never paste real keys into chat transcripts, committed files, or shared documents.

## Verify

1. Restart the agent so the MCP config reloads.
2. Call `list_websites`.
3. Confirm the expected website(s) come back with their IDs. Every other ChatBakers tool takes one of these `websiteId` values.
4. Call `get_dashboard` with a returned `websiteId` as a data smoke test.

## Troubleshooting

- Authentication failed: the bearer header is malformed or the key was revoked. Regenerate under Settings, then API keys.
- Empty `list_websites`: the key belongs to an organization with no websites, or an agency key is missing the `X-Client-Org-Slug` header.
- Tools missing from the agent's tool list: the agent did not reload config; restart it.

Full setup docs: https://chatbakers.com/docs/mcp/
