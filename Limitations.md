# Limitations

Waggle is a **local development viewer**, not a production observability backend. It's small enough to live next to your service, opinionated enough to be useful out of the box, and intentionally narrow in scope. This page is the catalogue of "things waggle does not do" — and where to look if you need them.

## Storage and retention

- **No long-term retention.** Default retention is `24h`; the sweep deletes anything older. You can disable it (`--retention 0`) but the SQLite file then grows without bound, and aggregation queries get slower as the table grows (see [[Performance]]).
- **No sampling.** Waggle stores 100% of what it receives. There is no head sampling, tail sampling, probabilistic drop, or "store only errors" feature. If your service emits 100k spans/sec, you do not want waggle in front of it.
- **No replication.** SQLite, single file, no built-in mirror. If the disk dies, the data is gone. (You probably don't care for a development tool — but if you did, you'd be running the wrong tool.)
- **No multi-tenancy.** One database, one shared namespace. There is a `meta.dataset` attribute that groups events by service-name by default, but it's a query-builder convenience, not isolation.

## Ingest

- **OTLP only** — both transports are supported (HTTP/protobuf + JSON on `:4318`, gRPC on `:4317`), but no other wire protocols.
- **No alternate wire protocols.** No Zipkin, no Jaeger Thrift, no Prometheus scrape, no statsd. If you need those, run an OpenTelemetry Collector with the right receivers and have it export to waggle over OTLP.
- **Backpressure is `503 + Retry-After` (HTTP) or `codes.Unavailable` (gRPC)** — not a write-ahead disk buffer. Standard OTel exporters retry, but if your producer doesn't, you'll lose batches under pressure. (You should not be hitting backpressure with normal local-development load.)
- **Exponential histograms and Summary metric types are dropped on ingest.** The keys appear in the attribute-key catalog (so autocomplete shows them) but the underlying data point is not stored. Histograms (regular, bucket-style) *are* stored — they unpack into `<name>.p50` / `.p95` / `.p99` / `.sum` / `.count` / `.min` / `.max` fields.

## Query

- **Cross-signal queries are not supported in one statement.** Each dataset (`spans` / `logs` / `metrics`) has its own column set; a single SELECT can't span them. You can correlate by `trace_id` across spans + logs by running two queries and joining client-side.
- **No SQL on the wire.** The query API is a JSON AST that compiles to parameterised SQL. That's a feature for safety (no injection surface, every field name validated against a whitelist) but it does mean you can't run "any SQL you can think of" against the API — you're limited to the operators the builder exposes (`=`, `!=`, `>=`, `in`, `contains`, `starts-with`, …) and the aggregations it understands. If you need raw SQL, point `sqlite3` at the file directly (read-only is fine while waggle is running, in WAL mode).
- **No JOINs in the query builder.** Each query targets one table. The trace-detail view *internally* joins `events` ⨝ `resources` ⨝ `span_events` ⨝ `span_links`, but that's fixed code, not user-driven.
- **No window functions, no CTEs, no UDFs from the user.** A custom percentile UDF is built in (`percentile(field, 0.99)`); user-defined SQLite functions are not exposed.
- **Aggregation queries over millions of rows take seconds.** See [[Performance]]. If you need sub-100ms aggregation over hundreds of millions of rows, you want a column store (DuckDB, ClickHouse, Honeycomb, …), not waggle.

## Concurrency and write throughput

- **Single writer goroutine.** Batches drain serially out of a buffered channel into one transaction at a time. This is fine for laptop-scale telemetry; it caps practical write throughput in the low-millions of events per minute on Apple Silicon.
- **No clustering.** One process, one database. There is no "waggle cluster mode."

## Operations and security

- **No authentication, no TLS termination.** Bind to `127.0.0.1` (the default) or run waggle behind a reverse proxy if you need either. There is no built-in `Authorization` check on `/api/*`, `/v1/*`, or the gRPC services.
- **No rate limiting.** Beyond the writer-queue backpressure, there is no per-client throttle.
- **No alerting, no SLOs, no notebooks.** This is an *exploration* tool, not a monitoring tool. If you want alert rules, dashboards-as-code, on-call paging — Grafana, Honeycomb's triggers, Datadog monitors etc. all do this; waggle does not.

## UI

- **No saved views or dashboards.** Query history is content-hashed and deduplicated, but it's a recents list, not a curated dashboard. The URL contains the full query state — share that link to share a view.
- **No annotations or notes on traces.** You can't write a comment on a trace and have it survive a `/api/clear`.
- **Single-user.** No accounts, no roles, no audit log. The `POST /api/clear` endpoint wipes everything for anyone who can reach it.

## What waggle is good at

The flip side of all of the above: when waggle is the right tool, it's a very pleasant tool.

- **Instant-on local development.** One binary, no Docker compose stack, no collector to configure.
- **One UI for all three signals.** Same query builder, same filters, same group-by — across spans, logs, and metrics.
- **Honeycomb-style query model.** Wide events, metric-name-as-attribute, `BY service.name` works the same for `COUNT(*)` and `MAX(requests.total)`.
- **Trace correlation.** Click a trace ID anywhere — list, log row, span detail — and land in the waterfall.
- **`less`-style logs tail.** `/`, `&`, `n`, `N`, `F`, `g`, `G` — works the way you already think.

If those are the things you want, waggle is the right tool. If you find yourself wishing for any of the items higher up on this page, you've grown out of the local-development sweet spot — and that's a good problem to have.

## See also

- [[Performance]] — what gets slow at what scale.
- [[FAQ]] — common confusions.
