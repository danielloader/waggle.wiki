# Datasets and Schema

Waggle stores everything as **wide events** — a row per signal observation, with rich attribute context as JSON. Two storage surfaces, both wide-event shaped:

- **`events`** — spans + logs. One row per span or log record.
- **`metric_events`** — metrics, Honeycomb-style. One row per `(resource, scope, time, label-set)` tuple, with metric names folded in as attribute keys.

The split is an honest schema: span/log columns (`trace_id`, `severity_*`, `body`, …) don't exist on metric rows; metric-only concepts (`meta.metric_kind`, `meta.metric_unit`) don't exist on event rows.

## Datasets

A query's `dataset` field picks one signal:

| Dataset | Backing table | `signal_type` filter | Notes |
|---|---|---|---|
| `spans` | `events` | `signal_type = 'span'` | Trace data — has `trace_id`, `duration_ns`, `status_code`. |
| `logs` | `events` | `signal_type = 'log'` | Log records — has `severity_number`, `body`. FTS5-backed body search. |
| `metrics` | `metric_events` | (none — table is the filter) | Metric datapoints — name is an attribute field, not a column. |

Cross-signal queries are not supported. Each table has its own column set, so a mixed-signal `SELECT` can't be expressed without a UNION that doesn't pay for its complexity. *Within* a query, you can correlate by `trace_id` across spans and logs (run two queries, join them in your tool).

## The `meta.*` namespace

`meta.*` is a **reserved attribute prefix**. Waggle stamps these at ingest and exposes them as virtual columns on the underlying tables:

