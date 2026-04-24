# Configuration

## Router Registry

Copy the example config and fill in your routers:

```bash
cp config/routers.example.yaml config/routers.yaml
```

```yaml
# config/routers.yaml
routers:
  core-01:
    host: "10.0.0.1"
    port: 443
    tls:
      enabled: true
      rejectUnauthorized: false   # set true when using a valid CA cert
      # ca: "/path/to/ca.pem"    # optional: pin a specific CA
    credentials:
      source: "env"
      envPrefix: "ROUTER_CORE01" # reads ROUTER_CORE01_USER + ROUTER_CORE01_PASS
    tags: ["datacenter", "core"]
    rosVersion: "7.14"

  edge-01:
    host: "192.168.88.1"
    port: 443
    tls:
      enabled: true
      rejectUnauthorized: false
    credentials:
      source: "env"
      envPrefix: "ROUTER_EDGE01"
    tags: ["branch", "edge"]
    rosVersion: "7.12"
```

---

## Credentials

Set environment variables for each router's `envPrefix`:

```bash
export ROUTER_CORE01_USER=mcp-api
export ROUTER_CORE01_PASS=your-password

export ROUTER_EDGE01_USER=mcp-api
export ROUTER_EDGE01_PASS=your-password
```

Credentials are **never** logged or included in responses.

---

## Server Environment Variables

All settings have sensible defaults and are optional:

| Variable | Default | Description |
|---|---|---|
| `MIKROMCP_TRANSPORT` | `stdio` | Transport: `stdio` or `http` |
| `MIKROMCP_CONFIG_PATH` | `config/routers.yaml` | Path to router registry YAML |
| `MIKROMCP_LOG_LEVEL` | `info` | Log level (`trace`, `debug`, `info`, `warn`, `error`) |
| `MIKROMCP_PORT` | `3000` | HTTP port (when using HTTP transport) |
| `MIKROMCP_DATA_DIR` | `data` | Data directory (reserved for future use) |

---

## HTTP/SSE Transport

Set `MIKROMCP_TRANSPORT=http` to run MikroMCP as an HTTP server instead of stdio. The server listens on `MIKROMCP_PORT` (default `3000`) and accepts MCP JSON-RPC at `POST /mcp`. Clients that support Server-Sent Events can connect via `GET /mcp` for streaming.

```bash
MIKROMCP_TRANSPORT=http MIKROMCP_PORT=3000 \
MIKROMCP_CONFIG_PATH=config/routers.yaml \
ROUTER_CORE01_USER=mcp-api ROUTER_CORE01_PASS=secret \
  npm start
```

Use HTTP transport when your MCP client cannot spawn a subprocess (e.g. remote clients, Docker, or clients that only support HTTP).
