# Roadmap

Full detail is in [ROADMAP.md](https://github.com/AliKarami/MikroMCP/blob/main/ROADMAP.md) in the repository.

---

## ✅ v0.1 — Foundation

- stdio transport, circuit breaker, retry engine, connection pool, env-var credentials
- `get_system_status`, `list_interfaces`, `create_vlan`, `manage_ip_address`

## ✅ v0.2 — Routing, Firewall & DHCP

- HTTP/SSE transport
- `list_dhcp_leases`, `list_routes`, `manage_route`, `list_firewall_rules`, `manage_firewall_rule`

## 🔜 v0.3 — Diagnostics & Day-to-Day Operations

- `run_command` — general RouterOS console passthrough (escape hatch)
- `ping`, `traceroute`, `torch` — network diagnostics from the router
- `get_log` — system log with filtering
- `get_system_clock`, `set_system_clock`, `reboot`
- Missing parameters on existing tools

## 🔜 v0.4 — Network Services

- Bridge interfaces and port management
- WiFi/Wireless — APs, clients, interface management
- WireGuard — peers and interfaces
- DNS — static entries and resolver settings

## 🔜 v0.5 — Advanced Firewall & Policy Routing

- Firewall Mangle rules
- Firewall Address Lists
- Routing Rules and Tables
- BGP and OSPF (read-only)

## 🔜 v0.6 — Automation & System Management

- Scripts — CRUD and execute
- Scheduler — scheduled job management
- Packages — list and enable/disable
- Files — list, read, upload
- Containers — list and manage

## 🔜 v0.7 — Enterprise Security & Identity

- Vault credential source
- RBAC / identity enforcement
- IPSec/VPN and Certificate management
- User and group management

## 🔜 v1.0 — Production Hardening

- Config snapshot & diff
- Bulk operations across multiple routers
- Integration test harness (RouterOS CHR in Docker)
- Prometheus metrics endpoint
- NPM package publication
