# OTLP Ingest

Waggle accepts OpenTelemetry data over **OTLP/HTTP** (protobuf + JSON, port 4318) and **OTLP/gRPC** (port 4317). Both transports feed the same Writer pipeline, so any signal received over one transport is indistinguishable from one received over the other.

## HTTP endpoints (port 4318)

| Method | Path | Signal | Request body |
|---|---|---|---|
| POST | `/v1/traces` | spans | `ExportTraceServiceRequest` |
| POST | `/v1/logs` | log records | `ExportLogsServiceRequest` |
| POST | `/v1/metrics` | metrics | `ExportMetricsServiceRequest` |

All three accept either:

- `Content-Type: application/x-protobuf` — the proto-encoded `ExportXxxServiceRequest` message.
- `Content-Type: application/json` — the same message in protojson form.

The response mirrors the request encoding (proto in, proto out; JSON in, JSON out). Successful responses are the canonical empty `ExportXxxServiceResponse`.

`Content-Encoding: gzip` is supported on inbound requests.

## gRPC services (port 4317)

The standard OTLP collector services are registered on a dedicated `grpc.Server`:

| Service | RPC |
|---|---|
| `opentelemetry.proto.collector.trace.v1.TraceService` | `Export` |
| `opentelemetry.proto.collector.logs.v1.LogsService` | `Export` |
| `opentelemetry.proto.collector.metrics.v1.MetricsService` | `Export` |

Plaintext only — gRPC TLS is not configured. The server is independent of the HTTP ingest/UI split: it always binds `--grpc-addr` (default `127.0.0.1:4317`). Set `--grpc-addr=""` (or `WAGGLE_GRPC_ADDR=""`) to disable the gRPC listener entirely.

## Pointing an SDK at it

The OTel SDKs default to gRPC, so in most cases the only environment variable you need is the endpoint:

```sh
export OTEL_SERVICE_NAME=my-service
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
# protocol defaults to grpc — no change needed
```

For HTTP/protobuf:

```sh
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
```

## CORS

Both HTTP listeners (UI/API and ingest, whether combined or split) send permissive CORS headers (gRPC negotiates its own browser story via gRPC-Web — not enabled here):

```text
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, Content-Encoding
```

That's there so a browser-based OTel exporter can POST to `/v1/*` from a different origin during development.

## Backpressure

Decoded batches go into a buffered channel (default capacity `1024` batches). A single writer goroutine drains the channel and commits to SQLite in transactions, flushing either when accumulated events reach `2000` or every `50ms`, whichever comes first.

If the channel is full, the response depends on transport:

- **HTTP**: `503 Service Unavailable` with a `Retry-After: 1` header.
- **gRPC**: `codes.Unavailable` (the OTLP-spec backpressure signal).

Standard OTel exporters retry both with exponential backoff, so this is the right contract — no data is silently dropped, but the writer never blocks ingest indefinitely.

A counter (`Writer.DroppedCount`) tracks rejected batches. It's not exposed on a metrics endpoint today; it's logged at warn level (`"ingest buffer full"`).

> **Note:** in normal local-development load, you should never see backpressure. If you do, you're either running a bulk import (use `cmd/loadgen-bulk` instead, which writes directly to SQLite) or your disk is the bottleneck.

## Error responses

HTTP:

| Status | When |
|---|---|
| `200 OK` | Batch accepted into the writer queue |
| `400 Bad Request` | Body failed to decode (malformed proto / JSON, or wrong message shape) |
| `415 Unsupported Media Type` | `Content-Type` is neither `application/x-protobuf` nor `application/json` |
| `503 Service Unavailable` (with `Retry-After: 1`) | Writer queue is full — exporter should retry |
| `500 Internal Server Error` | Failure encoding the response (rare) |

gRPC:

| Code | When |
|---|---|
| `OK` | Batch accepted into the writer queue |
| `Unavailable` | Writer queue is full — exporter should retry |
| (framework defaults) | Decode failures surface through gRPC's own framing/proto-unmarshal layer rather than waggle code |

## What gets stored

The OTLP transformer (`internal/otlp`) maps OTLP messages into waggle's internal model:

| OTLP concept | Waggle storage |
|---|---|
| `Resource` | One row in `resources`, deduplicated by attribute set |
| `InstrumentationScope` | One row in `scopes`, deduplicated by `(name, version)` |
| `Span` | One row in `events` with `signal_type='span'` |
| `Span.Events` | Child rows in `span_events` |
| `Span.Links` | Child rows in `span_links` |
| `LogRecord` | One row in `events` with `signal_type='log'` |
| Scalar metric (`Sum`, `Gauge`) data point | Folded into a `metric_events` row keyed by `(resource, scope, time, label-set)` |
| `Histogram` data point | Same as above; the histogram unpacks into `<name>.p50`, `<name>.p95`, `<name>.p99`, `<name>.sum`, `<name>.count`, `<name>.min`, `<name>.max` keys on the row |
| Exponential histograms, summaries | **Not stored** — appears in the attribute-key catalog only. See [[Limitations]] |

See [[Datasets and Schema|Datasets-and-Schema]] for the full schema.

## The `meta.*` reserved namespace

Waggle stamps `meta.signal_type`, `meta.span_kind`, `meta.metric_kind`, etc. on rows during ingest. If your SDK happens to emit one of those keys as a user attribute, **waggle overwrites it** with the system-computed value. The number of overwrites per batch is logged at warn level so you can see if an SDK is colliding.

Non-whitelisted `meta.foo` user keys pass through unchanged.

## Listener layout

By default, HTTP ingest and the UI/API share the same listener on `127.0.0.1:4318`, and the gRPC listener binds `127.0.0.1:4317` separately. To bind HTTP ingest on its own address (e.g. on `0.0.0.0` while keeping the UI on localhost), use `--ingest-addr` and `--ui-addr`. The gRPC listener is independent of that split — control it through `--grpc-addr`. See [[Configuration]].
