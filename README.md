# YGift (GiftChecker) MCP server

[![GiftChecker MCP connector](https://glama.ai/mcp/connectors/com.giftcheckertg/giftchecker/badges/score.svg)](https://glama.ai/mcp/connectors/com.giftcheckertg/giftchecker)

Public MCP server for Telegram gift prices: floors, rarity and sales by collection, model, backdrop and gift number. Read-only, no account and no API key. Figures are estimates derived from observed listings and sales, not offers
to buy or sell.

- Server (Streamable HTTP): `https://ygift.app/mcp`
- Documentation: https://ygift.app/mcp-docs
- Server card: https://ygift.app/.well-known/mcp.json
- OpenAPI description of the same data as plain GET endpoints: https://ygift.app/openapi.json
- Public snapshot feed (CC BY 4.0, CDN-cached): https://ygift.app/api/public/snapshot
- Weekly market reports (CC BY 4.0): https://ygift.app/reports (`{week}.json`, `{week}.csv`)
- Site map for assistants: https://ygift.app/llms.txt
- Glama listing: https://glama.ai/mcp/connectors/com.giftcheckertg/giftchecker
- Website: https://ygift.app
- Telegram bot (price checks, portfolios): https://t.me/ygift_bot?start=github_readme

Ask your assistant, for example: "What is the floor price of Plush Pepe on Telegram?" Every answer carries the canonical
ygift.app page of the collection, model or gift (`/c/<collection>`, `/c/<collection>/<model>`,
`/g/<collection>-<number>`).

## Quick 1-Click Install

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=ygift&config=eyJ1cmwiOiAiaHR0cHM6Ly95Z2lmdC5hcHAvbWNwIn0=) [![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-007ACC?logo=visualstudiocode)](vscode:mcp/install?%7B%22name%22%3A%20%22ygift%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A//ygift.app/mcp%22%7D)

- **Claude Code:** `claude mcp add --transport http ygift https://ygift.app/mcp`
- **Remote URL (Claude.ai / Cursor / Windsurf / ChatGPT):** `https://ygift.app/mcp`
- **Stdio bridge (`mcp-remote`):** `npx -y mcp-remote https://ygift.app/mcp`

## Connect

**Claude Code**

```bash
claude mcp add --transport http giftchecker https://ygift.app/mcp
```

**Claude (Desktop and claude.ai)**: Customize, Connectors, Add, "Add custom connector", enter `https://ygift.app/mcp`, choose
"No sign in". Clients that only read a JSON file can bridge the URL (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "giftchecker": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://ygift.app/mcp"
      ]
    }
  }
}
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "giftchecker": {
      "url": "https://ygift.app/mcp"
    }
  }
}
```

Any other MCP client: point it at `https://ygift.app/mcp` (Streamable HTTP, no authentication). Limit: 60 requests per minute per IP.

## Tools

| Tool | What it answers |
| --- | --- |
| `get_gift` | Use this to look up one numbered upgraded Telegram gift, for example Plush Pepe #9998: traits (model, backdrop, symbol), rarity, the published price estimate in Stars. |
| `get_collection` | Use this for a Telegram gift collection such as "Plush Pepe": lowest published price estimate in Stars, TON and USD, supply. |
| `get_model` | Use this for one model of a collection (for example Plush Pepe / Heart): rarity, lowest estimate in Stars, TON and USD, price estimate by backdrop and observed asks and sale floors. |
| `get_backdrop` | Use this for a backdrop colour such as "Black": rarity and observed prices. |
| `get_symbol` | Use this for a gift symbol (the pattern on a gift, for example "Beetle") and its rarity, in one collection or across all collections. |
| `get_portfolio` | Use this only when the user names a Telegram @username and wants the gifts that profile publicly shows on its GiftChecker page (/u/<username>): counts. |
| `top_collections` | Use this for the market overview: which collections trade most, have the lowest or highest ask, or the most listings, with the lowest ask in Stars, TON and USD. |
| `recent_sales` | Use this for the latest completed sales of a collection or one model in the last 90 days, with price in TON, Stars and USD, the marketplace and the date. |
| `where_to_buy` | Use this when the user wants to buy: the cheapest stored active listings of a collection, model, backdrop or one numbered gift, each with marketplace, price in Stars. |
| `compare` | Use this to compare 2 to 5 collections ("Plush Pepe"), models ("Plush Pepe / Heart") or numbered gifts ("plushpepe-9998") by price estimate, rarity and supply in one call. |
| `search` | Use this when a name may be misspelled, is in Russian or you do not know the kind: fuzzy search over collection, model, backdrop and symbol names. |
| `price_in` | Use this only to convert a price in Telegram Stars into TON (GRAM), USD, RUB or UAH at the display rates GiftChecker uses. |
| `market_movers` | Use this for the biggest 24h or 7d lowest-ask gainers and losers across public collections (from stored ask history). |
| `market_overview` | Use this for a macro snapshot of the Telegram gifts market plus the latest completed weekly report summary. |
| `recent_crafts` | Use this for the latest observed public gift crafting events, optionally filtered to one collection. |
| `price_history` | Use this for a collection's daily price history over 7d, 30d or 90d (ask log + daily sale rollups, no invented points). |

Generated from the server's own tool table (version 1.2.0, 16 tools).

## Scope and privacy

Public data only: collections, models, backdrops, symbols, observed prices and sales, and the public
`/u/<username>` portfolio pages whose owners did not hide them. No wallet, balance or private user data is served.
Terms: https://ygift.app/terms. Support: https://ygift.app/support.

## License

The files in this repository (documentation and configuration) are MIT licensed, see `LICENSE`. The service itself is
operated by GiftChecker under the terms above; this repository contains none of its code.
