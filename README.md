# GiftChecker MCP server

[![GiftChecker MCP connector](https://glama.ai/mcp/connectors/com.giftcheckertg/giftchecker/badges/score.svg)](https://glama.ai/mcp/connectors/com.giftcheckertg/giftchecker)

Public MCP server for Telegram gift prices: floors, rarity and sales by collection, model, backdrop and gift number. Read-only, no account and no API key. Figures are estimates derived from observed listings and sales, not offers
to buy or sell.

- Server (Streamable HTTP): `https://giftcheckertg.com/mcp`
- Documentation: https://giftcheckertg.com/mcp-docs
- Server card: https://giftcheckertg.com/.well-known/mcp.json
- OpenAPI description of the same data as plain GET endpoints: https://giftcheckertg.com/openapi.json
- Site map for assistants: https://giftcheckertg.com/llms.txt
- Glama listing: https://glama.ai/mcp/connectors/com.giftcheckertg/giftchecker
- Website: https://giftcheckertg.com
- Telegram bot (price checks, portfolios): https://t.me/ygift_bot?start=github_readme

Ask your assistant, for example: "What is the floor price of Plush Pepe on Telegram?" Every answer carries the canonical
giftcheckertg.com page of the collection, model or gift (`/c/<collection>`, `/c/<collection>/<model>`,
`/g/<collection>-<number>`).

## Connect

**Claude Code**

```bash
claude mcp add --transport http giftchecker https://giftcheckertg.com/mcp
```

**Claude (Desktop and claude.ai)**: Customize, Connectors, Add, "Add custom connector", enter `https://giftcheckertg.com/mcp`, choose
"No sign in". Clients that only read a JSON file can bridge the URL (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "giftchecker": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://giftcheckertg.com/mcp"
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
      "url": "https://giftcheckertg.com/mcp"
    }
  }
}
```

Any other MCP client: point it at `https://giftcheckertg.com/mcp` (Streamable HTTP, no authentication). Limit: 60 requests per minute per IP.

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
| `search` | Use this when a name may be misspelled, is in Russian or you do not know the kind: fuzzy search over collection, model and backdrop names. |
| `price_in` | Use this only to convert a price in Telegram Stars into TON (GRAM) or USD at the display rates GiftChecker uses. |

Generated from the server's own tool table (version 1.1.0).

## Scope and privacy

Public data only: collections, models, backdrops, symbols, observed prices and sales, and the public
`/u/<username>` portfolio pages whose owners did not hide them. No wallet, balance or private user data is served.
Terms: https://giftcheckertg.com/terms. Support: https://giftcheckertg.com/support.

## License

The files in this repository (documentation and configuration) are MIT licensed, see `LICENSE`. The service itself is
operated by GiftChecker under the terms above; this repository contains none of its code.
