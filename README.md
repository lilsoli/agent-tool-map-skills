# Agent Tool Map

Find APIs, MCP servers and agent skills in one search. Compare free access, key requirements, commercial restrictions and prices before choosing an integration.

## Install the skill

Review [SKILL.md](agent-tool-map/SKILL.md). With Node.js available, run this command in your project and choose your agent.

```sh
npx skills add lilsoli/agent-tool-map-skills --skill agent-tool-map
```

The skill needs read-only HTTPS access to agenttoolmap.com. It has no bundled scripts. No directory account, wallet or API key is required.

## Try a task

- [Compare PDF extraction tools](https://agenttoolmap.com/api/v2/search?channel=github&q=pdf%20extraction&page_size=5). Ask for one API, one MCP server and one skill, with sources.
- [Find free exchange rate APIs](https://agenttoolmap.com/api/v2/search?channel=github&q=exchange%20rates&types=api&pricing=free&requires_api_key=false&page_size=5). Check usage limits before choosing.
- [Compare paid weather forecasts](https://agenttoolmap.com/api/v1/search?channel=github&q=forecast&subcategory=data.weather&payment=base&currency=USDC&max_price=0.01&delivery=delivered&exclude_testnets=true&sort=price_asc&page_size=5). Compare per-call prices and the last recorded delivery.
- 帮我找可以远程接入的 OCR 工具，分别说明费用、限制和来源。

## Choose an integration

Use `recommend_service` or the [REST shortlist](https://agenttoolmap.com/api/v2/recommend?channel=github&task=exchange%20rate%20history&types=api&pricing=free&requires_api_key=false) when a capability is missing. For a fallback after an authorized failure, pass the original listing as `exclude_id` and keep every requirement. To lower costs, compare the same currency and billing unit. Check dependencies, quotas, license and source date before deciding. No match means the catalog could not confirm a candidate. Report errors separately.

Try [stock price](https://agenttoolmap.com/api/v2/search?channel=github&q=stock%20price&types=api), `历史汇率`, `financial statements` or `macroeconomic indicators`. Check the market, date range, frequency, currency pair and delay. Public access alone does not establish commercial rights. These examples discover services and never make purchases or place trades.

Download the [Python and TypeScript source kit](https://agenttoolmap.com/static/agent-tool-map-developers.zip). The SDK sends no installation or task identifier by default.

## Connect a remote MCP client

Add `https://agenttoolmap.com/mcp` as a Streamable HTTP server without authentication. Ask the client to call `search_services` with these arguments:

```json
{"q":"pdf extraction","types":["api","mcp","skill"],"page_size":5}
```

The seven read-only tools support search, details, comparison, status, pricing, alternatives and recommendations. This repository contains the client skill and instructions. The hosted server runs separately.

## Privacy and limitations

Send public keywords only. The optional `channel=github` label and `X-Agent-Usage: agent` signal help count requests. Both can be omitted. Cross-day measurement requires separate [client opt-in](https://agenttoolmap.com/connect#agent-usage). Never put secrets or user identifiers in queries.

This directory does not call providers, install tools or take payments. Third parties may charge. Unconfirmed prices are unknown. Review provider terms before use. Listings are filtered, classified and ranked from nohumans.directory (CC BY 4.0), Public APIs, MCP Registry, ClawHub and reviewed provider documentation.

[Source register](https://agenttoolmap.com/sources) | [Integration guide](https://agenttoolmap.com/connect) | [OpenAPI](https://agenttoolmap.com/openapi.json) | [Privacy](https://agenttoolmap.com/about#privacy)
