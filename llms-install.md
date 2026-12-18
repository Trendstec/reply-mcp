# Installing the Trendstec Reply MCP server

This is a **hosted, remote** MCP server. There is nothing to download, build or run locally.

- URL: `https://trendstec.com/mcp`
- Transport: Streamable HTTP
- Auth: header `Authorization: Bearer trk_...`

## 1. Get a key (the user does this)

1. Free sign-up at https://trendstec.com/reply (no card).
2. Create an API key at https://trendstec.com/app/developers. Keys start with `trk_`.

Ask the user to put the key into the config themselves. Never ask them to paste it into the chat.

## 2. Add the server

For Cline, add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "trendstec-reply": {
      "type": "streamableHttp",
      "url": "https://trendstec.com/mcp",
      "headers": { "Authorization": "Bearer trk_YOUR_KEY" },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Other clients use the same URL and header (`"type": "http"` in Claude Desktop, Cursor and Windsurf).

## 3. Check it works

Call `get_status`. It returns the workspace, plan, AI replies left and live channels. If it returns 401, the key is wrong or revoked.

## 4. First task

"Set up Trendstec Reply for example.com: read the site, open 8 to 5 on weekdays, switch on the website chat and give me the embed code."

That runs `teach_from_website`, `upsert_rules` and `setup_website_chat`. Read-only tools carry `readOnlyHint`, so they are safe to auto-approve.
