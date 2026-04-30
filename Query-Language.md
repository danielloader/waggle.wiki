# Query Language

Queries are a **JSON AST** — the same shape the React UI sends, the same shape `POST /api/query` accepts. There's no SQL on the wire and no string DSL to learn. The query builder validates, then compiles to parameterised SQL against a per-dataset whitelist of fields.

## Shape

```json
{
  "dataset": "spans" | "logs" | "metrics",
  "time_range": { "from": "2026-04-30T10:00:00Z", "to": "2026-04-30T11:00:00Z" },
  "select":   [ /* aggregations */ ],
  "where":    [ /* filters */ ],
  "group_by": [ "service.name" ],
  "order_by": [ { "field": "count", "dir": "desc" } ],
  "having":   [ /* filters, but on aggregate aliases */ ],
  "limit":    1000,
  "bucket_ms": 60000
}
```

| Field | Required? | Notes |
|---|---|---|
| `dataset` | yes | One of `spans`, `logs`, `metrics`. Cross-signal queries are not supported (each dataset has a different column set). |
| `time_range.from` / `.to` | yes | RFC3339Nano string or integer nanoseconds. `to` must be strictly after `from`. |
| `select` | no | Empty = **raw-rows mode**: returns matching events instead of aggregates. |
| `where` | no | List of filter predicates (AND-ed). |
| `group_by` | no | Field names (real or virtual). One series per group. |
| `order_by` | no | Field names *or* aggregation aliases. Defaults to `time_ns DESC` in raw mode. |
| `having` | no | Same shape as `where`, but operates on aggregate aliases. |
| `limit` | no | Range `[0, 10_000]`. Defaults to `1000` for aggregations, `500` for raw rows. |
| `bucket_ms` | no | Group rows into time buckets of this many ms. Required for `rate_*` ops. |

## Aggregations (`select`)

```json
{ "op": "p99", "field": "duration_ns", "alias": "latency_p99" }
```

| Op | Takes a field? | Notes |
|---|---|---|
| `count` | no | `COUNT(*)` |
| `count_field` | yes | `COUNT(field)` — rows where the field is non-null |
| `count_distinct` | yes | `COUNT(DISTINCT field)` |
| `sum` / `avg` / `min` / `max` | yes | Standard aggregations |
| `p001`, `p01`, `p05`, `p10`, `p25`, `p50`, `p75`, `p90`, `p95`, `p99`, `p999` | yes | Percentile, computed via a custom SQLite UDF |
| `rate_sum` / `rate_avg` / `rate_max` | yes | Per-second delta of the underlying SUM/AVG/MAX between consecutive buckets. **Requires `bucket_ms > 0`**. The first bucket in each group emits `NULL` (no prior point to diff against). |

`alias` is optional but recommended — it's how `having` and `order_by` reference an aggregation result.

## Filters (`where` and `having`)

```json
{ "field": "http.response.status_code", "op": ">=", "value": 500 }
```

| Op | Value | Notes |
|---|---|---|
| `=`, `!=`, `>`, `>=`, `<`, `<=` | scalar | Standard comparisons |
| `in`, `!in` | non-empty array | `IN (...)` / `NOT IN (...)` |
| `exists`, `!exists` | (none) | `IS NOT NULL` / `IS NULL` |
| `contains`, `!contains` | string | `LIKE '%v%'` / `NOT LIKE '%v%'` |
| `starts-with`, `!starts-with` | string | `LIKE 'v%'` |
| `ends-with`, `!ends-with` | string | `LIKE '%v'` |

Field names are validated against `^[a-zA-Z0-9._\-/]+$`. Values are always parameter-bound — there's no string interpolation into the SQL.

Filters in `where` resolve the field against the per-dataset whitelist (see [[Datasets and Schema|Datasets-and-Schema]]) or fall through to `json_extract(attributes, '$."<key>"')`. Filters in `having` resolve against `select` aliases first.

## Time bucketing

Set `bucket_ms` to chart a time series:

