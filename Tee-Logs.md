# Tee Logs

`--tee` mirrors incoming OTLP **log records** to a second output in a human-readable format. It's a strict passthrough — SQLite is still the authoritative store, the UI is unchanged, and a tee write failure never breaks ingest.

Only logs are tee'd; spans and metrics go to SQLite as normal.

## Two common shapes

### 1. Watch logs in a terminal while you explore traces + metrics in the browser

When a trace in the UI points at a service, you can often just glance at the tailing terminal to see *that* service's logs scroll past — no context-switch.

```sh
# Colourised live feed, filtered to two services, WARN+ only
waggle --tee - \
  --tee-service api-gateway,payments \
  --tee-severity warn
```

### 2. Save logs to disk for later investigation

For long-running local sessions, or when you need a durable copy the SQLite retention sweep won't eventually drop:

```sh
# Rolling log file, logfmt (grep/awk-friendly)
waggle --tee logs/waggle.logfmt --tee-format logfmt

# NDJSON — one record per line, jq-friendly
waggle --tee logs/waggle.ndjson --tee-format json

# Paginate a live feed through less with ANSI-aware paging
waggle --tee - --tee-color always | less -R
```

## Flags

| Flag | Env | Default | Notes |
|---|---|---|---|
| `--tee` | `WAGGLE_TEE` | — | Path to mirror to, or `-` for stdout. Empty = disabled. |
| `--tee-service` | `WAGGLE_TEE_SERVICE` | — | Comma-separated `service.name` allow-list. Empty = all services. |
| `--tee-severity` | `WAGGLE_TEE_SEVERITY` | — | Floor: `trace`, `debug`, `info`, `warn`, `error`, `fatal`. Empty = no floor. |
| `--tee-format` | `WAGGLE_TEE_FORMAT` | `console` | `console` (zerolog-style), `logfmt`, `json` (NDJSON). |
| `--tee-color` | `WAGGLE_TEE_COLOR` | `auto` | ANSI colour for `console`: `auto` (TTY-detect), `always`, `never`. |

## Format reference

### `console` (default)

A zerolog-inspired one-line format with severity pill, service, body, and `key=value` attributes:

```text
2026-04-30T11:24:33Z INF api-gateway  GET /v1/orders status=200 duration_ms=14.2
2026-04-30T11:24:34Z WRN payments     retrying card auth attempt=2 reason=timeout
2026-04-30T11:24:35Z ERR payments     card declined error="auth_decline" customer_id=42
```

Colour rules (when colour is on):

- Severity pill: dim grey (`TRC`, `DBG`), green (`INF`), yellow (`WRN`), red (`ERR`, `FAT`).
- Body: bright white.
- Attribute keys: cyan.
- Attribute values: default; specific keys (`error`, `exception.message`, `exception.type`, …) bright red on `ERROR`-level rows.

ANSI SGR escapes that come **in** with the log body are honoured (so a service that prints already-coloured output doesn't have its escapes rendered as text).

### `logfmt`

Standard logfmt — one record per line, `key=value` pairs, values quoted when they contain spaces or special characters.

```text
time=2026-04-30T11:24:33Z level=info service=api-gateway msg="GET /v1/orders" status=200 duration_ms=14.2
time=2026-04-30T11:24:34Z level=warn service=payments msg="retrying card auth" attempt=2 reason=timeout
```

Grep-friendly. Pipe to `awk -F= …` for ad-hoc extraction.

### `json` (NDJSON)

One JSON object per line, ready for `jq`:

```text
{"time":"2026-04-30T11:24:33Z","level":"info","service":"api-gateway","body":"GET /v1/orders","attributes":{"status":200,"duration_ms":14.2}}
```

```sh
waggle --tee - --tee-format json | jq 'select(.level == "error")'
```

## Filtering

Two filters compose:

- **Service allow-list** — `--tee-service api-gateway,payments` keeps records whose `service.name` matches one of the listed services. Comma-separated, no spaces required.
- **Severity floor** — `--tee-severity warn` keeps records with `SeverityNumber >= 13`. The mapping uses the start-of-band number for each level (TRACE=1, DEBUG=5, INFO=9, WARN=13, ERROR=17, FATAL=21).

Filtering is applied in the tee path only — the SQLite store still gets every record, regardless of tee filters.

## Ordering vs ingest

The tee fires **before** the writer enqueues the batch, so:

- The mirror reflects exactly what was accepted from the wire.
- A subsequent backpressure rejection (`503`) doesn't desynchronise tee from store — the OTel exporter retries, and you'll see the batch in tee twice. This is preferable to silently losing a window of logs from the mirror.

## Failure mode

Tee writes are best-effort:

- A write error (broken pipe to `less`, full disk, …) is logged **once** at `warn` level and the tee goes silent for the rest of the process lifetime.
- Ingest keeps going regardless. The store is authoritative.
- On `SIGINT` / `SIGTERM`, waggle flushes the buffered writer and closes the tee file.

## Why "logs only"

Spans and metrics aren't great fits for a tail-able human stream:

- A span is interesting in *context* — its parent, its children, the timeline. The trace waterfall is the right surface for that.
- Metrics are aggregates over time; a per-export-cycle dump isn't useful in a terminal.

Logs, by contrast, are already a stream-of-text format on the producing side, and many local debugging workflows already involve `tail -f`. Tee gives that workflow back, with cross-service multiplexing baked in.
