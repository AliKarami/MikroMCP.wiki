# Architecture

## System Overview

```
MCP Client (Claude, Cursor, etc.)
        │  stdio or HTTP/SSE (JSON-RPC 2.0)
        ▼
┌─────────────────────────────────┐
│         MikroMCP Server         │
│                                 │
│  Tool Registry                  │
│    ├── get_system_status        │
│    ├── list_interfaces          │
│    ├── create_vlan              │
│    ├── manage_ip_address        │
│    ├── list_dhcp_leases         │
│    ├── list_routes              │
│    ├── manage_route             │
│    ├── list_firewall_rules      │
│    └── manage_firewall_rule     │
│                                 │
│  Per-call pipeline:             │
│    Correlation ID → Circuit     │
│    Breaker → Retry Engine →     │
│    RouterOS REST Client         │
└──────────────┬──────────────────┘
               │ HTTPS / REST
       ┌───────┴────────┐
  RouterA          RouterB ...
(RouterOS 7.x)
```

## Layers

| Layer | Path | Responsibility |
|---|---|---|
| Entry point | `src/main.ts` | Boot, transport wiring, shutdown |
| MCP server | `src/mcp/` | Tool registration, response formatting |
| Tools | `src/domain/tools/` | Business logic, validation, idempotency |
| Adapter | `src/adapter/` | REST client, retry, circuit breaker, TLS, connection pool |
| Config | `src/config/` | App config (env vars), router registry (YAML), credential resolution |
| Observability | `src/observability/` | Structured logging (pino), correlation IDs |
| Errors | `src/domain/errors/` | Typed error taxonomy, enrichment |

## Key Design Decisions

**Idempotent writes** — every write tool checks for existing state before acting. Adding something that already exists with the same config returns success; adding it with a conflicting config returns a `CONFLICT` error with a recovery hint.

**Read vs. write pipeline** — read-only tools go through the retry engine (exponential backoff on transient failures). Write tools skip retry to prevent partial-apply double-fires, but still go through the circuit breaker.

**Per-router circuit breaker** — each router has an independent circuit breaker. One unreachable router doesn't affect tools targeting other routers.

**No secrets in responses** — credentials are resolved once at startup via `src/config/secrets.ts` and are never passed to tool handlers or included in logs.

**Structured + human-readable responses** — every tool returns a `content` string (human-readable) and a `structuredContent` object (machine-parseable JSON). AI clients can use whichever form fits their context.
