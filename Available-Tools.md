# Available Tools

All 54 tools exposed by MikroMCP. Every tool requires a `routerId` parameter (string) that matches an entry in your `config/routers.yaml`.

Read tools are safe to call freely — they carry auto-retry with exponential backoff. Write tools are idempotent unless noted, and all write tools support `dryRun: true` to preview changes without applying them.

---

## System

### `get_system_status` — Read

CPU load, memory, uptime, firmware version, and router identity in one call.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |

**Example prompt:** "What's the CPU and memory usage on core-01?"

---

### `get_system_clock` — Read

Read the current date, time, and timezone from the router.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |

**Example prompt:** "What time does edge-01 think it is?"

---

### `set_system_clock` — Write · Idempotent

Set the system date, time, and/or timezone. Returns `already_set` if no change is needed.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `date` | string | — | RouterOS date format: `jan/02/2006` |
| `time` | string | — | RouterOS time format: `15:04:05` |
| `timeZoneName` | string | — | IANA timezone name e.g. `Europe/London`, `UTC` |
| `dryRun` | boolean | `false` | Preview changes without applying |

At least one of `date`, `time`, or `timeZoneName` must be provided.

**Example prompt:** "Set the timezone on core-01 to Europe/Helsinki."

---

### `reboot` — Write · Destructive

Trigger a controlled router reboot with an optional delay. Use this instead of `run_command` for reboots — `run_command`'s built-in deny list blocks `/system reboot` commands.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `delay` | integer | `0` | Seconds before rebooting (0–3600) |
| `dryRun` | boolean | `false` | Preview without executing |

**Example prompt:** "Schedule a reboot of edge-01 in 5 minutes."

---

### `run_command` — Write · Destructive

Execute an arbitrary RouterOS console command via SSH. Protected by a configurable allow/deny policy. Output is capped at 4000 characters. Use dedicated tools (`reboot`, etc.) for controlled operations — prefer this only for gaps in tool coverage.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `command` | string | — | RouterOS console command |
| `dryRun` | boolean | `false` | Validate allow/deny policy without executing |

**Allow/deny policy:** Per-router `cmdAllow`/`cmdDeny` lists in `routers.yaml` take precedence; `MIKROMCP_CMD_ALLOW` / `MIKROMCP_CMD_DENY` env vars apply globally. Built-in deny list blocks `/system reboot*` and other destructive commands.

**Requires `ssh` policy** on the RouterOS user group.

**Example prompt:** "Run `/ip route print detail` on core-01."

---

## Interfaces

### `list_interfaces` — Read

