# PR description examples

Worked examples in the required shape. Open when drafting a description of the same kind.

## Small config change

```text
## Summary

**Why:** Warehouses WH-104 and WH-105 are not on the replication allowlist, so their orders are not copied to the reporting database. Adding them to the existing allowlist is enough: replication already copies every warehouse on it.

**How:** Adds both warehouse IDs to `replicatedWarehouses` in `replication-config.yaml`, next to the existing warehouses.

**Risk:** No breaking change; no change to authorization, stored data or deploy order.

## Testing

Config review only. Both IDs appear in the rendered allowlist.
```

## Feature across components (Flow and How to review)

````text
## Summary

**Why:** `ListMetrics` returns UNIMPLEMENTED. A client builds a `GetValues` request from metric names, such as the readings a device reported last week, and no RPC of the new API returns them.

A listing needs only the distinct metrics, not their values, and ingestion already stores them: each day's index files hold one row per metric. Reading those instead of the data files keeps the cost of a listing independent of how many values the days hold. As in the older API, the trade-off is that a metric counts for its whole day.

```text
data files    one row per value               read by GetValues
index files   one row per metric per day      read by ListMetrics
```

**How:** Adds `MetricsService::list_metrics`, which returns the device's distinct metrics, sorted, in batches. Like the older API, it reads the per-day index files instead of the data files.
- **Request checks:** the request is checked before any file lookup, so a refused listing never reaches object storage.
- **File lookup:** the caller is authorized for the device before its index files are listed, because the service lists them with its own storage credentials.
- **Query and encoding:** the handler serves `ListMetrics`, and `ResponseEncoder` turns both `GetValues` and `ListMetrics` results into response messages.

**Risk:** No breaking change; the listing requires the same authorization as `GetValues`.

**Notes:** A day whose files fail to list is left out, as in the older API.

---

### Flow
```text
client ── ListMetrics ──► handler (metrics-api)
   ▼
Request checks — MetricsService::list_metrics (metrics-common)          new
   │     ├─ a metric outside the index ──────────────► UNIMPLEMENTED
   │     └─ filters with no value in common
   │        (name = A and name = B) ─────────────────► one empty batch, no file lookup
   ▼
File lookup (metrics-api)                               new: index files
   ├─ authorize the caller for the device ──────────► refused: PERMISSION_DENIED
   └─ list the days' index files, 10 s deadline ────► storage error or deadline: UNAVAILABLE
   ▼
Query — QueryEngine: SELECT DISTINCT … ORDER BY over the files
   ▼
Encoding — ResponseEncoder ──► ListMetricsResponse messages
```

---

### How to review

| | Where | Why |
|---|---|---|
| **1. Start with** | `list_metrics` and its request checks | They decide what a listing returns. |
| **2. Core logic** | the file lookup | A missing authorization check would list another device's metrics. |
| **3. Skim** | the `QueryEngine` generic change | `GetValues` behavior is unchanged. |

## Testing

Unit tests cover the request checks, the file lookup's authorization and deadline, and the response encoding. Service tests run `ListMetrics` against an object storage mock: the exact metrics, a listing error, a request without a token.
````

## Deploy step of a migration (config only)

```text
## Summary

**Why:** We are moving exports from the legacy exporter to the new export worker. Production has no export worker yet, so new customers cannot be served from the new bucket. The worker runs next to the legacy exporter, so both serve exports until the legacy exports expire.

**How:** Adds the export worker to production with the same helm values as staging, next to the legacy exporter. It writes to the `exports-v2` bucket.
- **Migration plan:** new customers are served from the new bucket from the start. After the bucket's 30-day retention, the existing customers move to it, and the legacy exporter is turned off.
- **Resources:** each pod gets 12Gi of memory, and the worker scales between 2 and 6 pods, because production holds far more rows than staging.

**Risk:** No breaking change; the legacy exporter keeps serving existing customers.

## Testing

The worker is covered by unit tests and was verified in staging against the legacy export: ABC-123.
```

## Fix with an enabling refactor

```text
## Summary

**Why:** `create_balanced_channel` opens connections without a connect timeout. If the TCP handshake never completes, as can happen right after the server pod restarts, the connect blocks until the kernel stops retrying the SYN (~2 min on Linux), and every request on that channel waits behind it until its own deadline. During the last inventory-service deploy, checkout requests failed for ~90 s this way (ABC-456).

When the connect fails fast, the request goes to the other replica.

**How:** Adds `connect_timeout` to `GrpcClientConfig`, 1 s by default, which `create_balanced_channel` applies to every connection.
- **`GrpcClientConfig::new`:** the field is why many files change: the struct had no constructor, so every hand-written config listed all fields. The PR adds `GrpcClientConfig::new(host, api_port)` and moves those configs to struct update syntax, with no behavior change.

**Risk:** No breaking change; `connect_timeout` defaults to 1 s for every client.

### How to review

| | Where | Why |
|---|---|---|
| **1. Start with** | `create_balanced_channel` | The timeout and its default decide the fix. |
| **2. Skim** | the config migration commit | It is mechanical; check that each config keeps its non-default values. |

## Testing

`call_fails_within_three_seconds_when_the_server_never_accepts_the_connection` failed before the fix. A staging restart under load: ~5 s requests for 2 min before, slowest 0.69 s after (ABC-456).
```
