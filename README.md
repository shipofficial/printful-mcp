# Printful MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-shipofficial-printful-mcp-575322d5/badge.svg)](https://www.tensorblock.co/mcp/servers/github-shipofficial-printful-mcp-575322d5)
[![shipofficial/printful-mcp MCP server](https://glama.ai/mcp/servers/shipofficial/printful-mcp/badges/score.svg)](https://glama.ai/mcp/servers/shipofficial/printful-mcp)

> Unofficial demo server. Not affiliated with or endorsed by Printful.

Curated [Model Context Protocol](https://modelcontextprotocol.io) server for the Printful API: **21 task-level tools** (from 56 raw API operations), compact schemas, safety annotations on every tool, retries with backoff, and structured errors an agent can act on.

**Safe by default:** the server starts read-only. Set `PRINTFUL_ENABLE_WRITES=1` to expose write tools, and additionally `PRINTFUL_ENABLE_DESTRUCTIVE=1` for destructive ones.

## Tools
| Tool | Tier | What it does |
|---|---|---|
| `printful_get_stores` | read | List the stores connected to the account (id, name, type) |
| `printful_list_catalog_products` | read | List Printful's blank catalog products (t-shirts, mugs, posters, ...), optionally by categ |
| `printful_get_catalog_product` | read | Get one catalog product with all its variants (sizes, colors), prices, print areas and ava |
| `printful_get_catalog_variant` | read | Get one catalog variant by variant id (size and color) with price, stock status and its pr |
| `printful_list_catalog_categories` | read | List catalog categories (id, title, parent) to filter catalog products. |
| `printful_list_sync_products` | read | List the store's sync products (designs on catalog items), optionally by status or categor |
| `printful_get_sync_product` | read | Get one sync product with its sync variants, retail prices, SKUs and print files. |
| `printful_list_warehouse_products` | read | List products stored in Printful warehouses, searchable by name, with stock quantities. |
| `printful_get_statistics` | read | Get store statistics (sales, costs, profit) for a date range |
| `printful_list_orders` | read | List orders, optionally by status (draft, pending, inprocess, fulfilled, canceled, ...), w |
| `printful_get_order` | read | Get one order by Printful id or by external id prefixed with @ (for example @my-order-123) |
| `printful_estimate_order_costs` | read | Estimate item, shipping and tax costs for an order without creating it |
| `printful_calculate_shipping_rates` | read | Get available shipping methods and prices for a recipient address and a list of items. |
| `printful_get_file` | read | Get one file from the Printful file library by id (status, preview URL, dimensions). |
| `printful_add_file` | write | Add a design file to the Printful file library from a public URL and get its file id for u |
| `printful_create_order` | write | Create a DRAFT order (recipient, items, optional shipping method) |
| `printful_confirm_order` | write | Confirm a draft order so Printful charges the account and sends it to production |
| `printful_create_sync_product` | write | Create a product in the store by placing design files on catalog variants (sync_product pl |
| `printful_update_sync_variant` | write | Update one sync variant's retail price, sku or print files |
| `printful_cancel_order` | destructive | Cancel an order that is still draft or not yet in production |
| `printful_delete_sync_product` | destructive | Permanently delete a sync product and all its sync variants from the store |

## Install

### Claude Desktop
Add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "printful-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/printful-mcp",
        "printful-mcp"
      ],
      "env": {
        "PRINTFUL_API_TOKEN": "..."
      }
    }
  }
}
```

### Cursor
Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):
```json
{
  "mcpServers": {
    "printful-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/printful-mcp",
        "printful-mcp"
      ],
      "env": {
        "PRINTFUL_API_TOKEN": "..."
      }
    }
  }
}
```

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "printful-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/printful-mcp",
        "printful-mcp"
      ],
      "env": {
        "PRINTFUL_API_TOKEN": "..."
      }
    }
  }
}
```

### Remote (Streamable HTTP) / Docker
```bash
docker build -t printful-mcp . && docker run -p 8000:8000 --env-file .env printful-mcp
# MCP endpoint: http://localhost:8000/mcp   health: /healthz
```
Or locally: `printful-mcp --transport http --port 8000`.

## Configuration
| Variable | Purpose |
|---|---|
| `PRINTFUL_API_TOKEN` | bearer credential |
| `PRINTFUL_BASE_URL` | Override API base URL (default https://api.printful.com) |
| `PRINTFUL_ENABLE_WRITES` | 1 = expose write tools (default 0: read-only) |
| `PRINTFUL_ENABLE_DESTRUCTIVE` | 1 = also expose destructive tools (requires ENABLE_WRITES=1) |
| `PRINTFUL_TIMEOUT_S` | Upstream request timeout seconds (default 30) |
| `PRINTFUL_MAX_RETRIES` | Retries on 429/5xx with exponential backoff (default 3) |
| `PRINTFUL_RATE_LIMIT_RPS` | Client-side rate limit (default 2) |
| `PRINTFUL_HTTP_BEARER_TOKEN` | HTTP mode: require this bearer token from MCP clients |
| `PRINTFUL_CREDENTIAL_PASSTHROUGH` | HTTP mode: 1 = read upstream creds per request from X-Upstream-<ENV-NAME> headers |

## Reliability
- Exponential backoff with jitter on 429/5xx, honoring `Retry-After`; non-idempotent writes are only retried on 429.
- Request timeouts, optional client-side rate limit, response pruning (nulls removed, long lists capped, size limit).
- Errors are returned as JSON: `{"error": {"type", "message", "status", "hint", "retryable"}}`.

## Provenance
Generated by mcpgen 0.1.0 from spec `API Documentation | Printful` v1.0 (sha256 `7dd1a46a39ac…`). See `QUALITY.md` for the latest test scorecard.

## Development and tests

```bash
pip install -e . pytest pyyaml
pytest -q tests                                   # smoke test
PYTHONPATH=. python harness/run.py --server-dir . --spec spec/openapi.json --out reports   # full mock-API harness + scorecard
```

The harness starts a local mock API generated from the pinned OpenAPI spec snapshot in `spec/`, drives this server over
stdio and Streamable HTTP, invokes every tool, and checks safety, schema and packaging rules. It uses no vendor keys.
`harness/`, `mcpgen/` and `monitor/specdiff.py` are the ShipOfficial toolchain (see https://github.com/shipofficial/mcpgen).
CI (`.github/workflows/ci.yml`) runs the same checks on Python 3.11-3.13.

## Glama listing

This server is listed on Glama: [shipofficial/printful-mcp on Glama](https://glama.ai/mcp/servers/shipofficial/printful-mcp). The listing shows the server's tools and its Glama quality score, and lets you test the server online with [MCP Inspector](https://glama.ai/mcp/inspector). The hosted remote endpoint is listed as a Glama connector: [dev.shipofficial/printful](https://glama.ai/mcp/connectors/dev.shipofficial/printful).

## Maintainer
Maintained by [ShipOfficial](https://shipofficial.dev) · repository: https://github.com/shipofficial/printful-mcp · registry name: `dev.shipofficial/printful` · hosted endpoint: `https://mcp.shipofficial.dev/printful/mcp`

