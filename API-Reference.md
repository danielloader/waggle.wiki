# API Reference

The `/api/*` surface is the JSON API the React UI consumes. It's stable enough to script against — the same endpoints answer queries, list services, fetch traces, and seed autocomplete.

This is **not** the OTLP ingest API. For ingest, see [[OTLP Ingest|OTLP-Ingest]].

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | Liveness + the listen address used by the UI footer |
| GET | `/api/services` | List services in a dataset (`?dataset=spans\|logs\|metrics`) with row / error counts |
| GET | `/api/traces` | List trace summaries (root span per trace) |
| GET | `/api/traces/{traceID}` | Full trace detail — all spans + resources |
| GET | `/api/fields` | Attribute-key catalog (for the field picker) |
| GET | `/api/fields/{key}/values` | Attribute-value samples (for value autocomplete) |
| GET | `/api/span-names` | Distinct span names (for name autocomplete) |
| GET | `/api/logs/search` | FTS5-backed log body search |
| POST | `/api/query` | The big one — runs a structured query |
| GET | `/api/history` | Recent queries (deduplicated by AST) |
| GET | `/api/history/{hash}` | One query history entry by content hash |
| POST | `/api/clear` | Wipe all data (the SQLite tables, not the file) |

All responses are JSON. Errors are `{"error": "<message>"}` with a 4xx / 5xx status.

> Looking for an agent-facing interface rather than the UI's JSON API? The read-only [[MCP Server|MCP-Server]] is mounted at `/mcp` on the same listener and wraps the same store behind Model Context Protocol tools.

## `POST /api/query` — the big one

Runs a structured query (the same JSON AST the UI builds — see [[Query Language|Query-Language]]) and returns the results.

**Request:** see [[Query Language|Query-Language]] for the full shape.

**Response:**

```json
{
  "columns":   [{ "name": "service_name", "type": "string" }, { "name": "count", "type": "int" }],
  "rows":      [["api-gateway", 4231], ["payments", 1208]],
  "has_bucket": false,
  "group_keys": ["service_name"],
  "history_hash": "8c4f…"
}
```

| Field | Meaning |
|---|---|
| `columns` | Output schema. Each column has `name` and `type` (`string`, `int`, `float`, `bool`, `time`). |
| `rows` | Array of arrays. Positional, mapped to `columns`. |
| `has_bucket` | True when the query had `bucket_ms > 0`. The first column is the bucket time; group rows by `(bucket, group_keys)` for chart series. |
| `group_keys` | Aliases of `GROUP BY` expressions (excluding the bucket column). One series per unique tuple. |
| `history_hash` | Hex-encoded SHA-256 of the AST (excluding time range). Used to round-trip "filter by" clicks back to the originating query. Only set when `select` is non-empty. |

**Errors:**

- `400 Bad Request` — invalid JSON, validation error (unknown op, malformed field name, time-range issue, raw mode + group_by, …), or compilation failure.
- `500 Internal Server Error` — SQLite error (rare).

The query is recorded in `query_history` on success (deduplicated by AST hash, time range excluded). Raw-rows mode (empty `select`) is **not** recorded — "browse the table" isn't useful in the recent-queries list.

## `GET /api/services`

| Param | Default | Meaning |
|---|---|---|
| `dataset` | `spans` | `spans`, `logs`, or `metrics` — which signal to list services for |

```json
{
  "services": [
    { "service": "api-gateway", "event_count": 41203, "error_count": 84, "error_rate": 0.0020 }
  ]
}
```

`event_count` is the service's row count in the requested dataset (spans/logs from `events`, metrics from `metric_events`). `error_count` / `error_rate` are span-only (`status_code = 2`) and stay zero for the log and metric datasets. Used by the UI's service selector, which lists services for the dataset currently being queried.

## `GET /api/traces`

Query string parameters:

| Param | Default | Meaning |
|---|---|---|
| `service` | (all) | Filter to a single service |
| `from` / `to` | (no bound) | Time range — RFC3339Nano string or integer ns |
| `has_error` | (any) | `true` / `false` — keep only error / non-error roots |
| `limit` | `50` | Max trace rows |
| `cursor` | — | Opaque pagination cursor returned in `next_cursor` |

```json
{
  "traces": [
    { "trace_id": "…", "root_service": "api-gateway", "root_name": "GET /v1/orders",
      "start_ns": 1745000000000000000, "duration_ns": 12345678, "span_count": 14, "has_error": false }
  ],
  "next_cursor": "…"
}
```

