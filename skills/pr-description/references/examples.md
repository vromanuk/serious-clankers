# PR description examples

Worked examples in the required shape. Open when drafting a description of the same kind.

## Small config change

```text
## Summary

Why: Warehouses WH-104 and WH-105 are not on the replication allowlist, so their orders are not copied to the reporting database. Adding them to the existing allowlist is enough: replication already copies every warehouse on it.

How: Adds both warehouse IDs to `replicatedWarehouses` in `replication-config.yaml`, next to the existing warehouses.

Risk: No breaking change; no change to authorization, stored data or deploy order.

## Testing

Config review only. Both IDs appear in the rendered allowlist.
```

## Feature across components (Flow and How to review)

```text
## Summary

Why: A client needs the list of metrics a device reports before it can request their values, and the API has no way to list them. A listing reads the small per-day index files instead of the data files, as the older API does, so it stays cheap for long time ranges.

How:
- `MetricsService::list_metrics` returns the device's distinct metrics in the time range, sorted, in batches.
- The file lookup authorizes the caller for the device before listing its index files.
- The handler serves `ListMetrics`; `ResponseEncoder` turns both `GetValues` and `ListMetrics` results into response messages.

Flow:
  client ── ListMetrics ──► handler ──► MetricsService ──► file lookup ──► query engine
                                                           (new: index files)

How to review:
- Start with `list_metrics` and its request checks: they decide what a listing returns.
- Look hardest at the file lookup: a missing authorization check would list another device's metrics.
- Skim the `QueryEngine` generic change: `GetValues` behavior is unchanged.

Risk: No breaking change; the listing requires the same authorization as `GetValues`.

Notes: A day whose files fail to list is left out, as in the older API.

## Testing

Unit tests cover the request checks, the file lookup's authorization and the response encoding. Service tests run `ListMetrics` against an object storage mock: the exact metrics, a listing error, a request without a token.
```

## Deploy step of a migration (config only)

```text
## Summary

Why: We are moving exports from the legacy exporter to the new export worker. Production has no export worker yet, so new customers cannot be served from the new bucket. The worker runs next to the legacy exporter, so both serve exports until the legacy exports expire.

How:
- Adds helm values for the export worker in production, in the same shape as staging. It writes to the `exports-v2` bucket.
- Migration plan: new customers are served from the new bucket from the start. After the bucket's 30-day retention, the existing customers move to it, and the legacy exporter is turned off.
- Each pod gets 12Gi of memory, and the worker scales between 2 and 6 pods, because production holds far more rows than staging.

Risk: No breaking change; the legacy exporter keeps serving existing customers.

## Testing

The worker is covered by unit tests and was verified in staging against the legacy export: ABC-123.
```

## Fix with an enabling refactor

```text
## Summary

Why: `create_balanced_channel` opens connections without a connect timeout. If the TCP handshake never completes, as can happen right after the server pod restarts, the connect blocks until the kernel stops retrying the SYN (~2 min on Linux), and every request on that channel waits behind it until its own deadline. During the last inventory-service deploy, checkout requests failed for ~90 s this way (ABC-456). When the connect fails fast, the request goes to the other replica.

How:
- `GrpcClientConfig` gets `connect_timeout` (default 1 s), and `create_balanced_channel` applies it.
- The field is why many files change: the struct had no constructor, so every hand-written config listed all fields. The PR adds `GrpcClientConfig::new(host, api_port)` and moves those configs to struct update syntax, with no behavior change.

How to review:
- Start with `create_balanced_channel`: the timeout and its default.
- Skim the config migration commit: it is mechanical; check that each config keeps its non-default values.

Risk: No breaking change; `connect_timeout` defaults to 1 s for every client.

## Testing

`call_fails_within_three_seconds_when_the_server_never_accepts_the_connection` failed before the fix. A staging restart under load: ~5 s requests for 2 min before, slowest 0.69 s after (ABC-456).
```
