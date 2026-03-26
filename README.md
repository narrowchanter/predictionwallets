# Prediction Wallets

Track and compare Polymarket wallet performance.

## Features

- **Multi-wallet tracking** - Add, rename, reorder, remove wallets
- **Portfolio stats** - Value (positions + USDC.e), PnL, win rate, volume
- **PnL chart** - Filterable by 1H, 12H, 24H, 1W, 1M, 3M, ALL
- **Compare mode** - Aggregate or compare specific wallets
- **Drag-to-reorder** - Organize wallet order
- **On-chain USDC.e** - Live balance from Polygon
- **MCP wallet tools** - Fetch single-wallet and multi-wallet balances over stdio

## Architecture

```text
Browser / External Client → REST API (/v1) → Shared wallet balance service → Polymarket Data API + Polygon RPC
LLM / MCP Client          → MCP adapter     → Shared wallet balance service
```

Today, the app still uses the edge function (`supabase/functions/polymarket-proxy`) to proxy requests to Polymarket's API, handle CORS, and paginate through closed positions and trades. The REST spec below describes the planned public API direction on top of the shared wallet-balance services.

## API Direction

PredictionWallets is moving toward a REST-first API surface. REST is the primary contract for external integrations, while MCP remains supported as a thin adapter over the same shared wallet-balance services for LLM and tool-calling clients.

See [docs/REST_API_SPEC.md](docs/REST_API_SPEC.md) for the proposed REST endpoints, schemas, auth model, rate limits, caching, observability, and rollout plan.

## Setup

```sh
npm install
cp .env.example .env
# Add Supabase credentials to .env
npm run dev
```

Runs on `http://localhost:3001`

## MCP Server

Start the stdio MCP server locally:

```sh
npm run mcp
```

Example client configuration:

```json
{
  "mcpServers": {
    "predictionwallets": {
      "command": "tsx",
      "args": ["mcp/server.ts"],
      "cwd": "/absolute/path/to/predictionwallets"
    }
  }
}
```

The current MCP server remains available for tool-driven workflows, but new integrations should target the REST contract described in [docs/REST_API_SPEC.md](docs/REST_API_SPEC.md).

Use the MCP entrypoint directly for client configs so `StdioServerTransport` keeps stdout clean for JSON-RPC. If your client does not resolve local project binaries, point `command` to `/absolute/path/to/predictionwallets/node_modules/.bin/tsx` instead of wrapping the server with `npm run`.

Available tools:

```json
{
  "name": "get_wallet_balance",
  "arguments": {
    "walletAddress": "0x1234567890abcdef1234567890abcdef12345678",
    "chain": "polygon"
  }
}
```

```json
{
  "name": "get_multi_wallet_balances",
  "arguments": {
    "walletAddresses": [
      "0x1234567890abcdef1234567890abcdef12345678",
      "0xabcdef1234567890abcdef1234567890abcdef12",
      "0x1234567890ABCDEF1234567890ABCDEF12345678"
    ],
    "chain": "polygon"
  }
}
```

Response shape highlights:

- `chain` defaults to `polygon`.
- `wallets[*].totals.usd` returns the per-wallet total.
- `wallets[*].tokenBreakdown` returns normalized portfolio and token line items.
- `wallets[*].error` is populated for invalid addresses or upstream partial failures.
- Multi-wallet requests dedupe addresses case-insensitively and currently allow up to `25` unique wallets per call.

Example multi-wallet response excerpt:

```json
{
  "chain": "polygon",
  "timestamp": "2026-03-11T17:00:00.000Z",
  "wallets": [
    {
      "walletAddress": "0x1234567890abcdef1234567890abcdef12345678",
      "totals": { "usd": 135.75, "assetsTracked": 2 },
      "tokenBreakdown": [
        {
          "symbol": "POLYMARKET_PORTFOLIO",
          "assetType": "portfolio",
          "valueUsd": 125.5
        },
        {
          "symbol": "USDC.e",
          "assetType": "token",
          "valueUsd": 10.25
        }
      ],
      "error": null
    }
  ],
  "summary": {
    "requested": 3,
    "unique": 2,
    "duplicatesRemoved": 1,
    "successful": 1,
    "failed": 1
  }
}
```
