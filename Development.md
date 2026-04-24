# Development

## Requirements

- **Node.js >= 22**
- **TypeScript** (installed via `npm install`)

## Project Structure

```
src/
├── main.ts                    # Entry point
├── types.ts                   # Shared type definitions
├── mcp/
│   ├── server.ts              # MCP server bootstrap
│   ├── tool-registry.ts       # Tool registration + execution pipeline
│   ├── response-formatter.ts  # MCP response shaping
│   └── transports/
│       ├── stdio.ts           # stdio transport
│       └── http.ts            # HTTP/SSE transport
├── domain/
│   ├── tools/
│   │   ├── index.ts           # Tool aggregation
│   │   ├── tool-definition.ts # Tool interface
│   │   ├── system-tools.ts    # get_system_status
│   │   ├── interface-tools.ts # list_interfaces, create_vlan
│   │   ├── ip-tools.ts        # manage_ip_address
│   │   ├── dhcp-tools.ts      # list_dhcp_leases
│   │   ├── route-tools.ts     # list_routes, manage_route
│   │   └── firewall-tools.ts  # list_firewall_rules, manage_firewall_rule
│   └── errors/
│       ├── error-types.ts     # MikroMCPError + ErrorCategory
│       └── error-enricher.ts  # HTTP/network error → MikroMCPError
├── adapter/
│   ├── rest-client.ts         # RouterOS REST client (undici)
│   ├── connection-pool.ts     # Client pooling
│   ├── circuit-breaker.ts     # Circuit breaker
│   ├── retry-engine.ts        # Exponential backoff + jitter
│   ├── query-builder.ts       # Filter/pagination query construction
│   ├── response-parser.ts     # RouterOS response normalization
│   └── tls-manager.ts         # TLS/mTLS agent configuration
├── config/
│   ├── app-config.ts          # Env-var based app config
│   ├── router-registry.ts     # YAML router registry
│   └── secrets.ts             # Credential resolution
└── observability/
    ├── logger.ts              # pino structured logger
    └── correlation.ts         # Per-request correlation IDs
```

## Scripts

```bash
npm run dev          # tsx watch (hot reload)
npm run build        # tsup → dist/
npm run test         # vitest (run once)
npm run test:watch   # vitest (watch mode)
npm run typecheck    # tsc --noEmit
npm run lint         # eslint src/
npm run format       # prettier --write
```

## Running Tests

```bash
npm test
```

Tests live in `test/unit/` and cover the adapter layer (circuit breaker, retry engine, query builder, response parser) and all domain tools. No network or real router required.

## Debugging with MCP Inspector

[MCP Inspector](https://github.com/modelcontextprotocol/inspector) is an interactive browser UI for exploring and calling MCP tools without a full AI client.

**Launch against the built server:**

```bash
npm run build

ROUTER_CORE01_USER=mcp-api \
ROUTER_CORE01_PASS=your-password \
MIKROMCP_CONFIG_PATH=config/routers.yaml \
  npx @modelcontextprotocol/inspector node dist/main.js
```

**Or against the dev server (hot-reload):**

```bash
ROUTER_CORE01_USER=mcp-api \
ROUTER_CORE01_PASS=your-password \
MIKROMCP_CONFIG_PATH=config/routers.yaml \
  npx @modelcontextprotocol/inspector npm run dev
```

Inspector opens at `http://localhost:5173`. From there you can browse all tools and their JSON schemas, call tools directly, and inspect raw responses including `structuredContent`.

**Typical workflow when adding a new tool:**

1. Add your tool and run `npm run dev`.
2. Launch Inspector.
3. Find your tool, call it with sample inputs, confirm the response shape.
4. Fix any issues, then write the unit test to cover that shape.
5. Run `npm test` and `npm run typecheck` before opening a PR.
