# Sextanta ASO — free App Store MCP server

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.sextanta%2Faso-6e56cf)](https://registry.modelcontextprotocol.io/v0/servers?search=com.sextanta/aso)

A free remote [MCP](https://modelcontextprotocol.io) server that gives AI assistants live App Store Optimization (ASO) data: App Store search results, app details with version and rating history, Apple keyword popularity, and a check of your title, subtitle and keyword field with App Review risks.

**Server URL:** `https://api.sextanta.com/mcp` — Streamable HTTP, no account, no API key.

Docs in 8 languages: [sextanta.com/mcp](https://sextanta.com/mcp/)

## Connect

**Claude** (web, desktop): Settings → Connectors → Add custom connector → paste the URL, no authentication.

**Claude Code**

```sh
claude mcp add --transport http sextanta-aso https://api.sextanta.com/mcp
```

**Cursor** — `~/.cursor/mcp.json` or `.cursor/mcp.json`

```json
{ "mcpServers": { "sextanta-aso": { "url": "https://api.sextanta.com/mcp" } } }
```

**VS Code** (GitHub Copilot agent mode) — `.vscode/mcp.json`

```json
{ "servers": { "sextanta-aso": { "type": "http", "url": "https://api.sextanta.com/mcp" } } }
```

**ChatGPT**: turn on Developer mode in the connector (app) settings under Advanced, then create a connector with the URL and no authentication. Availability depends on the ChatGPT plan.

Any other client with remote MCP support (Streamable HTTP) works with the URL alone.

## Tools

| Tool | What it returns |
|---|---|
| `search_app_store` | Top iPhone App Store results for a query in one country (up to 12, ranking order), with rating and rating count |
| `get_app` | One app by id: title, subtitle, developer, rating, current version and release notes, plus collected history of versions, title/subtitle changes and daily ratings |
| `keyword_popularity` | Apple Search Ads popularity (5–100) for up to 20 keywords in one country |
| `check_metadata` | Title, subtitle and keyword field check: limits, wasted characters, a cleaned keyword field, indexed localizations, risky claims, App Review risks with guideline numbers |
| `assistant_questions` | 8–10 questions people would ask ChatGPT, Gemini or Perplexity when looking for an app like yours |

All tools are read-only. Nothing in App Store Connect is touched.

## Agent skill

[`skills/app-store-aso-audit`](skills/app-store-aso-audit/SKILL.md) is a ready-made ASO audit for Claude Code, Cursor, Codex and other agents that read `SKILL.md`. It uses the MCP tools when they are connected and falls back to plain HTTPS calls when they are not.

```sh
npx skills add kodsgn/sextanta-aso-mcp
```

Or copy the folder into `~/.claude/skills/` (Claude Code) or your agent's skills directory.

## Limits

- 300 tool calls a day per network
- 100 new App Store searches and 300 new app pages a day per network (repeats within 6 hours come from cache)
- 200 keywords of popularity a day per network
- 3 sets of assistant questions a day per network

## Privacy

Prompts and conversations are not sent to the server — only tool arguments such as a search term or an app id. What is kept: search terms checked with `keyword_popularity` stay in Sextanta's shared popularity cache and its daily history (not linked to who asked); App Store search results are cached for up to 6 hours; public App Store data the tools read is added to Sextanta's shared history of public data. `assistant_questions` sends the app's public name, subtitle and release notes to DeepSeek to write the questions. Limits are counted per network with a hashed tag, not an IP address (or by your license, with a Sextanta API token). See the [privacy policy](https://sextanta.com/privacy/) and [terms](https://sextanta.com/terms/).

## More

The [Sextanta app for Mac](https://sextanta.com/) tracks your own apps every day: rankings over time, keyword ideas, texts for each storefront, Google Play, sales reports — with a local MCP server for your private data.

App Store and Apple are trademarks of Apple Inc. Sextanta is not affiliated with Apple.
