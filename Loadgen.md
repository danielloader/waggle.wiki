# Loadgen

Waggle ships with a small OTel client that drives realistic trace, log, and metric traffic at a running instance. It uses the **real** OpenTelemetry Go SDK (`otlptracehttp`/`grpc`, `otlploghttp`/`grpc`, `otlpmetrichttp`/`grpc`) — payloads exercise the same ingest path your services would, on either transport (`--protocol http|grpc`).

There are two load generators:

| Tool | Purpose |
|---|---|
| `cmd/loadgen` | Stream realistic OTel traffic at a running waggle (over the wire). |
| `cmd/loadgen-bulk` | Fill a fresh SQLite database with millions of synthetic events directly (bypasses ingest). For benchmarking. |

## `loadgen` — wire-level traffic

```sh
# Defaults: 5 traces/s, no logs, metrics every second
go tool task loadgen

# Run for 30 seconds at 20 traces/s
go tool task loadgen -- --rate 20 --duration 30s

# Metrics only, one export every 10s — good for building up a tidy chart
go tool task loadgen -- --rate 0 --logs-rate 0 --metrics-rate 0 --metrics-interval 10s
```

### Useful flags

```sh
go tool task loadgen -- --help
```

| Flag | Default | Notes |
|---|---|---|
| `--endpoint` | `127.0.0.1:4318` (or `:4317` with `--protocol grpc`) | OTLP host:port |
| `--protocol` | `http` | OTLP transport: `http` or `grpc`. If you keep the default endpoint, switching to `grpc` swaps the port to 4317 automatically. |
| `--insecure` | `true` | Use `http://` instead of `https://` (HTTP only) / disable TLS (gRPC) |
| `--rate` | `5.0` | Traces per second (0 disables) |
| `--logs-rate` | `0` | Log records per second (0 disables) |
| `--metrics` | `true` | Emit demo metrics |
| `--metrics-rate` | `20` | Counter bumps per second across all services (0 keeps gauges only) |
| `--metrics-interval` | `1s` | OTel `PeriodicReader` cadence |
| `--jitter` | `0.3` | Fraction of inter-trace period to randomise [0.0–1.0] |
| `--duration` | `0` | How long to run (`0` = until Ctrl-C) |
| `--services` | (all) | Comma-separated service-name subset |
| `--list` | — | Print built-in trace templates and exit |
| `--parallelism` | `4` | Concurrent trace emitters |
| `--log-every` | `2s` | How often to log throughput stats |

### Built-in trace templates

Run `go tool task loadgen -- --list` to see them. Each renders with fresh timestamps at emit time, so durations are realistic. Attribute keys match the semconv names that waggle's generated columns look for (`http.route`, `http.response.status_code`, `db.system`, `rpc.service`), so generated data lights up the corresponding indexes and UI panels.

### Metrics emitted

Per service, the generator emits common host-metrics shapes so queries like `MAX(memory.rss_bytes)` and `AVG(cpu.utilization)` have something to chart:

| Metric | Kind | Notes |
|---|---|---|
| `requests.total` | counter | Bumped at `--metrics-rate` |
| `memory.used_bytes`, `memory.free_bytes`, `memory.rss_bytes` | gauges | |
| `cpu.utilization` | gauge | Two CPUs per service |
| `network.bytes_sent`, `network.bytes_received` | observable counters | |

Each gauge wobbles deterministically around a per-service baseline, so charts look real.

## `loadgen-bulk` — direct fill for benchmarking

Bypasses the OTLP ingest path entirely and writes synthesised rows straight to SQLite. **Don't run this against your normal `waggle.db`** — point it at a fresh file.

```sh
# Creates ./waggle-test.db (~4.5 GB at 10M events, takes ~20 min on Apple Silicon)
go tool task loadgen-bulk -- --db ./waggle-test.db --total 10000000
```

Use `--seed N` for a reproducible dataset; otherwise the seed is time-based. Run `go run ./cmd/loadgen-bulk --help` for the full list of flags (signal split, attribute cardinality, time window, etc.).

### Why bypass ingest?

Bulk fill is for **query** benchmarks — you want a large, realistic dataset to time queries against, not to measure the ingest path. Going through OTLP/HTTP would add hours to dataset generation for no signal.

Use `loadgen` (not `loadgen-bulk`) if you want to test ingest throughput.

## `bench-queries` — query timing battery

Once you have a fat database, the bench harness runs the canonical query shapes the UI emits and reports min / median / max:

```sh
# 3 runs per query
go tool task bench-queries -- --db ./waggle-test.db --runs 3
```

Output is a table — see [[Performance]] for example results.

## Running them all together

A useful flow for working on a query-builder feature:

```sh
# Terminal 1
go tool task dev

# Terminal 2 — keep some traffic flowing in the background
go tool task loadgen -- --rate 10 --logs-rate 5

# Browser at http://localhost:5173
```