```json
{ "bucket_ms": 60000, "select": [{ "op": "p95", "field": "duration_ns" }], "group_by": ["service.name"] }
```

This emits a synthetic `bucket_ns` column as the first SELECT entry. The compiled SQL groups by `(time_ns / bucket_ns) * bucket_ns`. Each combination of `bucket_ns + GROUP BY tuple` is one chart point.

`rate_*` aggregations require `bucket_ms` because they compute a per-bucket delta:

```json
{
  "dataset": "metrics",
  "bucket_ms": 60000,
  "select": [{ "op": "rate_sum", "field": "requests.total", "alias": "rps" }],
  "group_by": ["service.name"],
  "time_range": { "from": "2026-04-30T10:00:00Z", "to": "2026-04-30T11:00:00Z" }
}
```

## Raw-rows mode

If `select` is empty, the query returns the matching events themselves — same WHERE filters, ordered by `time_ns DESC`. Useful when you want to *see* the rows, not aggregate them.

Raw mode is incompatible with `group_by`, `having`, and `bucket_ms` — the validator rejects those combinations. Per-dataset column sets:

- **Spans:** `trace_id, span_id, parent_span_id, service_name, name, kind, start_time_ns, duration_ns, status_code, error, attributes`.
- **Logs:** `time_ns, service_name, severity_number, severity_text, body, trace_id, span_id, attributes`.
- **Metrics:** `time_ns, service_name, dataset, attributes` — no dedicated value/name columns since the metric name is folded into `attributes`.

## Examples

### Top-N slowest endpoints, last hour

```json
{
  "dataset": "spans",
  "time_range": { "from": "2026-04-30T10:00:00Z", "to": "2026-04-30T11:00:00Z" },
  "select":   [{ "op": "p99", "field": "duration_ns", "alias": "p99_ms" }],
  "where":    [{ "field": "is_root", "op": "=", "value": true }],
  "group_by": ["http.route"],
  "order_by": [{ "field": "p99_ms", "dir": "desc" }],
  "limit":    20
}
```

### Error rate per service, time series

```json
{
  "dataset":   "spans",
  "time_range": { "from": "2026-04-30T00:00:00Z", "to": "2026-04-30T11:00:00Z" },
  "bucket_ms": 60000,
  "select":    [{ "op": "count", "alias": "errors" }],
  "where":     [{ "field": "status_code", "op": "=", "value": 2 }],
  "group_by":  ["service.name"]
}
```

### Logs containing "decline", last 15 min

```json
{
  "dataset":   "logs",
  "time_range": { "from": "2026-04-30T10:45:00Z", "to": "2026-04-30T11:00:00Z" },
  "where":     [{ "field": "body", "op": "contains", "value": "decline" }]
}
```

(Empty `select` = raw rows.)

### Per-method request rate from metrics

```json
{
  "dataset":   "metrics",
  "time_range": { "from": "2026-04-30T10:00:00Z", "to": "2026-04-30T11:00:00Z" },
  "bucket_ms": 60000,
  "select":    [{ "op": "rate_sum", "field": "requests.total", "alias": "rps" }],
  "group_by":  ["http.request.method"]
}
```

## Calling it from your own tooling

Same shape, same endpoint:

```sh
curl -s -X POST http://localhost:4318/api/query \
  -H 'Content-Type: application/json' \
  -d @query.json | jq .
```

Response shape:

```json
{
  "columns":   [{ "name": "service_name", "type": "string" }, { "name": "count", "type": "int" }],
  "rows":      [["api-gateway", 4231], ["payments", 1208], …],
  "has_bucket": false,
  "group_keys": ["service_name"],
  "history_hash": "…"
}
```

`history_hash` is hex-encoded SHA-256 of the AST (excluding the time range) — re-runs of the same logical query share a hash, which is how the UI dedupes the history list and threads "filter by" links.

## See also

- [[Datasets and Schema|Datasets-and-Schema]] — what fields are real columns vs `json_extract` fall-throughs.
- [[API Reference|API-Reference]] — `/api/query` and friends.
