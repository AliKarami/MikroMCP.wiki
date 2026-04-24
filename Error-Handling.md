# Error Handling

## Error Categories

Every error includes a machine-readable category, code, and recovery hint:

| Category | When |
|---|---|
| `VALIDATION` | Invalid input parameters |
| `NOT_FOUND` | Resource doesn't exist |
| `CONFLICT` | Resource exists with different config |
| `ROUTER_UNREACHABLE` | Network connectivity failure |
| `ROUTER_AUTH_FAILED` | Bad credentials |
| `ROUTER_TIMEOUT` | Request timed out |
| `ROUTER_BUSY` | Circuit breaker is open |
| `CONFIGURATION` | Missing or invalid server configuration |

Retryable errors include a `retryAfterMs` hint. Conflict errors suggest alternative actions or tools.

## Error Response Shape

```json
{
  "category": "CONFLICT",
  "code": "ROUTE_CONFLICT",
  "message": "Route 10.0.0.0/8 via 192.168.1.1 already exists but with different configuration (distance=5, disabled=false). Requested distance=1, disabled=false.",
  "details": {
    "existing": { "distance": "5", "disabled": "false" },
    "requested": { "distance": "1", "disabled": "false" }
  },
  "recoverability": {
    "retryable": false,
    "suggestedAction": "Remove the existing route first, or use manage_route with action=remove before re-adding.",
    "alternativeTools": ["manage_route with action=remove"]
  }
}
```

---

## Resilience

### Retry Engine

Read-only tools automatically retry on transient network errors (`ECONNREFUSED`, `ECONNRESET`, `ETIMEDOUT`) and HTTP 5xx responses.

Backoff formula: `min(baseDelay × 2^attempt + jitter, maxDelay)`

Defaults: 3 retries, 200 ms base delay, 5 s cap.

Write tools skip the retry layer to prevent partial-apply double-fires.

### Circuit Breaker

Per-router, three-state (closed → open → half-open):

- **Closed** (normal): requests pass through
- **Open** (tripped): requests fail immediately with `ROUTER_BUSY`; no traffic to the router
- **Half-open** (probing): after 30 s cooldown, one probe request is allowed through

Opens after 5 consecutive failures. Closes on the first successful probe.

Each router has an independent circuit breaker — one unreachable router doesn't affect tools targeting other routers.
