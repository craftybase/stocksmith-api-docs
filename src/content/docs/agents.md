---
title: Agents & LLMs
description: Using the Stocksmith API with AI agents and LLMs.
---

The Stocksmith API is built to be consumed by automation and AI agents.

## MCP server

Stocksmith hosts an [MCP](https://modelcontextprotocol.io) server that connects AI
assistants to your inventory, using the Streamable HTTP transport:

```
https://mcp.stocksmith.io/mcp
```

It is read only: it never creates, changes or deletes anything. It is available on every
plan, and a trial account gets what its plan gets. The same
[rate limits](/rate-limiting/) as the REST API apply.

## Tools by plan

| Plan | Tools |
|------|-------|
| Pro, Studio, Indie | 10 tools: `ping`, `get_account`, `list_materials`, `get_material`, `list_products`, `get_product`, `list_components`, `get_component`, `list_recipes`, `get_recipe` |
| Business, Growth | 15 tools: the 10 above, plus `list_manufactures`, `get_manufacture`, `list_expenses`, `get_expense`, `list_inventory_adjustments` |

## Signing in

There are two ways to connect.

### Sign in with Stocksmith (every plan)

In an AI assistant such as Claude or ChatGPT, add the address above as a custom
connector, then sign in to Stocksmith and approve the connection. No API key is needed.
Only the account's primary user can connect an assistant. Connections are listed, and can
be revoked, under **Connected Apps** in Stocksmith.

### API key (Business and Growth)

Business and Growth accounts can instead send the same Bearer API key they use for the
REST API (see [Authentication](/authentication/)). Whether or not the key is allowed to
change data, the MCP server stays read only. A key from an account on another plan gets
`403` with `API access is not enabled for this account`.

Example client configuration:

```json
{
  "mcpServers": {
    "stocksmith": {
      "type": "http",
      "url": "https://mcp.stocksmith.io/mcp",
      "headers": { "Authorization": "Bearer live_your_key_here" }
    }
  }
}
```

## llms.txt

This site publishes an [`/llms.txt`](/llms.txt) (and `/llms-full.txt`) — a compact,
LLM-friendly index of the documentation. Point your agent or retrieval pipeline at it to
give the model accurate, current context about the API.

## Tips for agents

- Authenticate with a Bearer token (see [Authentication](/authentication/)).
- Respect pagination — iterate using the `meta` envelope (see [Pagination](/pagination/)).
- Handle `429` with `Retry-After` backoff (see [Rate Limiting](/rate-limiting/)).
- Treat the machine-readable [OpenAPI schema](/reference/) as the contract.
