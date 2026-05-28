# Configuration

Every setting has both a flag and an environment variable. **Flags take precedence** over env vars; env vars take precedence over defaults.

## Reference

| Flag | Env | Default | Notes |
|---|---|---|---|
| `--db-path` | `WAGGLE_DB` | `./waggle.db` | SQLite file path. Created on first run. |
| `--addr` | `WAGGLE_ADDR` | `127.0.0.1:4318` | Bind address for UI, API, and OTLP/HTTP ingest (combined). |
| `--ingest-addr` | `WAGGLE_INGEST_ADDR` | — | Override to split OTLP/HTTP ingest onto its own listener. |
| `--ui-addr` | `WAGGLE_UI_ADDR` | — | Override to split the UI + API onto its own listener. |
| `--grpc-addr` | `WAGGLE_GRPC_ADDR` | `127.0.0.1:4317` | Bind address for OTLP/gRPC ingest. Independent of the HTTP split. Empty string disables. |
| `--no-open-browser` | `WAGGLE_NO_OPEN` | `false` | Skip the browser auto-open on startup. |
| `--retention` | `WAGGLE_RETENTION` | `24h` | Drop data older than this. Go duration; `0` disables. |
| `--log-level` | `WAGGLE_LOG_LEVEL` | `info` | `debug`, `info`, `warn`, `error`. |
| `--dev` | — | `false` | Dev mode: skip embedded UI, skip browser open, expose `/debug/pprof/*`. |
| `--mcp` | `WAGGLE_MCP` | `true` | Serve the read-only MCP endpoint at `/mcp` on the UI listener. See [[MCP Server\|MCP-Server]]. |
| `--tee` | `WAGGLE_TEE` | — | Mirror incoming log records to this path. `-` = stdout. See [[Tee Logs\|Tee-Logs]]. |
| `--tee-service` | `WAGGLE_TEE_SERVICE` | — | Comma-separated `service.name` allow-list. Empty = all services. |
| `--tee-severity` | `WAGGLE_TEE_SEVERITY` | — | Floor: `trace`, `debug`, `info`, `warn`, `error`, `fatal`. |
| `--tee-format` | `WAGGLE_TEE_FORMAT` | `console` | `console` (zerolog-style), `logfmt`, or `json` (NDJSON). |
| `--tee-color` | `WAGGLE_TEE_COLOR` | `auto` | ANSI colour for `console`: `auto` (TTY-detect), `always`, `never`. |

## Listener layout

The default `--addr 127.0.0.1:4318` binds **one** HTTP listener that serves everything HTTP:

| Path prefix | Handler |
|---|---|
| `/v1/*` | OTLP/HTTP ingest (traces, logs, metrics) |
| `/api/*` | JSON API consumed by the UI |
| `/mcp` | Read-only MCP endpoint (when `--mcp`, default on) — see [[MCP Server\|MCP-Server]] |
| `/` | Embedded React UI |

A second listener — the OTLP/gRPC server — runs in parallel on `--grpc-addr` (default `127.0.0.1:4317`). It is independent of the HTTP split: changing `--ingest-addr` does not move it. Set `--grpc-addr=""` to turn it off.

This default setup is what most users want — one URL to point HTTP exporters at, one to point gRPC exporters at, the same `--addr` URL to open in a browser.

### Splitting ingest from UI

If you want OTLP/HTTP ingest reachable over the network but the UI bound to localhost only — set both override flags:

```sh
waggle \
  --ingest-addr 0.0.0.0:4318 \
  --ui-addr     127.0.0.1:9000 \
  --grpc-addr   0.0.0.0:4317
```

When `--ingest-addr` and `--ui-addr` differ, waggle binds **two** HTTP listeners. Both still get the same CORS headers; the UI calls `/api/health` on startup to learn the real HTTP ingest address and the gRPC address (used for the "OTLP endpoint" hint in the sidebar).

If only one of the HTTP override flags is set, the other one falls back to `--addr`. The gRPC address is always controlled by `--grpc-addr` independently.

## Retention

Waggle runs a sweep every 10 minutes that deletes events older than `--retention` from `events`, `metric_events`, `span_events`, and `span_links`. `query_history` is **not** swept by retention; it has its own row cap.

The default of `24h` is meant for local development — long enough to look at a trace from "this morning", short enough that the SQLite file doesn't quietly grow into the gigabytes. If you want unbounded retention (e.g. for a soak test) pass `--retention 0`.

The retention sweep uses the same database connection pool as queries; on very large databases the sweep itself can take seconds. See [[Performance]].

## Database file

The SQLite database is fully owned by waggle. Open it with `sqlite3 waggle.db` and the schema is human-readable — see [[Datasets and Schema|Datasets-and-Schema]]. Common housekeeping:

```sh
# Compact the file (run while waggle is stopped — VACUUM rewrites the whole file)
sqlite3 waggle.db 'VACUUM;'

# Wipe everything without restarting waggle
curl -X POST http://localhost:4318/api/clear
```

### WAL mode and the `-shm` / `-wal` siblings

Waggle opens the database in **WAL** (write-ahead log) mode — the standard SQLite high-concurrency mode. You'll see two sibling files:

- `waggle.db-wal` — pending writes not yet checkpointed into the main file.
- `waggle.db-shm` — shared memory index for the WAL.

Both are managed by SQLite; do not move or delete them while waggle is running. When waggle shuts down cleanly, the WAL is checkpointed and the `-wal` file shrinks to zero.

## Dev mode

`--dev` changes a few defaults:

- The embedded UI is **not** served — use the Vite dev server on `:5173` instead, which proxies `/v1` and `/api` to waggle.
- The browser is not auto-opened.
- `/debug/pprof/*` endpoints are mounted (block + mutex profiles enabled).

Used by `go tool task dev`. You don't normally need to set this manually.