## `GET /api/traces/{traceID}`

`{traceID}` is 32 lowercase hex characters. Returns `400` for malformed IDs, `404` if the trace isn't found.

```json
{
  "trace_id": "…",
  "spans": [
    { "trace_id": "…", "span_id": "…", "parent_span_id": "…",
      "resource_id": 1, "service_name": "api-gateway", "name": "GET /v1/orders",
      "kind": "SERVER", "start_ns": 0, "end_ns": 0, "duration_ns": 0,
      "status_code": 0, "status_message": "", "attributes": "{…}",
      "events": [ { "time_ns": 0, "name": "exception", "attributes": "{…}" } ],
      "links":  [ { "linked_trace_id": "…", "linked_span_id": "…", "attributes": "{…}" } ] }
  ],
  "resources": { "1": { "service_name": "…", "service_version": "…", "attributes": "{…}" } }
}
```

`attributes` is a JSON-encoded **string** (not nested JSON). The UI parses it client-side.

## `GET /api/fields`

| Param | Default | Meaning |
|---|---|---|
| `dataset` | `span` | `span`, `log`, or `metric` |
| `service` | (all) | Optional service filter |
| `prefix` | — | Filter to keys starting with this string |
| `limit` | `100` | Max rows |

```json
{ "fields": [ { "key": "http.route", "type": "string", "count": 41203 } ] }
```

`type` is one of `str` / `int` / `flt` / `bool` / `arr` / `kv` / `bytes`.

## `GET /api/fields/{key}/values`

Same params as `/api/fields`, plus `key` in the path. Returns string-form samples for str/int/bool keys (not float — too noisy):

```json
{ "values": ["GET", "POST", "PUT", "DELETE"] }
```

## `GET /api/span-names`

```text
?service=…&prefix=…&limit=50
```

```json
{ "names": ["GET /v1/orders", "POST /v1/orders", …] }
```

## `GET /api/logs/search`

| Param | Default | Meaning |
|---|---|---|
| `q` | — | FTS5 expression (operates over `body` and `name`). Empty = no text filter. |
| `service` | (all) | Service filter |
| `from` / `to` | (no bound) | Time range |
| `limit` | `200` | Max rows |
| `cursor` | — | Pagination cursor |

```json
{
  "logs": [
    { "log_id": 42, "time_ns": 0, "service": "payments", "severity": "ERROR", "severity_number": 17,
      "body": "card declined", "trace_id": "…", "span_id": "…", "attributes": "{…}" }
  ],
  "next_cursor": "…"
}
```

The FTS5 expression supports the standard operators — phrase queries (`"foo bar"`), `AND` / `OR` / `NOT`, prefix matching (`fo*`). Tokenizer is `porter unicode61`.

## `GET /api/history`

| Param | Default | Meaning |
|---|---|---|
| `limit` | `100` | Max rows |

```json
{
  "entries": [
    { "id": 11, "dataset": "spans",
      "query_json": "{…}",
      "display_text": "P99(duration_ns) BY service.name",
      "run_count": 4, "first_run_ns": 0, "last_run_ns": 0 }
  ]
}
```

Ordered by `last_run_ns` descending. `query_json` is the canonical AST (use it to rehydrate a query).

## `GET /api/history/{hash}`

`{hash}` is 64 lowercase hex characters (SHA-256). Returns `400` for malformed hashes, `404` if the entry isn't present (could have been pruned out by the row cap).

```json
{
  "id": 11, "dataset": "spans", "query_json": "{…}", "display_text": "…",
  "run_count": 4, "first_run_ns": 0, "last_run_ns": 0
}
```

Used by the trace-view "filter by" flow.

## `POST /api/clear`

Wipes all data tables: `events`, `metric_events`, `span_events`, `span_links`, `resources`, `scopes`, `attribute_keys`, `attribute_values`, `query_history`. Schema and indexes are preserved.

```json
{ "ok": true }
```

The on-disk file does **not** shrink — SQLite reuses freelist pages. Run `VACUUM` (with waggle stopped) if you need to reclaim space.

## `GET /api/health`

```json
{ "ok": true, "listen_addr": "127.0.0.1:4318", "grpc_addr": "127.0.0.1:4317" }
```

The UI calls this on startup to learn both the real HTTP ingest address and the gRPC ingest address (used for the OTLP-endpoint hints in the sidebar footer when `--ingest-addr` or `--grpc-addr` override the defaults). `grpc_addr` is an empty string when the gRPC listener is disabled (`--grpc-addr=""`).
