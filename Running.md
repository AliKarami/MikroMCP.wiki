# Running

## Development

```bash
npm run dev
```

Uses `tsx watch` — restarts on file changes. Logs are pretty-printed via `pino-pretty`.

## Production

```bash
npm run build
npm start
```

Builds to `dist/main.js` (ESM via `tsup`), then runs it with Node.

## HTTP Transport

```bash
MIKROMCP_TRANSPORT=http MIKROMCP_PORT=3000 \
MIKROMCP_CONFIG_PATH=config/routers.yaml \
ROUTER_CORE01_USER=mcp-api ROUTER_CORE01_PASS=secret \
  npm start
```

See [Configuration](Configuration#httpsse-transport) for full HTTP transport details.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `ROUTER_AUTH_FAILED` | Wrong credentials or user lacks `api`/`rest-api` policy |
| `ROUTER_UNREACHABLE` | Router IP/port unreachable; check firewall and service enabled |
| `CONFIGURATION` error on startup | `MIKROMCP_CONFIG_PATH` is wrong or YAML is invalid |
| No tools visible in client | Restart the client after updating `mcpServers` config |

Add `MIKROMCP_LOG_LEVEL=debug` for verbose output.
