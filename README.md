# Kabal Hyperliquid MCP

Free remote MCP server for Hyperliquid whale data. No key, no signup. Streamable HTTP.

**Endpoint:** `https://91-90-81-119.sslip.io/api/hl/mcp`

Tools:

| Tool | What it returns |
|------|-----------------|
| `hl_whale_book(coin)` | % long by cohort (smart money, big losers, biggest accounts), biggest open positions, latest big moves on one coin |
| `hl_wallet(address)` | One wallet's recorded moves and realized PnL |
| `hl_liquidations` | Recent large liquidations |
| `hl_board` | Today's board: biggest moves and winners |
| `hl_leaders` | Leaderboard of tracked wallets |

Facts from Hyperliquid's public API and our own recorded stream. Never advice.

## Add to a client

Claude Code:

```
claude mcp add --transport http kabal-hyperliquid https://91-90-81-119.sslip.io/api/hl/mcp
```

Any client that takes a remote MCP URL: paste the endpoint above.

## Also free

- Telegram channel: https://t.me/kabalwhales
- Wallet tracker bot: https://t.me/kabalwhalesbot
- Web: https://www.kabal.markets/hyperliquid
- Atom feeds per coin and wallet: `/api/hl/feed/coin/<COIN>.xml`, `/api/hl/feed/wallet/<addr>.xml`
