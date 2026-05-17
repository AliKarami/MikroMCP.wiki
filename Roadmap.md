# Roadmap

Milestones are intentionally scoped so each one ships working, testable software on its own. See [ROADMAP.md](https://github.com/AliKarami/MikroMCP/blob/main/ROADMAP.md) in the repository for the authoritative version.

---

## ✅ v0.1 — Foundation

**Goal:** Prove the architecture end-to-end with a small set of useful tools.

- **Transport:** stdio (JSON-RPC 2.0 over stdin/stdout)
- **Infrastructure:** circuit breaker (per-router), retry engine (exponential backoff + jitter), connection pool, env-var credential source, structured logging (pino), correlation IDs
- **Tools:** `get_system_status`, `list_interfaces`, `create_vlan`, `manage_ip_address`

---

## ✅ v0.2 — Routing, Firewall & DHCP

**Goal:** Cover the most-changed parts of a router config.

- **Transport:** HTTP/SSE added (`MIKROMCP_TRANSPORT=http`, stateless StreamableHTTPServerTransport)
- **Tools:**
  - `list_dhcp_leases` — DHCP lease table with server/status/MAC filtering
  - `list_routes`, `manage_route` — static routes with idempotency, routing table support, plain-IP auto-CIDR
  - `list_firewall_rules`, `manage_firewall_rule` — filter and NAT tables, comment-based idempotency key

---

## ✅ v0.3 — Diagnostics & Day-to-Day Operations

**Goal:** Everything an operator reaches for first when something breaks, plus an escape hatch for tools not yet covered.

- **`run_command`** — general-purpose RouterOS console command tool via SSH; command allowlist/denylist policy, output cap at 4000 chars, dry-run preview
- **`ping`** — ICMP echo from the router (`/tool/ping`), returns RTT stats and packet loss
- **`traceroute`** — path tracing from the router (`/tool/traceroute`)
- **`torch`** — real-time traffic monitor snapshot for an interface (`/tool/torch`)
- **`get_log`** — read and filter system log (`/log`); filter by topic, prefix, time range
- **`get_system_clock`**, **`set_system_clock`** — read/set system time and timezone (`/system/clock`)
- **`reboot`** — controlled router reboot with optional delay and dry-run
- **Existing tool improvements:** `list_interfaces` gained running-only and MAC address filters; `manage_firewall_rule` gained src/dst port ranges and in/out interface for NAT rules, plus CONFLICT detection on port/interface mismatch

---

## ✅ v0.4 — Network Services

**Goal:** WiFi, bridging, WireGuard, and DNS — the next most-configured subsystems after routing and firewall.

- **Infrastructure fixes:** RouterOS boolean/number type normalization in idempotency comparisons; `ZodError` now maps to `VALIDATION` (not `INTERNAL`); circuit breaker no longer trips on `VALIDATION`/`NOT_FOUND`/`CONFLICT` errors; circuit breaker now wraps the full retry sequence instead of each individual attempt; router registry validates YAML config with Zod at startup and exits fast on bad config; IP/CIDR validation replaced with a proper octet/prefix parser
- **Bridge:** `list_bridges`, `manage_bridge`, `manage_bridge_port`
- **WiFi / Wireless:** `list_wifi_interfaces`, `list_wifi_clients`, `manage_wifi_interface`
- **WireGuard:** `list_wireguard_interfaces`, `list_wireguard_peers`, `manage_wireguard_peer`
- **DNS:** `list_dns_entries`, `manage_dns_entry`, `get_dns_settings`

---

## ✅ v0.5 — Advanced Firewall, Policy Routing & Security Hardening

**Goal:** Complete the firewall surface, add advanced routing primitives, and close the security gaps in the HTTP transport and `run_command`.

- **Firewall Mangle:** `list_mangle_rules`, `manage_mangle_rule` — mangle rules in evaluation order; add/remove/enable/disable with comment as idempotency key
- **Firewall Address Lists:** `list_address_list_entries`, `manage_address_list_entry` — entries across all address lists; idempotent by list+address
- **Policy Routing:** `list_routing_rules`, `manage_routing_rule`, `list_routing_tables`, `manage_routing_table` — routing rules and custom tables
- **Routing Protocols (read-only):** `list_bgp_peers`, `list_ospf_neighbors` — BGP session state and OSPF adjacency info (RouterOS 7+)
- **Security hardening:** HTTP body size limit, bind host config, per-IP rate limiting; `run_command` per-router policy modes (allowlist/denylist); SSH per-command timeout and output cap; TLS and SSH host-key fingerprint pinning; startup warning when `rejectUnauthorized=false`

---

## ✅ v0.6 — Automation & System Management

**Goal:** The scripting, scheduling, and lifecycle management layer — what separates a managed router from an automated one.

- **Scripts:** `list_scripts`, `manage_script`, `run_script` — manage and execute RouterOS scripts with output capture and dry-run
- **Scheduler:** `list_scheduled_jobs`, `manage_scheduled_job` — create/update/remove scheduled jobs with next-run time
- **Packages:** `list_packages`, `manage_package` — installed packages with version; enable/disable (takes effect after reboot)
- **Files:** `list_files`, `get_file_content`, `upload_file` — router filesystem listing, text file reading, and file upload via FTP
- **Containers:** `list_containers`, `manage_container` — container instances with status and resource usage; start/stop/remove

---

## ✅ v0.7 — Identity, Auth & Audit

**Goal:** Establish trust boundaries before expanding dangerous or admin-level surfaces. Nothing from this milestone onward ships without these foundations.

- **HTTP bearer token authentication** — bcrypt token verification (cost 12); HTTP transport requires `Authorization: Bearer <token>`; stdio falls back to a built-in `superadmin` identity
- **RBAC identity enforcement** — per-identity `allowedRouters` and `allowedToolPatterns` (wildcard `*` supported); enforced at call time in the tool registry
- **Dual-sink audit log** — every write/destructive call logged to pino (structured) and an NDJSON file with identity, tool, router, params (credentials redacted), and outcome
- **Two-step confirmation gate** — destructive tools require a `confirmationToken` (HMAC-SHA256, 5-min TTL, single-use); `operator` and `readonly` roles must confirm; `admin`/`superadmin` bypass
- **Credential surface reduction** — SSH and FTP adapters wrap credentials in a closure; tool handlers never touch secrets directly; identity exposed in `ToolContext`

---

## ✅ v0.8 — Change Safety & Rollback

**Goal:** Move "backup before write" and `plan/apply` here, where identity and audit already exist to make them meaningful.

- **Snapshot engine** — capture the full state of a RouterOS section (firewall chain, routing table, IP addresses, DHCP config) before any write
- **Before/after diff normalization** — structured diff of RouterOS payloads using the same field-normalization logic as idempotency checks
- **Write journal** — append-only record of every write with the before-snapshot path and enough metadata for rollback; `apply_plan` writes a per-step journal entry with its own snapshot so each step is independently rollback-able
- **`plan_changes`, `apply_plan`, `rollback_change`** — dry-run a set of writes against a live snapshot, apply with per-step journaling, roll back any step by its journal ID
- **Maintenance-window guardrails** — block disruptive actions (reboot, firewall flush, route removal) outside a declared window

---

## 🔜 v0.9 — Fleet Operations & Remaining RouterOS Surface

**Goal:** After RBAC and snapshots exist, safely expand to the remaining dangerous surfaces and fleet-level operations.

- **IPSec/VPN:** `list_ipsec_peers`, `list_ipsec_policies`, `manage_ipsec_peer`
- **Certificates:** `list_certificates`, `manage_certificate`
- **Users:** `list_users`, `manage_user`
- **Additional RouterOS surfaces:** DHCP server/pools, queues/QoS, VRRP, SNMP, Netwatch, NTP, neighbor/LLDP discovery, ARP table
- **Bulk operations** — fan-out a tool call across multiple routers by ID or tag with configurable concurrency; aggregate results with per-router status and partial-failure handling
- **Health checks** — router reachability probe, REST/SSH capability detection, RouterOS version compatibility matrix

---

## 🔜 v1.0 — Production Release

**Goal:** Distribution, operability, and ecosystem milestone. v1.0 is about making MikroMCP production-ready for teams, not adding new router surfaces.

- **Prometheus metrics** — `/metrics`, `/healthz`, `/readyz` endpoints: tool call latency, circuit breaker state, error rates per router, router availability
- **RouterOS CHR integration test harness** — CHR in Docker for end-to-end CI without real hardware; REST adapter tests with real parsed payloads; idempotency edge-case coverage
- **Distribution** — npm publication (`npx mikromcp`), Docker image, example systemd unit
- **`mikromcp doctor`** — config/env/router capability validation CLI command
- **Stability policy** — tool schema stability contract and compatibility matrix
- **Security docs** — least-privilege RouterOS policy templates, threat model, deployment guide

---

## Guiding principles

- **Each milestone ships working tools.** No half-finished features held open across versions.
- **Idempotency first.** Every write tool checks existing state before acting.
- **Dry-run on all write tools.** No exception.
- **Read-only before write.** New subsystems get list/read tools in one version, write tools in the next if needed.
- **`run_command` is a last resort.** Dedicated tools are always preferred; `run_command` exists for gaps, not for replacing proper tool coverage.
