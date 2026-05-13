# Available Tools

All 51 tools exposed by MikroMCP. Every tool requires a `routerId` parameter (string) that matches an entry in your `config/routers.yaml`.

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

List firewall mangle rules in evaluation order. Supports filtering by chain, mangle action, and disabled state.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `chain` | string | — | Filter by chain (e.g. `prerouting`, `forward`, `postrouting`) |
| `action` | string | — | Filter by mangle action (e.g. `mark-routing`, `mark-connection`) |
| `disabled` | boolean | — | If provided, filter by disabled state |

**Example prompt:** "Show me all prerouting mangle rules on core-01."

---

### `manage_mangle_rule` — Write · Idempotent

Add, remove, enable, or disable a firewall mangle rule. Uses `comment` as the idempotency key.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `remove` \| `enable` \| `disable` | — | Operation to perform |
| `comment` | string | — | **Idempotency key** — required for all actions |
| `chain` | string | — | Mangle chain (required on add): `prerouting`, `input`, `forward`, `output`, `postrouting` |
| `srcAddress` | string | — | Source IP/CIDR to match |
| `dstAddress` | string | — | Destination IP/CIDR to match |
| `srcAddressList` | string | — | Source address list name to match |
| `dstAddressList` | string | — | Destination address list name to match |
| `protocol` | string | — | Protocol to match (`tcp`, `udp`, etc.) |
| `srcPort` | string | — | Source port or range |
| `dstPort` | string | — | Destination port or range |
| `inInterface` | string | — | Incoming interface to match |
| `outInterface` | string | — | Outgoing interface to match |
| `newRoutingMark` | string | — | Routing mark to set |
| `newConnectionMark` | string | — | Connection mark to set |
| `newDscpValue` | integer | — | DSCP value to set (0–63) |
| `passthrough` | boolean | — | Whether to continue matching subsequent rules |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add a prerouting mangle rule on core-01 to mark connections from 192.168.10.0/24, comment it 'mark-vlan10'."

---

## Firewall Address Lists

### `list_address_list_entries` — Read

List firewall address list entries with optional filtering by list name and address.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `list` | string | — | Filter by address list name |
| `address` | string | — | Filter by address (IP or CIDR) |

**Example prompt:** "Show me all entries in the blocklist address list on core-01."

---

### `manage_address_list_entry` — Write · Idempotent

Add or remove a firewall address list entry. Idempotent by list name + address: `add` returns `already_exists` if the entry is already present.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `remove` | — | Operation to perform |
| `list` | string | — | Address list name |
| `address` | string | — | IP address or CIDR to add/remove |
| `comment` | string | — | Optional comment |
| `timeout` | string | — | Expiry timeout (e.g. `1d`, `2h30m`) — omit for permanent |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add 1.2.3.4 to the blocklist address list on core-01 with a 24-hour timeout."

---

## Policy Routing

### `list_routing_rules` — Read

List policy routing rules in evaluation order. Supports filtering by routing table and disabled state.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `table` | string | — | Filter by routing table name |
| `disabled` | boolean | — | If provided, filter by disabled state |

**Example prompt:** "Show me all routing rules on core-01."

---

### `manage_routing_rule` — Write · Idempotent

Add, remove, enable, or disable a policy routing rule. Idempotent by the composite key `srcAddress + dstAddress + interface + table`. At least one of `srcAddress`, `dstAddress`, or `interface` must be provided on `add`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `remove` \| `enable` \| `disable` | — | Operation to perform |
| `table` | string | — | Target routing table — part of the idempotency key; required for all actions |
| `srcAddress` | string | — | Source CIDR to match |
| `dstAddress` | string | — | Destination CIDR to match |
| `interface` | string | — | Incoming interface to match |
| `priority` | integer | — | Rule priority (0–4294967295) |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Add a routing rule on core-01 to send traffic from 10.20.0.0/24 to the ISP2 routing table."

---

### `list_routing_tables` — Read

List custom routing tables defined on the router.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |

**Example prompt:** "What custom routing tables are configured on core-01?"

---

### `manage_routing_table` — Write · Idempotent

Create or remove a custom routing table. Idempotent by table name: `add` returns `already_exists` if the table is already present.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `remove` | — | Operation to perform |
| `name` | string | — | Routing table name — idempotency key |
| `comment` | string | — | Optional comment |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Create a routing table named ISP2 on core-01."

---

## Routing Protocols (read-only)

### `list_bgp_peers` — Read

List BGP sessions (RouterOS 7+). Returns state, remote AS, prefix counts, and uptime.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `state` | string | — | Filter by session state (e.g. `established`, `active`, `idle`) |

**Example prompt:** "Show me all established BGP sessions on core-01."

---

### `list_ospf_neighbors` — Read

List OSPF neighbors with state, router ID, and interface.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `state` | string | — | Filter by neighbor state (e.g. `full`, `2-way`, `init`) |

**Example prompt:** "Are all OSPF neighbors on core-01 in full state?"

---

## Scripts

