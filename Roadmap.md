# Roadmap

## v0.1 ✅

- stdio transport
- `get_system_status`, `list_interfaces`, `create_vlan`, `manage_ip_address`
- Circuit breaker, retry engine, connection pool
- Env-var credential source

## v0.2 (current) ✅

- Firewall rule tools (`list_firewall_rules`, `manage_firewall_rule`)
- Static route tools (`list_routes`, `manage_route`) with routing table support
- DHCP lease listing (`list_dhcp_leases`)
- HTTP/SSE transport (`MIKROMCP_TRANSPORT=http`)

## v0.3 (planned)

- Vault credential source
- RBAC / identity enforcement
- Config snapshot & diff
