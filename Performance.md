# Performance

Waggle is designed for **interactive** queries against local development data. Datasets that fit comfortably in laptop RAM and disk — say, the last day of telemetry from a handful of services — are the design target.

This page summarises the published query benchmark; the source of truth lives in `docs/benchmark.md` in the repo and is regenerated when the benchmark numbers change.

## Headline

On a 10-million-event SQLite database (~4.4 GB on disk, mixed spans / logs / metrics, MacBook Apple Silicon, NVMe SSD, pure-Go SQLite driver):

| Query shape | Median |
|---|---|
| Trace list (`LIST traces`, root spans + span-count subquery, LIMIT 50) | **2 ms** |
| Raw span rows (LIMIT 500, ORDER BY time DESC) | **1 ms** |
| `COUNT(*)` all metric events | **4 ms** |
| `COUNT(*)` all logs | **75 ms** |
| `COUNT(*)` all spans | **526 ms** |
| `COUNT(*)` spans bucketed 1h | **3 s** |
| Service summary (span count + error rate per service, 8 services) | **9 s** |
| `COUNT(*)` spans GROUP BY `http_route` (24 distinct routes) | **10 s** |
| `P50/P95/P99 duration_ns` by service | **12 s** |
| `P95 duration_ns` bucketed 1h (percentile time-series) | **9 s** |

Two numbers worth highlighting:

- **Targeted lookups (single trace, raw rows, single COUNT)** are sub-second because indexes match the access pattern directly.
- **Whole-table aggregations across millions of spans** take seconds — this is the cost of a wide-event store on a laptop SSD with a pure-Go SQLite driver. Acceptable for a "hit query, get a coffee, look at the chart" interactive flow on big datasets, but not what you'd accept from a production observability backend.

## Reproducing

```sh
# 1. Generate a 10M-row test database (~20 min on Apple Silicon, ~4.5 GB on disk)
go tool task loadgen-bulk -- --db ./waggle-test.db --total 10000000

# 2. Run the benchmark battery
go tool task bench-queries -- --db ./waggle-test.db --runs 3
```

Pass `--seed N` to `loadgen-bulk` for a reproducible dataset.

## Notes on the numbers

- All timings are **median of 3 consecutive runs** against a warm OS page cache. Cold-cache numbers are 2–10× higher.
- Driver: [`modernc.org/sqlite`](https://gitlab.com/cznic/sqlite) — pure Go, no CGO. Trades 1.5–2× of CGO `mattn/go-sqlite3`'s raw throughput for a static-binary, cross-compiles-everywhere build. Worth it for a tool you `go install`.
- Schema is v3 — split `events` (spans + logs) and `metric_events` (folded Honeycomb-style). Indexes match the dominant query shapes the UI emits; the build process drops historical indexes that have since been subsumed.
- WAL mode, autocheckpoint at the SQLite default. The WAL truncates back to zero on clean shutdown.
- Percentiles are computed via a custom SQLite UDF over the result set, not by `PERCENTILE_CONT`. The cost is dominated by the underlying scan + sort.

## Why it's fast where it's fast

- **Trace list** hits a partial index on `(service_name, time_ns DESC, trace_id) WHERE signal_type = 'span' AND parent_span_id IS NULL`. A correlated `span_count` subquery uses the trace-id index. The result is a couple of millisecond random reads.
- **Raw span rows** is just `ORDER BY time_ns DESC LIMIT 500` against a covering composite index. No aggregation.
- **Metric event counts** are tiny because the metric schema folds many metrics into one row per export cycle — far fewer rows than naive scalar storage would have.

## Why it's slow where it's slow

- **`GROUP BY` over millions of rows** is bounded by sequential scan + hash aggregation. SQLite is a single-threaded executor; throwing more cores at it doesn't help on one query.
- **Percentiles** sort the row set. `P95 bucketed 1h` is many small sorts in series.
- **Pure-Go SQLite** is the constant-factor hit; switching to CGO would shave 30-50% off the worst cases. Not worth losing the static binary for the interactive use case.

## When waggle is the wrong tool

If you find yourself routinely running queries that take more than a few seconds to interactively iterate on, you've outgrown the local-development sweet spot. See [[Limitations]] for what to use instead.
