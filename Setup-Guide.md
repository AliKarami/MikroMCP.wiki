# End-to-End Setup Guide

This guide walks you from a bare MikroTik router to a working AI assistant that can query and configure it.

---

## Step 1 — Create a dedicated API user on the router

Connect to your router via SSH, WinBox terminal, or the web console and run:

```
# Create a restricted group (read + write + REST API access, nothing else)
/user group add name=mcp-api policy=read,write,api,rest-api,!local,!telnet,!ssh,!ftp,!reboot,!password,!sniff,!sensitive,!romon

# Create the user
/user add name=mcp-api group=mcp-api password="<strong-password>"
```

For a **read-only** setup (safer for monitoring-only use):

```
/user group add name=mcp-readonly policy=read,api,rest-api
/user add name=mcp-readonly group=mcp-readonly password="<strong-password>"
```

> **Tip:** Never use the `admin` account for API access. A dedicated account limits blast radius and makes credential rotation painless.

---

## Step 2 — Enable the REST API service

MikroMCP talks to the RouterOS REST API over HTTPS. Enable the `www-ssl` service (port 443):

```
/ip service enable www-ssl
/ip service set www-ssl port=443
```

For local-network/lab use you can use plain HTTP instead:

```
/ip service enable www
/ip service set www port=80
```

Verify: open `https://<router-ip>/rest/system/identity` in a browser (or `curl -k`). You should get a JSON response after entering credentials.

---

## Step 3 — Install and build MikroMCP

```bash
git clone https://github.com/AliKarami/MikroMCP.git
cd MikroMCP
npm install
npm run build
```

Requirements: **Node.js >= 22**

---

## Step 4 — Configure your routers

```bash
cp config/routers.example.yaml config/routers.yaml
```

Edit `config/routers.yaml` — add one entry per router. Full options are in [Configuration](Configuration).

```yaml
routers:
  core-01:
    host: "10.0.0.1"
    port: 443
    tls:
      enabled: true
      rejectUnauthorized: false   # set true if you have a valid cert
    credentials:
      source: "env"
      envPrefix: "ROUTER_CORE01"
    rosVersion: "7.14"
```

---

## Step 5 — Set credentials

```bash
export ROUTER_CORE01_USER=mcp-api
export ROUTER_CORE01_PASS=<strong-password>
```

Add these to your shell profile or a `.env` file (never commit it).

---

## Step 6 — Run the server

**Development (hot-reload):**

```bash
npm run dev
```

**Production:**

```bash
npm start
```

You should see a log line like `MikroMCP server started` and no errors. If you see `ROUTER_AUTH_FAILED` or `ROUTER_UNREACHABLE`, go back to steps 1–2.

---

## Step 7 — Connect to Claude or another MCP client

See [Connecting to an MCP Client](Connecting-to-an-MCP-Client) for full instructions.

**Quick example — Claude Desktop** (`~/Library/Application Support/Claude/claude_desktop_config.json`):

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

Restart Claude Desktop. The MikroTik tools appear in the tools panel (hammer icon).

---

## Step 8 — Verify it's working

Ask your AI assistant:

> *"Use the get_system_status tool on core-01 and tell me the RouterOS version and CPU load."*

A successful response looks like:

```
Router: core-01 | Identity: MyRouter
RouterOS: 7.14 (stable)
Uptime: 14d 3h 22m
CPU load: 4%
Free memory: 186.2 MiB / 256.0 MiB
```

If the tool call fails, check:
- Router IP / port reachable from where the server is running (`curl -k https://<ip>/rest/system/identity`)
- Credentials correct and the user has `api` and `rest-api` policies
- `MIKROMCP_CONFIG_PATH` points to the right file
- `MIKROMCP_LOG_LEVEL=debug` for verbose output