### `list_scripts` — Read

List RouterOS scripts with optional name filter.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `name` | string | — | Filter by script name (substring match) |

**Example prompt:** "List all scripts on core-01 whose name contains 'backup'."

---

### `manage_script` — Write · Idempotent

Add, update, or remove a RouterOS script. `add` throws `CONFLICT` if the name already exists; `update` throws `NOT_FOUND` if it does not.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `update` \| `remove` | — | Operation to perform |
| `name` | string | — | Script name — idempotency key |
| `source` | string | — | Script body (required for `add` and `update`) |
| `comment` | string | — | Optional comment |
| `dontRequirePermissions` | boolean | — | Allow script to run without elevated permissions |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Create a script named 'daily-backup' on core-01 with the source ':log info msg=backup-start'."

---

### `run_script` — Write

Execute a named RouterOS script. Fire-and-forget — the script runs asynchronously and output is written to the router system log. Use `get_log` after calling this tool to see results.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `name` | string | — | Name of the script to execute |

**Example prompt:** "Run the 'daily-backup' script on core-01."

---

## Scheduler

### `list_scheduled_jobs` — Read

List RouterOS scheduler entries with next-run time, interval, and disabled state.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `name` | string | — | Filter by job name (exact match) |

**Example prompt:** "Show me all scheduled jobs on core-01."

---

### `manage_scheduled_job` — Write · Idempotent

Add, update, remove, enable, or disable a RouterOS scheduler entry. `add` throws `CONFLICT` if the name already exists; `update` throws `NOT_FOUND` if it does not.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `add` \| `update` \| `remove` \| `enable` \| `disable` | — | Operation to perform |
| `name` | string | — | Job name — idempotency key |
| `onEvent` | string | — | Script name or inline command to run (required on `add`) |
| `startDate` | string | — | Start date (e.g. `jan/01/2000`) |
| `startTime` | string | — | Start time (e.g. `00:00:00`) |
| `interval` | string | — | Run interval (e.g. `00:05:00` for every 5 minutes) |
| `comment` | string | — | Optional comment |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Schedule the 'daily-backup' script to run every day at 02:00 on core-01."

---

## Packages

### `list_packages` — Read

List installed RouterOS packages with version and enabled status.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `name` | string | — | Filter by package name (exact match) |

**Example prompt:** "Which packages are installed on core-01 and are any disabled?"

---

### `manage_package` — Write · Idempotent

Enable or disable an installed RouterOS package. Returns `no_change` if the package is already in the target state. **A reboot is required for the change to take effect.**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `enable` \| `disable` | — | Operation to perform |
| `name` | string | — | Package name (e.g. `gps`, `iot`, `wifi-qcom`) |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Disable the gps package on core-01."

---

## Files

### `list_files` — Read

List files on the router filesystem with optional filtering by name and type.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `name` | string | — | Filter by filename (substring match) |
| `type` | string | — | Filter by file type (exact match, e.g. `backup`, `script`, `package`) |

**Example prompt:** "List all backup files on core-01."

---

### `get_file_content` — Read

Retrieve the contents of a file from the router. Only works for text-based files (scripts, configs). Binary files (packages, backups) will return garbled content.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `name` | string | — | Exact filename to retrieve (e.g. `flash/config.rsc`) |

**Example prompt:** "Show me the contents of the file 'autorun.rsc' on core-01."

---

### `upload_file` — Write · Idempotent

Upload a text file to the router via FTP. Overwrites any existing file with the same name. **Requires the FTP service to be enabled on the router** (`/ip service enable ftp`). On dry-run, only tests FTP connectivity.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `name` | string | — | Destination filename on the router (e.g. `flash/myscript.rsc`) |
| `content` | string | — | File content to upload |
| `dryRun` | boolean | `false` | Test FTP connectivity without uploading |

**Example prompt:** "Upload a script file 'patch.rsc' with contents ':log info msg=ok' to core-01."

---

## Containers

### `list_containers` — Read

List RouterOS container instances with status, image, and network information.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |

**Example prompt:** "List all containers running on core-01."

---

### `manage_container` — Write · Idempotent

Create, start, stop, or remove a RouterOS container. `create` requires a pre-configured veth interface. `start`/`stop` are no-ops if the container is already in the target state. `remove` throws `NOT_FOUND` if the container does not exist.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | — | Target router |
| `action` | `create` \| `start` \| `stop` \| `remove` | — | Operation to perform |
| `name` | string | — | Container name — idempotency key |
| `remoteImage` | string | — | Docker image to pull (required on `create`, e.g. `alpine:latest`) |
| `interface` | string | — | veth interface to attach the container to (required on `create` — must be pre-configured in RouterOS) |
| `rootDir` | string | — | Root directory for container files |
| `envlist` | string | — | RouterOS environment list name for container env vars |
| `comment` | string | — | Optional comment |
| `dryRun` | boolean | `false` | Preview without applying |

**Example prompt:** "Create a container named 'my-app' using the alpine:latest image on interface veth1 of core-01."
