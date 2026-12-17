# Directory submissions: Trendstec Reply MCP

Same facts everywhere:
- Name: Trendstec Reply
- URL: https://trendstec.com/mcp (Streamable HTTP, hosted, auth: Bearer key)
- Repo: https://github.com/MylesNdlovu/trendstec-reply-mcp (docs and manifests only)
- Docs: https://trendstec.com/developers
- Category: Customer support / Business tools / Communication
- Tags: ai-receptionist, chatbot, customer-support, lead-capture, telegram, website-chat, small-business, agency, crm
- Short (80 chars): AI receptionist for small businesses: website chat, Telegram, rules and leads.
- Long: Set up Trendstec Reply from your AI assistant. Read a business's website into answers, set its hours and keyword replies, switch on the AI website chat (embed code returned) and connect a Telegram bot, then pull captured leads. Agency keys create and manage client workspaces. Hosted: nothing to install. Free start for 7 days.

| # | Directory | How | Needs |
|---|---|---|---|
| 1 | Official MCP Registry | `mcp-publisher login http --domain trendstec.com` + `mcp-publisher publish` (server.json) | key file served at trendstec.com/.well-known/mcp-registry-auth |
| 2 | GitHub MCP Registry | Pulls from the official registry | 1 done |
| 3 | Smithery | smithery.ai → Add server → external URL | GitHub login |
| 4 | Glama | glama.ai/mcp/servers → Add server (repo URL) | public repo |
| 5 | PulseMCP | pulsemcp.com/submit | form |
| 6 | MCPServers.org | mcpservers.org/submit | form |
| 7 | MCP.so | mcp.so/submit (GitHub issue) | GitHub login |
| 8 | Skills directory (skillsmp / claude skills hubs) | submit repo with skills/trendstec-reply/SKILL.md | public repo |
| 9 | SkillHub | submit repo | public repo |
| 10 | awesome-mcp-servers (punkpeye) | PR: add under "Customer Support" | GitHub |
| 11 | awesome-claude-skills | PR: add the skill | GitHub |

awesome-mcp-servers line:
- [MylesNdlovu/trendstec-reply-mcp](https://github.com/MylesNdlovu/trendstec-reply-mcp) ☁️ - AI receptionist for small businesses: teach it from a website, set hours and keyword replies, switch on AI website chat and Telegram, pull leads. Agency keys manage client workspaces.

awesome-claude-skills line:
- [trendstec-reply](https://github.com/MylesNdlovu/trendstec-reply-mcp/tree/main/skills/trendstec-reply) - Deploy an AI receptionist (website chat + Telegram) for a business from its website, via the Trendstec Reply MCP server.
