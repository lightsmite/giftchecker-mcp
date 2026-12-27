# YGift (GiftChecker) MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-app.ygift%2Fygift-blue)](https://registry.modelcontextprotocol.io/v0.1/servers/app.ygift%2Fygift/versions/latest)
[![Glama Grade A](https://img.shields.io/badge/Glama-Grade_A_(100%25_Uptime)-10B981)](https://glama.ai/mcp/connectors/app.ygift/ygift)
[![ClawHub Skill](https://img.shields.io/badge/ClawHub-ygift-purple)](https://clawhub.ai/lightsmite/ygift)
[![HOL Registry](https://img.shields.io/badge/HOL_Registry-Verified-0EA5E9)](https://hol.org/registry/agent/uaid:aid:3pQMNhBW4ryCGXkEiM9cvznRcyTienCAGS9Rq3kdksxfs5DCF1QFoQbFTkVVgbDCmo;uid=ygift_mcp;registry=hashgraph-online;proto=mcp;nativeId=https://ygift.app/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Public, strictly **read-only, zero-authentication** remote **Streamable HTTP MCP server** for **[YGift (GiftChecker)](https://ygift.app/)** — real-time price estimates (Stars, TON, USD), trait rarity, floor price history, recent sales, market movers, cheapest live listings, and public `@username` portfolios for **Telegram collectible (upgraded) gifts** (**16 tools**).

- **Remote MCP Endpoint:** `https://ygift.app/mcp`
- **Authentication:** None required (public read-only analytics).
- **Official Server Card:** [`https://ygift.app/.well-known/mcp.json`](https://ygift.app/.well-known/mcp.json)
- **Documentation:** [`https://ygift.app/mcp-docs`](https://ygift.app/mcp-docs)

---

## One-Click Install

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=YGift%20%28GiftChecker%29&connectorUrl=https%3A%2F%2Fygift.app%2Fmcp)
[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=ygift&config=eyJ1cmwiOiAiaHR0cHM6Ly95Z2lmdC5hcHAvbWNwIn0%3D)
[![Install in VS Code](https://img.shields.io/badge/Install_in-VS_Code-007ACC?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=ygift&config=%7B%22name%22%3A%20%22ygift%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fygift.app%2Fmcp%22%7D)

---

## Client Configurations

### Claude Code CLI
```bash
claude mcp add --transport http ygift https://ygift.app/mcp
```

### OpenAI Codex CLI
```bash
codex mcp add ygift --url https://ygift.app/mcp
```

### Cursor (`.cursor/mcp.json`) / Cline / Windsurf
```json
{
  "mcpServers": {
    "ygift": {
      "type": "http",
      "url": "https://ygift.app/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "ygift": {
      "type": "http",
      "url": "https://ygift.app/mcp"
    }
  }
}
```

### Zed (`settings.json`)
```json
{
  "context_servers": {
    "ygift": {
      "url": "https://ygift.app/mcp"
    }
  }
}
```

### Goose (`~/.config/goose/config.yaml`)
```yaml
extensions:
  ygift:
    type: streamable_http
    uri: https://ygift.app/mcp
    enabled: true
```

---

## 16 Read-Only Tools

| Category | Tools |
|---|---|
| **Valuation & Traits** | `get_gift`, `get_collection`, `get_model`, `get_backdrop`, `get_symbol`, `price_in` |
| **Market & Listings** | `where_to_buy`, `top_collections`, `recent_sales`, `price_history`, `market_movers`, `market_overview`, `recent_crafts` |
| **Search & Portfolios** | `search`, `compare`, `get_portfolio` |

## Example Prompts

- *"What is Plush Pepe #9998 worth right now in TON, Stars, and USD?"*
- *"Where can I buy the cheapest Durov's Cap listings right now?"*
- *"Which Telegram gift collections had the biggest 24h volume and floor gains?"*

## Links

- Website & Live Market: https://ygift.app/
- Claude Plugin Bundle: https://github.com/lightsmite/ygift-plugin
- Privacy Policy: https://ygift.app/privacy
- Terms of Service: https://ygift.app/terms
- Support: https://ygift.app/support