List network interfaces with optional filtering and pagination.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `type` | string | — | Filter by interface type (e.g. `ether`, `vlan`, `bridge`) |
| `running` | boolean | — | If `true`, return only running/up interfaces |
| `macAddress` | string | — | Filter by exact MAC address |
| `limit` | integer | `100` | Results per page (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** "Show me all running interfaces on core-01."

---

### `create_vlan` — Write · Idempotent

Create a VLAN sub-interface. Returns `already_exists` if a VLAN with the same ID on the same parent already exists with matching config. Throws `CONFLICT` if it exists with different config.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `name` | string | — | Interface name (e.g. `vlan100`) |
| `vlanId` | integer | — | VLAN ID (1–4094) |
| `interface` | string | — | Parent interface (e.g. `ether1`) |
| `comment` | string | — | Optional comment |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Create VLAN 100 on ether1 of core-01 named vlan100."

---

## IP Addresses

### `manage_ip_address` — Write · Idempotent

Add, update, or remove an IP address on an interface.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `remove` \| `update` | — | Operation to perform |
| `address` | string | — | IP address in CIDR notation (e.g. `192.168.1.1/24`) |
| `interface` | string | — | Interface name |
| `network` | string | — | Network address (auto-calculated if omitted) |
| `comment` | string | — | Optional comment |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add 10.0.0.1/24 to ether2 on core-01."

---

## DHCP

### `list_dhcp_leases` — Read

List DHCP leases with optional filtering.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `server` | string | — | Filter by DHCP server name |
| `status` | `bound` \| `waiting` \| `offered` | — | Filter by lease status |
| `macAddress` | string | — | Filter by client MAC address |
| `limit` | integer | `100` | Results per page (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** "Show active DHCP leases on edge-01, filtered to MAC aa:bb:cc:dd:ee:ff."

---

## Routing

### `list_routes` — Read

List the routing table with optional filtering.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `activeOnly` | boolean | `false` | Only return active routes |
| `staticOnly` | boolean | `false` | Only return static routes |
| `routingTable` | string | — | Filter by routing table name |
| `limit` | integer | `100` | Results per page (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** "Show me the active routes on core-01."

---

### `manage_route` — Write · Idempotent

Add or remove a static route. Plain IP addresses without a prefix are auto-converted to `/32`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `remove` | — | Operation to perform |
| `dstAddress` | string | — | Destination network in CIDR (e.g. `10.0.0.0/8`); plain IP becomes `/32` |
| `gateway` | string | — | Next-hop gateway IP |
| `routingTable` | string | `main` | Routing table name |
| `distance` | integer | `1` | Administrative distance |
| `comment` | string | — | Optional comment |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add a static route for 10.10.0.0/16 via 192.168.1.254 on core-01."

---

## Firewall

### `list_firewall_rules` — Read

List firewall rules in evaluation order.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `table` | `filter` \| `nat` \| `mangle` | `filter` | Firewall table |
| `chain` | string | — | Filter by chain name |
| `limit` | integer | `100` | Results per page (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** "Show me all forward chain rules on core-01."

---

### `manage_firewall_rule` — Write · Idempotent

Add, remove, disable, or enable a firewall rule. Uses `comment` as the idempotency key — rules with the same comment are treated as the same rule. Throws `CONFLICT` if a rule with the same comment exists but with different port or interface config.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `remove` \| `disable` \| `enable` | — | Operation to perform |
| `table` | `filter` \| `nat` | `filter` | Firewall table |
| `chain` | string | — | Chain name (e.g. `input`, `forward`, `output`, `srcnat`) |
| `comment` | string | — | **Idempotency key** — required for all actions |
| `ruleAction` | string | — | RouterOS action (e.g. `accept`, `drop`, `masquerade`) |
| `srcAddress` | string | — | Source IP or CIDR |
| `dstAddress` | string | — | Destination IP or CIDR |
| `srcPort` | string | — | Source port or range (e.g. `80`, `8000-9000`) |
| `dstPort` | string | — | Destination port or range |
| `protocol` | string | — | Protocol (`tcp`, `udp`, `icmp`, etc.) |
| `inInterface` | string | — | Incoming interface |
| `outInterface` | string | — | Outgoing interface |
| `position` | integer | — | Rule position (0-based); appended if omitted |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add a drop rule for 1.2.3.4 on the input chain of core-01, comment it 'block-attacker'."

---

## Diagnostics

> **SSH policy required.** `ping`, `traceroute`, `torch`, and `run_command` connect via SSH because RouterOS 7.x REST API returns a permission error for tool commands regardless of user policy. The RouterOS user must have the `ssh` policy in its group in addition to the standard policies.
>
> **`torch` also requires the `sniff` policy.** RouterOS enforces packet-capture permissions separately; without `sniff` the torch command returns a permission error even over SSH.

### `ping` — Read

Send ICMP echo requests from the router to a target. 100% packet loss is a valid result, not an error.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `address` | string | — | Target IP address or hostname |
| `count` | integer | `4` | Number of ICMP echo requests (1–20) |
| `size` | integer | `56` | Packet size in bytes (14–65535) |
| `routingTable` | string | — | Routing table to use for the ping |

**Example prompt:** "Ping 8.8.8.8 from core-01 with 10 packets."

---

### `traceroute` — Read

Trace the network path from the router to a destination. Timeouts and partial hops are valid results.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `address` | string | — | Target IP address or hostname |
| `count` | integer | `3` | Probes per hop (1–5) |
| `maxHops` | integer | `15` | Maximum number of hops (1–30) |

**Example prompt:** "Traceroute to 1.1.1.1 from edge-01."

---

### `torch` — Read

Capture a real-time traffic snapshot on an interface. The call blocks for `duration` seconds, then returns the top flows by bytes.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `interface` | string | — | Interface name (e.g. `ether1`, `bridge1`) |
| `duration` | integer | `5` | Capture duration in seconds (1–30) |
| `srcAddress` | string | — | Filter flows by source IP |
| `dstAddress` | string | — | Filter flows by destination IP |

**Requires `ssh` and `sniff` policies** on the RouterOS user group.

**Example prompt:** "Show me the top traffic flows on ether1 of core-01 for 10 seconds."

---

### `get_log` — Read

Read and filter the system log. Client-side filtering by topic, message prefix, and time window. Entries with unparseable timestamps are included conservatively.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `limit` | integer | `100` | Maximum entries to return (1–500) |
| `offset` | integer | `0` | Pagination offset |
| `topics` | string[] | — | Include entries whose topics field contains any of these strings (e.g. `["firewall", "dhcp"]`) |
| `prefix` | string | — | Substring match against log message |
| `sinceMinutes` | integer | — | Only return entries from the last N minutes (1–1440) |

**Example prompt:** "Show me firewall log entries from the last 30 minutes on core-01."

---

## Bridge

### `list_bridges` — Read

List bridge interfaces and their port members.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `limit` | integer | `100` | Results per page (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** "List all bridges on core-01 and show which ports are members."

---

### `manage_bridge` — Write · Idempotent

Create or remove a bridge interface. Returns `already_exists` if the bridge already exists with the same name.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `create` \| `remove` | — | Operation to perform |
| `name` | string | — | Bridge interface name (alphanumeric, `-`, `_`; max 15 chars) |
| `comment` | string | — | Optional comment |
| `disabled` | boolean | `false` | Create the bridge in disabled state |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Create a bridge interface named bridge1 on core-01."

---

### `manage_bridge_port` — Write · Idempotent

Add or remove an interface as a bridge port. Returns `already_exists` if the interface is already a member of the bridge.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `remove` | — | Operation to perform |
| `bridge` | string | — | Bridge interface name |
| `interface` | string | — | Interface to add or remove |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add ether2 and ether3 to bridge1 on core-01."

---

## WiFi / Wireless

> Path is version-aware: `/interface/wifi` on RouterOS 7.x, `/interface/wireless` on older versions.

### `list_wifi_interfaces` — Read

List WiFi/wireless interfaces with SSID and enabled/disabled status.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `limit` | integer | `100` | Results per page (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** "Show me all WiFi interfaces on edge-01."

---

### `list_wifi_clients` — Read

List currently connected WiFi stations with signal strength and transfer rates.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `interface` | string | — | Filter by WiFi interface name |
| `limit` | integer | `100` | Results per page (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** "How many clients are connected to wlan1 on edge-01 and what's their signal strength?"

---

### `manage_wifi_interface` — Write · Idempotent

Enable, disable, or change SSID on a WiFi interface. Returns `no_change` if the interface already has the requested configuration. At least one of `disabled` or `ssid` must be provided.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `name` | string | — | WiFi interface name (e.g. `wifi1`, `wlan1`) |
| `disabled` | boolean | — | `true` to disable, `false` to enable |
| `ssid` | string | — | New SSID to set (max 32 chars) |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Disable the wifi1 interface on edge-01."

---

## WireGuard

### `list_wireguard_interfaces` — Read

List WireGuard interfaces and their listen port and running state.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `limit` | integer | `100` | Results per page (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** "List WireGuard interfaces on core-01."

---

### `list_wireguard_peers` — Read

List WireGuard peers with last handshake time and transfer statistics.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `interface` | string | — | Filter by WireGuard interface name |
| `limit` | integer | `100` | Results per page (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** "Show all WireGuard peers on wg0 of core-01 and when they last connected."

---

### `manage_wireguard_peer` — Write · Idempotent

Add or remove a WireGuard peer. Idempotent by public key: `add` returns `already_exists` if a peer with the same public key already exists on the interface.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `remove` | — | Operation to perform |
| `interface` | string | — | WireGuard interface name (e.g. `wg0`) |
| `publicKey` | string | — | Peer public key in base64 format (44 chars) |
| `allowedAddress` | string | — | Allowed IP/CIDR for this peer (e.g. `10.0.0.2/32`) |
| `endpoint` | string | — | Peer endpoint as `IP:port` (e.g. `1.2.3.4:51820`) |
| `comment` | string | — | Optional comment |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add a WireGuard peer with public key ABC123... on wg0 of core-01, allowed address 10.8.0.5/32."

---

## DNS

### `list_dns_entries` — Read

List static DNS entries with optional filtering by hostname and record type.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `name` | string | — | Filter by hostname (partial match) |
| `type` | `A` \| `CNAME` \| `TXT` \| `all` | `all` | Filter by record type |
| `limit` | integer | `100` | Results per page (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** "List all static DNS A records on core-01."

---

### `manage_dns_entry` — Write · Idempotent

Add or remove a static DNS entry. Idempotent by name+type: `add` returns `already_exists` if the same record already exists.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `remove` | — | Operation to perform |
| `name` | string | — | Hostname for the DNS record (e.g. `server.example.com`) |
| `type` | `A` \| `CNAME` \| `TXT` | `A` | DNS record type |
| `address` | string | — | IP address — required for A records |
| `cname` | string | — | Target hostname — required for CNAME records |
| `text` | string | — | Text value — required for TXT records |
| `ttl` | string | — | TTL value (e.g. `1d`, `00:05:00`) |
| `comment` | string | — | Optional comment |
| `disabled` | boolean | `false` | Create the entry in disabled state |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add a static DNS A record for printer.lan pointing to 192.168.1.50 on core-01."

---

### `get_dns_settings` — Read

Read DNS resolver configuration: upstream servers, cache size, cache TTL, and whether remote DNS requests are allowed.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |

**Example prompt:** "What DNS servers is core-01 using and is it allowing remote DNS requests?"

---

## Firewall Mangle

### `list_mangle_rules` — Read

List mangle rules in evaluation order, with optional chain and action filters.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `chain` | string | — | Filter by chain (e.g. `prerouting`, `forward`) |
| `action` | string | — | Filter by action (e.g. `mark-packet`, `mark-routing`) |
| `limit` | integer | `100` | Maximum rules to return (1–500) |

**Example prompt:** "Show me all mangle rules on edge-01 in the prerouting chain."

---

### `manage_mangle_rule` — Write · Destructive

Add, remove, enable, or disable a mangle rule. The `comment` field is the idempotency key — add uses it to detect existing rules; remove/enable/disable look up by comment.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | enum | — | `add` · `remove` · `enable` · `disable` |
| `chain` | string | — | Mangle chain (required for `add`) |
| `mangleAction` | string | — | RouterOS action e.g. `mark-routing` (required for `add`) |
| `comment` | string | — | Idempotency key; required for all actions |
| `srcAddress` | string | — | Source IP/CIDR |
| `dstAddress` | string | — | Destination IP/CIDR |
| `newRoutingMark` | string | — | Routing mark to apply |
| `passthrough` | boolean | — | Whether to continue evaluating rules after match |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add a mangle rule on edge-01 to mark traffic from 10.0.1.0/24 with routing mark 'isp2'."

---

## Firewall Address Lists

### `list_address_list_entries` — Read

List entries across all firewall address lists, with optional filters.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `listName` | string | — | Filter by address list name |
| `address` | string | — | Filter by IP/CIDR |
| `limit` | integer | `100` | Maximum entries to return (1–500) |

**Example prompt:** "What addresses are in the blocklist on core-01?"

---

### `manage_address_list_entry` — Write · Destructive

Add or remove an entry in a firewall address list. Idempotent by list+address — adding an existing entry returns `already_exists`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | enum | — | `add` · `remove` |
| `listName` | string | — | Address list name |
| `address` | string | — | IP address or CIDR to add/remove |
| `comment` | string | — | Optional comment |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add 203.0.113.45 to the blocklist on edge-01."

---

## Policy Routing

### `list_routing_rules` — Read

List routing rules in evaluation order.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `limit` | integer | `100` | Maximum rules to return (1–500) |

**Example prompt:** "Show the routing rules on core-01."

---

### `manage_routing_rule` — Write · Destructive

Add, remove, enable, or disable a routing rule. Idempotent by composite key (src-address + dst-address + routing-table).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | enum | — | `add` · `remove` · `enable` · `disable` |
| `routingTable` | string | — | Target routing table name |
| `srcAddress` | string | — | Source IP/CIDR (required for `add`) |
| `dstAddress` | string | — | Destination IP/CIDR |
| `interface` | string | — | Incoming interface filter |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add a routing rule on edge-01 to send traffic from 10.10.0.0/16 via the isp2 table."

---

### `list_routing_tables` — Read

List custom routing tables configured on the router.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |

**Example prompt:** "What custom routing tables are configured on edge-01?"

---

### `manage_routing_table` — Write · Destructive

Create or remove a custom routing table. Idempotent by name.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | enum | — | `add` · `remove` |
| `name` | string | — | Routing table name |
| `fib` | boolean | `false` | Whether to create an FIB table |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Create a routing table named 'isp2' on edge-01."

---

## Routing Protocols

### `list_bgp_peers` — Read

List BGP peer sessions with state, prefix counts, and uptime. Requires RouterOS 7+.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `limit` | integer | `100` | Maximum peers to return (1–500) |

**Example prompt:** "Show me BGP peer status on core-01."

---

### `list_ospf_neighbors` — Read

List OSPF neighbor adjacencies and their state. Requires RouterOS 7+.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `limit` | integer | `100` | Maximum neighbors to return (1–500) |

**Example prompt:** "Are all OSPF neighbors on core-01 in Full state?"

---

## Scripts

### `list_scripts` — Read

List RouterOS scripts with name, owner, and last-run time.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `limit` | integer | `100` | Maximum scripts to return (1–500) |

**Example prompt:** "What scripts are configured on core-01?"

---

### `manage_script` — Write · Idempotent

Create, update, or remove a RouterOS script. Idempotent by name — create updates an existing script if the source differs.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | enum | — | `create` · `remove` |
| `name` | string | — | Script name |
| `source` | string | — | Script source code (required for `create`) |
| `comment` | string | — | Optional comment |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Create a script named 'daily-backup' on core-01 that exports the config."

---

### `run_script` — Write · Destructive

Execute a named RouterOS script and capture its output.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `name` | string | — | Script name to execute |
| `dryRun` | boolean | `false` | Verify the script exists without executing |

**Example prompt:** "Run the 'daily-backup' script on core-01."

---

## Scheduler

### `list_scheduled_jobs` — Read

List scheduled jobs with their interval, next-run time, and run count.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `limit` | integer | `100` | Maximum jobs to return (1–500) |

**Example prompt:** "What scheduled jobs are running on edge-01 and when do they next fire?"

---

### `manage_scheduled_job` — Write · Idempotent

Create, update, or remove a scheduled job. Idempotent by name.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | enum | — | `create` · `remove` |
| `name` | string | — | Job name |
| `onEvent` | string | — | Script or command to run (required for `create`) |
| `interval` | string | — | Run interval e.g. `1d`, `00:30:00` |
| `startTime` | string | — | First-run time e.g. `startup`, `00:00:00` |
| `comment` | string | — | Optional comment |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Schedule the 'daily-backup' script on core-01 to run every day at midnight."

---

## Packages

### `list_packages` — Read

List installed packages with version and enabled status.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |

**Example prompt:** "What packages are installed on edge-01 and which ones are disabled?"

---

### `manage_package` — Write · Idempotent

Enable or disable an installed package. Changes take effect after reboot.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | enum | — | `enable` · `disable` |
| `name` | string | — | Package name |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Disable the 'ipv6' package on edge-01."

---

## Files

### `list_files` — Read

List files on the router filesystem.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `limit` | integer | `100` | Maximum files to return (1–500) |

**Example prompt:** "What files are on core-01's filesystem?"

---

### `get_file_content` — Read

Read the contents of a text file from the router filesystem.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `path` | string | — | File path on the router |

**Example prompt:** "Show me the contents of backup.rsc on core-01."

---

### `upload_file` — Write · Destructive

Upload text content as a file to the router filesystem via FTP.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `path` | string | — | Destination path on the router |
| `content` | string | — | File content to upload |
| `dryRun` | boolean | `false` | Preview without uploading |

**Example prompt:** "Upload a new version of the backup script to core-01."

---

## Containers

### `list_containers` — Read

List container instances with status and resource usage.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `limit` | integer | `100` | Maximum containers to return (1–500) |

**Example prompt:** "What containers are running on edge-01?"

---

### `manage_container` — Write · Destructive

Start, stop, or remove a container by name.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | enum | — | `start` · `stop` · `remove` |
| `name` | string | — | Container name |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Stop the 'pihole' container on edge-01."

---

## Change Management

> **Requires `MIKROMCP_DATA_DIR`** (defaults to `data/`). Snapshots are stored at `$MIKROMCP_DATA_DIR/snapshots/<routerId>/` and the write journal at `$MIKROMCP_DATA_DIR/write-journal.ndjson`.

### `plan_changes` — Read (dry-run only)

Preview a sequence of write operations without applying them. Each step is executed with `dryRun=true` against the live router state. Returns the current state of every affected RouterOS path plus the predicted action for each step. No writes are made and no journal entries are created.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `steps` | array | — | Ordered list of up to 10 steps to preview (see step schema below) |

**Step schema** (each item in `steps`):

| Field | Type | Description |
|---|---|---|
| `tool` | string | Name of the MikroMCP tool to invoke (e.g. `manage_dns_entry`) |
| `params` | object | Tool parameters — `dryRun` is injected automatically; do not include it |

**Example prompt:** "Show me what would happen if I added a DNS entry for qa-test.local and a static route to 10.99.0.0/24 on core-01, without making any changes."

**Example arguments:**
```json
{
  "routerId": "core-01",
  "steps": [
    {
      "tool": "manage_dns_entry",
      "params": {"action": "add", "name": "qa-test.local", "address": "10.0.99.1", "type": "A"}
    },
    {
      "tool": "manage_route",
      "params": {"action": "add", "dstAddress": "10.99.0.0/24", "gateway": "10.0.0.1"}
    }
  ]
}
```

---

### `apply_plan` — Write · Destructive

Execute a sequence of write operations in order. Stops on the first failure — steps after the failed step are not run. Each step gets its own before-snapshot and journal entry, so every step is independently rollback-able via `rollback_change`. Returns a `journalId` per step in the response.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `steps` | array | — | Ordered list of up to 10 steps to apply (same schema as `plan_changes`) |
| `confirmationToken` | string | — | Required for non-admin identities (same two-step flow as other destructive tools) |

**Example prompt:** "Add a DNS entry for qa-v08.local and a static route to 10.99.0.0/24 on core-01."

**Example arguments:**
```json
{
  "routerId": "core-01",
  "steps": [
    {
      "tool": "manage_dns_entry",
      "params": {"action": "add", "name": "qa-v08.local", "address": "10.0.99.2", "type": "A"}
    },
    {
      "tool": "manage_route",
      "params": {"action": "add", "dstAddress": "10.99.0.0/24", "gateway": "10.0.0.1"}
    }
  ]
}
```

The response includes `steps[*].journalId` for each completed step — pass any of these to `rollback_change` to undo that specific step.

---

### `rollback_change` — Write · Destructive

Restore the RouterOS state to what it was before a specific write, identified by its journal ID. Reads the before-snapshot from disk, computes a diff against the live router state, and applies the reverse operations (`toCreate`, `toUpdate`, `toRemove`). Use `dryRun: true` first to preview the restore plan.

> **Note:** Rollback is point-in-time — it restores the snapshot state exactly. If other changes were made after the snapshotted write (e.g. a second `apply_plan` step), those will also be reverted. Roll back steps in reverse order to undo a multi-step plan cleanly.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `journalId` | string | — | Journal entry ID from `write-journal.ndjson` (returned by write tools and `apply_plan`) |
| `dryRun` | boolean | `false` | Preview the restore plan without applying changes |

**Example prompt:** "Show me what rolling back journal entry abc123 on core-01 would do, without applying it."

**Example arguments (dry-run):**
```json
{
  "routerId": "core-01",
  "journalId": "UF_1LANuST5HSjvvbY_tK",
  "dryRun": true
}
```

**Example arguments (live rollback):**
```json
{
  "routerId": "core-01",
  "journalId": "UF_1LANuST5HSjvvbY_tK",
  "dryRun": false
}
```
