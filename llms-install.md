# Install the Feeds MCP server

Feeds is a hosted MCP server. There is nothing to clone, build, or run. You add a URL to the MCP settings.

## Option 1: try it without an account

Add this entry to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "feeds-try": {
      "type": "streamableHttp",
      "url": "https://usefeeds.com/mcp/try"
    }
  }
}
```

This endpoint needs no key. It has two read-only tools:

- `estimate_cost` gives the monthly cost of following an account.
- `preview_posts` shows the latest posts of one X or LinkedIn account. Each address gets a small number of previews per day.

## Option 2: the full server with OAuth

```json
{
  "mcpServers": {
    "feeds": {
      "type": "streamableHttp",
      "url": "https://usefeeds.com/mcp"
    }
  }
}
```

Then select **Authorize OAuth** for the `feeds` server in the MCP Servers panel. The user signs in or creates an account in the browser. New accounts get 1,000 free credits and need no card.

## Option 3: the full server with an API key

Use this option if OAuth is not available. The user creates a key at <https://app.usefeeds.com/keys>. Ask the user to paste the key into the settings file. Do not ask for the key in the chat.

```json
{
  "mcpServers": {
    "feeds": {
      "type": "streamableHttp",
      "url": "https://usefeeds.com/mcp",
      "headers": { "Authorization": "Bearer fm_live_..." }
    }
  }
}
```

## Check the installation

1. Call `estimate_cost` with `{"sourceType": "linkedin", "cadenceMinutes": 1440}`.
2. If the call returns a monthly estimate in credits, the server works.

Before you call `create_tracker`, tell the user the estimate and set `monthlyBudgetCredits`. The skill in [`skills/feeds/SKILL.md`](skills/feeds/SKILL.md) explains this procedure.
