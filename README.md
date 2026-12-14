# Hedy AI Antigravity Plugin

Connects Antigravity to [Hedy AI](https://www.hedy.ai/)'s remote MCP server (`https://api.hedy.bot/mcp`) to access meeting transcripts, summaries, highlights, action items, topics, session contexts, planned sessions, and custom vocabulary.

## Included

- `plugin.json` — Plugin manifest
- `mcp_config.json` — Remote Streamable HTTP MCP server (`https://api.hedy.bot/mcp`)
- `rules/AGENTS.md` — Guardrails for OAuth 2.1 PKCE, Cloud Sync, plan tiers, and safe editing
- `skills/hedy-meeting-workflow/SKILL.md` — Pre-meeting prep, live catch-up, and post-meeting follow-up workflows
- `skills/hedy-topics-and-context/SKILL.md` — Organizing Topics, Team Topics, Session Contexts, and Custom Vocabulary

## Installation

### From GitHub (Antigravity CLI)

```bash
agy plugin install https://github.com/bmfarr/hedy-plugin
```

### Manual Installation

Clone this repository into `~/.gemini/config/plugins/hedy` (global) or `.agents/plugins/hedy` (workspace):

```bash
git clone https://github.com/bmfarr/hedy-plugin.git ~/.gemini/config/plugins/hedy
```

> **EU Data Residency:** If your Hedy account is hosted in the EU, update `url` in `mcp_config.json` to `https://eu-api.hedy.bot/mcp`.
