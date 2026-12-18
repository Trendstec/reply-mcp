# Trendstec Reply MCP server: AI receptionist, website chat bot and Telegram bot for small businesses

Set up an AI receptionist for a small business from Claude, Cursor or any MCP client. A hosted **MCP server** and **REST API** for an AI chatbot that answers a business's **website chat** and **Telegram** from its own prices, hours and FAQs, captures **leads**, and lets **agencies** run every client from one key.

**Keywords:** MCP server, Model Context Protocol, AI receptionist, AI chatbot for small business, website chat widget, Telegram bot, customer support automation, lead capture, agency white-label, Claude Code, Claude Desktop, Cursor.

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

**Cline:** see [llms-install.md](llms-install.md).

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
| `create_webhook` | Sends new leads (`lead.captured`) and incoming messages (`message.received`) to your URL, signed with HMAC-SHA256 |
| `list_webhooks` | Your webhook subscriptions and their last delivery |
| `delete_webhook` | Stops a webhook |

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

## FAQ

**What is the Trendstec Reply MCP server?** A hosted Model Context Protocol server at https://trendstec.com/mcp that lets AI assistants like Claude set up and run Trendstec Reply, an AI receptionist for small businesses.

**Do I need to install anything?** No. It is a remote (Streamable HTTP) server; add the URL and your API key to your MCP client.

**Which channels does it support?** Website chat and Telegram today. Facebook, Instagram, WhatsApp and Google reviews can be saved as drafts until Meta and Google approve them.

**Is it free?** Free start for 7 days with up to 300 AI replies, no card; then 50 a month free, or Starter $190/yr and Pro $490/yr.

**Can agencies manage many clients?** Yes: agency keys create client workspaces and invite each owner to their own dashboard.

Also listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.trendstec/reply) as `com.trendstec/reply`.

## Support

info@trendstec.com · [trendstec.com/developers](https://trendstec.com/developers)

---

This repository holds documentation and directory manifests only. The server is hosted and operated by Trendstec. © Trendstec. All rights reserved.