| Key | Meaning | On |
|---|---|---|
| `meta.dataset` | Logical namespace, defaults to `service.name` | events + metric_events |
| `meta.signal_type` | `'span'` / `'log'` (metric rows don't stamp this — the table itself is the discriminator) | events |
| `meta.span_kind` | OTel `SpanKind` enum name (`SERVER`, `CLIENT`, `INTERNAL`, …) | events |
| `meta.annotation_type` | `'span_event'` / `'link'` for span child rows | events |
| `meta.metric_kind` | `'sum'` / `'gauge'` / `'histogram'` / … | metric_events |
| `meta.metric_unit` | OTel unit string | metric_events |
| `meta.metric_temporality` | Counter shape (`cumulative` / `delta`) | metric_events |
| `meta.metric_monotonic` | Counter monotonicity (`true` / `false`) | metric_events |

If an OTel SDK happens to emit a `meta.signal_type` (or any other reserved key) attribute itself, **waggle overwrites it** with the system-computed value. The number of overwrites is logged with a warning so SDK bugs don't silently change query results. Non-whitelisted `meta.foo` keys pass through untouched.

## Real columns vs JSON fallthrough

When a query references a field, the builder looks it up in a per-dataset whitelist. If the field is in the whitelist, the SQL uses the **real column** (or a virtual column derived from JSON). If the field is *not* in the whitelist, the SQL falls through to `json_extract(attributes, '$."<key>"')`.

The fallthrough is transparent — `MAX(requests.total)` works whether or not `requests.total` ever lands as a real column. The whitelist exists so common fields can hit indexes.

### Common (all datasets)

| Field name | Resolves to | Type |
|---|---|---|
| `name` | `name` | string |
| `trace_id` | `trace_id` (hex on output) | string |
| `span_id` | `span_id` | string |
| `parent_span_id` | `parent_span_id` | string |
| `meta.signal_type`, `signal_type` | `signal_type` virtual column | string |
| `meta.span_kind` | `span_kind` virtual column | string |
| `meta.annotation_type` | `annotation_type` virtual column | string |
| `http.request.method` | `http_method` virtual column | string |
| `http.response.status_code` | `http_status_code` virtual column | int |
| `http.route` | `http_route` virtual column | string |
| `rpc.service` | `rpc_service` virtual column | string |
| `db.system` | `db_system` virtual column | string |

### Spans-only synthetic fields

| Field name | Resolves to | Type |
|---|---|---|
| `kind` | `span_kind` (alias for `meta.span_kind`) | string |
| `status_code` | `COALESCE(status_code, 0)` | int |
| `duration_ns` | `duration_ns` virtual column | int |
| `duration_ms` | `(duration_ns / 1000000)` | int |
| `start_time_ns` | `time_ns` (alias) | time |
| `is_root` | `(parent_span_id IS NULL)` | bool |
| `error` | `(status_code = 2 OR EXISTS (SELECT 1 FROM span_events …))` — true if status is `ERROR` or the span has an `exception` event | bool |

### Logs-only synthetic fields

| Field name | Resolves to | Type |
|---|---|---|
| `severity_number` | `severity_number` | int |
| `severity_text` | `severity_text` | string |
| `body` | `body` | string |
| `error` | `(severity_number >= 17)` — OTel `ERROR` band starts at 17 | bool |

## The `events` table

```sql
CREATE TABLE events (
  event_id         INTEGER PRIMARY KEY,
  time_ns          INTEGER NOT NULL,
  end_time_ns      INTEGER,
  duration_ns      INTEGER GENERATED ALWAYS AS (end_time_ns - time_ns) VIRTUAL,
  resource_id      INTEGER NOT NULL,
  scope_id         INTEGER,
  service_name     TEXT NOT NULL,
  name             TEXT NOT NULL,

  trace_id         BLOB,
  span_id          BLOB,
  parent_span_id   BLOB,

  status_code      INTEGER,    -- spans only
  status_message   TEXT,
  trace_state      TEXT,
  flags            INTEGER,

  severity_number  INTEGER,    -- logs only
  severity_text    TEXT,
  body             TEXT,
  observed_time_ns INTEGER,

  attributes       TEXT NOT NULL DEFAULT '{}',

  -- meta.* virtual columns extracted from JSON for fast filtering
  dataset          TEXT GENERATED ALWAYS AS (json_extract(attributes, '$."meta.dataset"'))     VIRTUAL,
  signal_type      TEXT GENERATED ALWAYS AS (json_extract(attributes, '$."meta.signal_type"')) VIRTUAL,
  span_kind        TEXT GENERATED ALWAYS AS (json_extract(attributes, '$."meta.span_kind"'))   VIRTUAL,
  annotation_type  TEXT GENERATED ALWAYS AS (json_extract(attributes, '$."meta.annotation_type"')) VIRTUAL,

  http_method      TEXT    GENERATED ALWAYS AS (json_extract(attributes, '$."http.request.method"'))     VIRTUAL,
  http_status_code INTEGER GENERATED ALWAYS AS (json_extract(attributes, '$."http.response.status_code"')) VIRTUAL,
  http_route       TEXT    GENERATED ALWAYS AS (json_extract(attributes, '$."http.route"'))               VIRTUAL,
  rpc_service      TEXT    GENERATED ALWAYS AS (json_extract(attributes, '$."rpc.service"'))              VIRTUAL,
  db_system        TEXT    GENERATED ALWAYS AS (json_extract(attributes, '$."db.system"'))                VIRTUAL
) STRICT;
```

Indexes cover the dominant query shapes: `(signal_type, time_ns)`, `(service_name, signal_type, time_ns)`, root-span lookup, span duration sort, error filter, HTTP route + status, log severity. Trace-by-id has its own partial index.

`events.body` and `events.name` are mirrored into an FTS5 virtual table (`events_fts`, porter unicode61 tokenizer) so log search is sub-second on millions of rows. Metric *names* are not in the FTS index — they're structured identifiers and would pollute porter tokenisation; metric search goes through the attribute-key catalog instead.

## The `metric_events` table

```sql
CREATE TABLE metric_events (
  event_id     INTEGER PRIMARY KEY,
  time_ns      INTEGER NOT NULL,
  resource_id  INTEGER NOT NULL,
  scope_id     INTEGER,
  service_name TEXT NOT NULL,
  attributes   TEXT NOT NULL DEFAULT '{}',
  dataset      TEXT GENERATED ALWAYS AS (json_extract(attributes, '$."meta.dataset"')) VIRTUAL
) STRICT;
```

**One row per OTel export cycle per `(resource, scope, time_ns, label-set)` tuple.** Every scalar metric observed at that moment for that label set lands as an attribute key — e.g. `requests.total = 1423` is the attribute `"requests.total": 1423`. There is no dedicated `value` or `metric_name` column.

This is the *Metrics 2.0* / Honeycomb model. It means:

- `MAX(requests.total)` resolves through `json_extract` like any other attribute — no separate metric language.
- `GROUP BY http.method` works transparently because the metric's labels are just attributes.
- Multiple metrics observed at the same time and label set fold into one row, so a typical export cycle produces fewer rows than scalar metric counts would suggest.

### Histograms

Histograms unpack into sibling fields on the same folded row:

```text
<name>.p50, <name>.p95, <name>.p99,
<name>.sum, <name>.count, <name>.min, <name>.max
```

So `MAX(latency_seconds.p99)` and `SUM(latency_seconds.count)` both work, treating histograms as plain attribute fields.

> **Note:** as of writing, exponential histograms and summary types are **not** stored — they appear in the attribute-key catalog (so autocomplete shows them) but the row itself is dropped. See [[Limitations]].

## Resources, scopes, span events, span links

- **`resources`** — deduplicated `(service.name, sdk.*, attributes)` tuples. Multiple events with the same resource share a `resource_id`.
- **`scopes`** — instrumentation scope identities (`scope.name`, `scope.version`).
- **`span_events`** — OTel `Span.Events` (annotations on a span). Keyed by `(trace_id, span_id, seq)`, `WITHOUT ROWID`.
- **`span_links`** — OTel `Span.Links`. Same key shape.

The trace-detail view joins `events` ⨝ `resources` ⨝ `span_events` ⨝ `span_links` to assemble the waterfall.

## Attribute catalogs

Two small tables back the **Fields panel** and value autocomplete in the UI:

- `attribute_keys` — `(signal_type, service_name, key, value_type)` with `count` and `last_seen_ns`. Lets the field picker rank common keys and surface metric names alongside real attributes.
- `attribute_values` — `(signal_type, service_name, key, value)` with `count` and `last_seen_ns`. Only populated for `str` / `int` / `bool` types — value autocomplete on free-form text is too noisy.

These are upserted in the same transaction that writes the events, so the field picker reflects what's been ingested without needing a separate scan.

## Schema version

Tracked in `schema_meta`:

```sql
SELECT key, value FROM schema_meta WHERE key = 'version';
```

Currently version `3` (split events / metric_events). Schema migrations are forward-only — opening a database written by an older waggle, on a newer one, runs the missing `CREATE` / `ALTER` / `DROP INDEX` statements idempotently on startup.

## Querying it directly

The SQLite file is a normal SQLite database. Open it from any client:

```sh
sqlite3 waggle.db
sqlite> .schema events
sqlite> SELECT service_name, COUNT(*) FROM events
        WHERE signal_type = 'span' GROUP BY service_name;
```

Just don't write to it while waggle is running — that's what the `/api/query` endpoint is for, and it goes through the same query builder + validation that the UI uses.
