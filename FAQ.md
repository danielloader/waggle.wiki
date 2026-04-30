# FAQ

## Why "waggle"?

Bees do a [waggle dance](https://en.wikipedia.org/wiki/Waggle_dance) to share locations with the rest of the hive. It's a nice metaphor for distributed tracing — a span saying "I went here, then there, then there" — and the OTel mascot happens to be a bee.

## Should I run waggle in production?

No. See [[Limitations]] — no auth, no TLS, no replication, no sampling, no retention beyond a few days. It's a development tool. For production, use an OpenTelemetry Collector + a hosted backend (Honeycomb, Grafana stack, Datadog, …).

## Can I point my OTel SDK at it directly, or do I need a collector?

Directly. Waggle implements the OTLP/HTTP receiver that the standard OTel SDKs export to by default. The collector is useful if you want to multiplex (send the same data to waggle *and* to your real backend), or if you have a non-OTel producer (Prometheus scrape, Zipkin, statsd) that needs translation — but you don't need a collector to use waggle.

```sh
export OTEL_SERVICE_NAME=my-service
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
```

## Why OTLP/HTTP only — no gRPC?

Two reasons. First, HTTP is the path of least resistance for a static-binary tool: no gRPC server, no proto reflection at runtime, no extra deps. Second, HTTP keeps the listener trivially testable from `curl` and the browser, which matters for an interactive dev tool. Most OTel SDKs default to HTTP/protobuf already.

## How is this different from Jaeger / Tempo / Prometheus / Loki?

| | Jaeger | Tempo | Prometheus | Loki | **Waggle** |
|---|---|---|---|---|---|
| Traces | yes | yes | no | no | **yes** |
| Logs | no | no | no | yes | **yes** |
| Metrics | no | no | yes | no | **yes** |
| Production-grade | yes | yes | yes | yes | **no** |
| One binary, no deps | no | no | no | no | **yes** |
| Same query UI for all signals | no | no | n/a | n/a | **yes** |

Waggle is a development viewer that's intentionally narrow in scope. The trade-off is: you get a much smaller install footprint and a unified UI, but at the cost of everything you'd want in production (sampling, retention, replication, auth, alerts).

## Where does waggle put the data?

By default, in `./waggle.db` in the directory you ran waggle from — a SQLite file. Override with `--db-path` or `WAGGLE_DB`. See [[Configuration]] and [[Datasets and Schema|Datasets-and-Schema]].

You'll see two sibling files: `waggle.db-wal` and `waggle.db-shm`. Those are SQLite's WAL artefacts; don't move or delete them while waggle is running.

## Can I open the database in a SQL client?

Yes. SQLite is happy with concurrent readers in WAL mode while waggle is writing. `sqlite3 waggle.db` works fine. Don't *write* to it from another process — that's what the API is for.

```sh
sqlite3 waggle.db
sqlite> SELECT service_name, COUNT(*) FROM events
        WHERE signal_type = 'span' GROUP BY service_name;
```

## Why is `MAX(requests.total)` a thing? Where's `requests.total` defined?

That's the [Metrics 2.0](https://www.honeycomb.io/blog/honeycomb-metrics) / Honeycomb folding model. The metric's name is an attribute *field*, not a column or a separate table. One row in `metric_events` represents `(resource, scope, time, label-set)`; every metric observed at that moment for that label set lands as a key in the row's `attributes`. So `MAX(requests.total)` is just `MAX(json_extract(attributes, '$."requests.total"'))` under the hood, and groups, filters, percentiles all compose with it the same way they would for any attribute.

See [[Datasets and Schema|Datasets-and-Schema]] for the full model.

## I emitted a metric and I don't see it. Why?

A few possibilities:

- **Exponential histograms or summaries.** Not stored — see [[Limitations]]. Switch to a regular bucket histogram, gauge, or counter.
- **Wrong endpoint.** The OTel SDK has separate endpoints for traces / logs / metrics in some configurations. Set `OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318` (without the `/v1/...` suffix) — the SDK appends `/v1/metrics` for you.
- **Export hasn't happened yet.** The OTel `PeriodicReader` defaults to a 60s interval. Either wait, or set `OTEL_METRIC_EXPORT_INTERVAL=10000` for a faster cadence.
- **The retention sweep ate it.** If your time range is "last 1h" but retention is `15m`, you're querying a window past the data.

## Why are some queries fast and some slow?

Because waggle is a wide-event store on SQLite — targeted lookups (a single trace, a service-scoped time-bounded list) hit indexes and return in milliseconds, while whole-table aggregations across millions of rows do sequential scans and take seconds. See [[Performance]] for numbers.

If you're routinely waiting more than a few seconds, you've outgrown the local-dev sweet spot. See [[Limitations]].

## Can I share a query URL with a colleague?

Yes — the URL contains the full query state (filters, group-by, aggregates, time range, granularity, dataset). Time range is **absolute** on the wire (e.g. `2026-04-30T10:00:00Z`), not relative, so the link reproduces a fixed window rather than "the last hour from when you click it."

## How do I clear all the data?

```sh
curl -X POST http://localhost:4318/api/clear
```

This wipes all rows but preserves the schema and indexes. The on-disk file does **not** shrink — SQLite reuses freelist pages. To reclaim disk, stop waggle and run `sqlite3 waggle.db 'VACUUM;'`.

## What's `meta.signal_type` and why is it on every event?

It's a system-stamped attribute waggle uses to discriminate spans from logs in the unified `events` table — see [[Datasets and Schema|Datasets-and-Schema]]. The `meta.*` namespace is reserved; if your SDK happens to set one of those keys itself, waggle overwrites it on ingest and warns about it in the logs so you can fix the SDK.

## Is `meta.dataset` the same as the dataset URL parameter?

No, confusingly:

- The `dataset` URL parameter (`?dataset=spans`) picks the **signal type** to query — spans, logs, or metrics.
- The `meta.dataset` attribute is a **logical namespace** stamped on each event (defaulting to `service.name`). It's a Honeycomb concept — the unit of separation within one tenant — and you can filter or group by it. It's not authoritative isolation.

## Can I run multiple waggles on one machine?

Yes — point each at a different `--db-path` and a different `--addr`:

```sh
waggle --db-path ./waggle-frontend.db --addr 127.0.0.1:4318 &
waggle --db-path ./waggle-backend.db  --addr 127.0.0.1:4319 &
```

Each instance is fully independent.

## What does `--dev` do?

Disables the embedded UI (so you can develop with the Vite dev server proxying `/v1` and `/api` to waggle), skips the browser auto-open, and exposes `/debug/pprof/*`. Used by `go tool task dev`. You don't normally set it manually.

## Can I extend the query builder with my own ops or fields?

Not without a fork — the operator set is hard-coded in `internal/query`. Adding a new aggregation is a small change (add the const, add the SQL emitter, update validation), so a fork is reasonable for a one-off; but there's no plugin mechanism today.

## How do I report a bug or contribute?

[GitHub Issues](https://github.com/danielloader/waggle/issues) for bugs. PRs welcome — see [[Development]] for the local toolchain.
