# Connecting to an MCP Client

## Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "mikrotik": {
      "command": "node",
      "args": ["/absolute/path/to/MikroMCP/dist/main.js"],
      "env": {
        "MIKROMCP_CONFIG_PATH": "/absolute/path/to/MikroMCP/config/routers.yaml",
        "ROUTER_CORE01_USER": "mcp-api",
        "ROUTER_CORE01_PASS": "your-password"
      }
    }
  }
}
```

Restart Claude Desktop after saving. You should see "mikrotik" in the tools panel (hammer icon).

---

## Claude Code (CLI)

```bash
claude mcp add mikrotik node /absolute/path/to/MikroMCP/dist/main.js \
  -e MIKROMCP_CONFIG_PATH=/absolute/path/to/MikroMCP/config/routers.yaml \
  -e ROUTER_CORE01_USER=mcp-api \
  -e ROUTER_CORE01_PASS=your-password
```

Or add to `.claude/settings.json`:

```json
{
  "mcpServers": {
    "mikrotik": {
      "command": "node",
      "args": ["/absolute/path/to/MikroMCP/dist/main.js"],
      "env": {
        "MIKROMCP_CONFIG_PATH": "/absolute/path/to/MikroMCP/config/routers.yaml",
        "ROUTER_CORE01_USER": "mcp-api",
        "ROUTER_CORE01_PASS": "your-password"
      }
    }
  }
}
```

---

## Other MCP Clients

Any client that supports the MCP stdio transport works. Point `command` to `node` and `args` to the built `dist/main.js`, passing credentials via `env`.

For clients that only support HTTP (not stdio), use the [HTTP/SSE transport](Configuration#httpsse-transport).

---

## Verification

Ask your AI assistant:

> *"Use the get_system_status tool on core-01 and tell me the RouterOS version and CPU load."*

If the tool call fails, see [Running — Troubleshooting](Running#troubleshooting).
