# Trendstec Reply MCP server

Set up an AI receptionist for a small business from Claude, Cursor or any MCP client.

[Trendstec Reply](https://trendstec.com/reply) answers a business's website chat and Telegram, day and night, from its own prices, hours and FAQs, and captures the leads. This hosted MCP server lets an AI assistant do the whole setup: read the business's website, set its hours and answers, switch on the website chat, connect a Telegram bot and pull the leads. Agencies run every client from one key.

- **Server URL:** `https://trendstec.com/mcp` (Streamable HTTP, hosted: nothing to install)
- **Auth:** `Authorization: Bearer trk_...`. Create a key at [trendstec.com/app/developers](https://trendstec.com/app/developers) after a free sign-up at [trendstec.com/reply](https://trendstec.com/reply)
- **Docs:** [trendstec.com/developers](https://trendstec.com/developers)

## Connect

**Claude Code**

```bash
claude mcp add --transport http trendstec-reply https://trendstec.com/mcp \
  --header "Authorization: Bearer trk_YOUR_KEY"
```

**Claude Desktop, Cursor, Windsurf and other MCP clients**

```json
{
  "mcpServers": {
    "trendstec-reply": {
      "type": "http",
      "url": "https://trendstec.com/mcp",
      "headers": { "Authorization": "Bearer trk_YOUR_KEY" }
    }
  }
}
```

Then ask: *"Set up Trendstec Reply for example.com: read the site, open 8 to 5 on weekdays, switch on the website chat and give me the embed code."*

## Tools

| Tool | What it does |
|---|---|
| `get_status` | Plan, AI replies left, live channels, website chat embed code |
| `teach_from_website` | Reads the business's site (or pasted text) into facts the AI answers from |
| `upsert_rules` | Welcome message, business hours, keyword replies, facts |
| `setup_website_chat` | Switches on the AI website chat, returns the one-line embed code |
| `connect_telegram` | Connects a Telegram bot from its @BotFather token |
| `list_leads` | Leads captured, with the AI's summary and stage |
| `draft_channel` | Saves Facebook, Instagram, WhatsApp or Google reviews as a draft until approved |
| `create_checkout` | Paystack link for a yearly plan |
| `create_client` | Agency: new client workspace |
| `list_clients` | Agency: client workspaces and usage |
| `invite_owner` | Agency: emails the client their own dashboard login |

## Channels

Live today: **website chat** and **Telegram**. Facebook, Instagram, WhatsApp and Google reviews can be saved as drafts and connected once Meta and Google approve them; no date is promised.

## Pricing and limits

Free start: 7 days, up to 300 AI replies, no card. Then 50 AI replies a month for free, or a yearly plan: Starter $190/yr (1,000 AI replies a month) or Pro $490/yr (5,000). 60 requests a minute per key. Agency keys can hold 3 clients on the free start at a time.

## REST

Every tool is also plain HTTP under `https://trendstec.com/api/v1/mcp/`, for example:

```bash
curl https://trendstec.com/api/v1/mcp/status -H "Authorization: Bearer trk_YOUR_KEY"
```

## Claude skill

[`skills/trendstec-reply/SKILL.md`](skills/trendstec-reply/SKILL.md) teaches Claude the setup workflow (`/deploy-trendstec-bot`).

## Support

info@trendstec.com · [trendstec.com/developers](https://trendstec.com/developers)

---

This repository holds documentation and directory manifests only. The server is hosted and operated by Trendstec. © Trendstec. All rights reserved.
