# Available Tools

MikroMCP exposes 9 tools. Read-only tools are annotated `readOnlyHint: true` and auto-retry on transient failures. Write tools support `dryRun: true` to preview changes without applying them.

---

## `get_system_status`

Fetch system information from a router.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | required | Router ID from the registry |
| `sections` | array | `["all"]` | Sections: `resource`, `identity`, `license`, `routerboard`, `health`, `clock`, `all` |

**Example prompt:** *"Show me the system status of core-01 including CPU and memory."*

---

## `list_interfaces`

List network interfaces with optional filtering and pagination.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | required | Router ID |
| `type` | enum | `all` | `ether`, `vlan`, `bridge`, `bonding`, `wireguard`, `gre`, `all` |
| `status` | enum | `all` | `up`, `down`, `all` |
| `includeCounters` | boolean | `false` | Include tx/rx byte and packet counters |
| `limit` | integer | `100` | Max results (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** *"List all running Ethernet interfaces on edge-01."*

---

## `create_vlan`

Create a VLAN interface. Idempotent — re-running with the same parameters is a no-op.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | required | Router ID |
| `name` | string | required | Interface name (alphanumeric, `-`, `_`, max 15 chars) |
| `vlanId` | integer | required | VLAN ID (1–4094) |
| `parentInterface` | string | required | Parent interface (e.g. `ether1`, `bridge1`) |
| `mtu` | integer | `1500` | MTU (68–9000) |
| `disabled` | boolean | `false` | Create in disabled state |
| `comment` | string | — | Optional comment |
| `dryRun` | boolean | `false` | Preview changes without applying |

**Example prompt:** *"Create VLAN 100 named vlan-mgmt on ether1 of core-01. Show me a dry run first."*

---

## `manage_ip_address`

Add, update, or remove an IP address on a router interface. Idempotent for add operations.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | required | Router ID |
| `action` | enum | required | `add`, `update`, `remove` |
| `address` | string | required | CIDR notation, e.g. `192.168.1.1/24` |
| `interface` | string | required | Target interface name |
| `network` | string | — | Network address (auto-calculated if omitted) |
| `comment` | string | — | Optional comment |
| `disabled` | boolean | `false` | Disable the address entry |
| `dryRun` | boolean | `false` | Preview changes without applying |

**Example prompt:** *"Add 10.10.0.1/30 to vlan-mgmt on core-01, dry run first."*

---

## `list_dhcp_leases`

List DHCP lease assignments from a DHCP server.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | required | Router ID |
| `server` | string | — | Filter by DHCP server name |
| `status` | enum | `all` | `bound`, `waiting`, `offered`, `blocked`, `all` |
| `macAddress` | string | — | Exact MAC address filter (case-insensitive) |
| `limit` | integer | `100` | Max results (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** *"List all bound DHCP leases on core-01."*

---

## `list_routes`

List routes from the routing table.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | required | Router ID |
| `activeOnly` | boolean | `false` | Return only active routes |
| `staticOnly` | boolean | `false` | Return only static (non-dynamic) routes |
| `limit` | integer | `100` | Max results (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** *"Show all active static routes on core-01."*

---

## `manage_route`

Add or remove a static route. Idempotent for add operations — re-adding an identical route returns `already_exists`. Conflicts (same destination/gateway but different distance or disabled state) return a `CONFLICT` error with a recovery hint.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | required | Router ID |
| `action` | enum | required | `add`, `remove` |
| `dstAddress` | string | required | Destination address in CIDR notation or plain IP auto-converted to /32 (e.g. `0.0.0.0/0` or `10.77.0.4`) |
| `gateway` | string | required | Next-hop IP or exit interface |
| `distance` | integer | `1` | Administrative distance (1–255) |
| `routingTable` | string | — | Routing table name (default: `main`). Use for policy routing. |
| `comment` | string | — | Optional comment |
| `disabled` | boolean | `false` | Create in disabled state |
| `dryRun` | boolean | `false` | Preview changes without applying |

**Example prompt:** *"Add a default route via 10.0.0.1 on core-01, dry run first."*

---

## `list_firewall_rules`

List firewall filter or NAT rules in evaluation order.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | required | Router ID |
| `table` | enum | `filter` | `filter`, `nat` |
| `chain` | string | — | Filter by chain name (e.g. `forward`, `srcnat`) |
| `disabled` | enum | `all` | `true`, `false`, `all` |
| `limit` | integer | `100` | Max results (1–500) |
| `offset` | integer | `0` | Pagination offset |

**Example prompt:** *"Show all forward chain rules on core-01."*

---

## `manage_firewall_rule`

Add, remove, disable, or enable a firewall filter or NAT rule. Uses `comment` as the idempotency key — required for remove, disable, and enable actions.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `routerId` | string | required | Router ID |
| `table` | enum | `filter` | `filter`, `nat` |
| `action` | enum | required | `add`, `remove`, `disable`, `enable` |
| `chain` | string | required | Chain name (e.g. `forward`, `srcnat`) |
| `ruleAction` | string | required | RouterOS action (e.g. `drop`, `accept`, `masquerade`) |
| `srcAddress` | string | — | Source address/range |
| `dstAddress` | string | — | Destination address/range |
| `protocol` | enum | — | `tcp`, `udp`, `icmp`, `gre`, `ospf`, `all` |
| `srcPort` | string | — | Source port or range |
| `dstPort` | string | — | Destination port or range |
| `inInterface` | string | — | Incoming interface |
| `outInterface` | string | — | Outgoing interface |
| `comment` | string | — | Idempotency key — required for remove/disable/enable |
| `disabled` | boolean | `false` | Create in disabled state |
| `placeBefore` | string | — | Rule `.id` or comment to insert before |
| `dryRun` | boolean | `false` | Preview changes without applying |

**Example prompt:** *"Add a firewall rule to drop all traffic from 10.0.0.0/8 in the forward chain on core-01, comment it 'block-rfc1918', dry run first."*
