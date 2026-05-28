# Getting Started

Waggle is a single static Go binary. Run it, point an OTel exporter at it, open the UI in a browser. No collector to configure, no Docker compose stack, no agent to install.

## Install

### Homebrew (macOS)

```sh
brew install --cask danielloader/tap/waggle
```

It's a Cask (a prebuilt binary), so the `--cask` flag is explicit. Linux Homebrew doesn't support casks — Linux users want the [packages](#linux-packages) below.

### Pre-built binary

Grab a release archive from [Releases](https://github.com/danielloader/waggle/releases), extract, run.

```sh
./waggle
```

The binary auto-opens `http://localhost:4318` in your default browser. Pass `--no-open-browser` (or set `WAGGLE_NO_OPEN=1`) to suppress that.

### Linux packages

`.deb`, `.rpm`, `.apk`, and Arch `.pkg.tar.zst` packages (amd64 + arm64) are attached to each [release](https://github.com/danielloader/waggle/releases). They install the binary to `/usr/bin/waggle`, with `README`/`LICENSE` under `/usr/share/doc/waggle/`. Packages are **unsigned**, so some installers need an explicit "allow untrusted" flag.

```sh
# Debian / Ubuntu
sudo dpkg -i waggle_*_amd64.deb

# Fedora / RHEL / openSUSE
sudo rpm -i waggle-*.x86_64.rpm        # or: sudo dnf install ./waggle-*.x86_64.rpm

# Alpine (unsigned, hence --allow-untrusted)
sudo apk add --allow-untrusted waggle_*_x86_64.apk

# Arch
sudo pacman -U waggle-*-x86_64.pkg.tar.zst
```

### Docker

Images are published to GitHub Container Registry, multi-arch (amd64 / arm64).

```sh
docker run --rm -p 4318:4318 -p 4317:4317 -v $(pwd)/data:/data \
  ghcr.io/danielloader/waggle:latest
```

Mount a host directory at `/data` if you want the SQLite file to survive container restarts.

### From source

Requires Go 1.26+ and Node 22+ (for the Vite UI build).

```sh
git clone https://github.com/danielloader/waggle.git
cd waggle
go tool task build
./bin/waggle
```

`go tool task` uses the `go-task` version pinned in `go.mod` — no system install needed.

### `go install` (headless server only)

```sh
go install github.com/danielloader/waggle/cmd/waggle@latest
waggle
```

This skips the Vite UI build, so the binary serves the OTLP ingest endpoints (HTTP + gRPC) and the `/api/*` surface, but `/` returns *"UI not built"*. Useful for agent-style deployments where only ingest + API are needed.

## First run

```sh
$ ./waggle
time=… level=INFO msg="ui/api listening" addr=127.0.0.1:4318
time=… level=INFO msg="grpc listening"   addr=127.0.0.1:4317
```

By default waggle:

- Listens on `127.0.0.1:4318` for UI, API, and OTLP/HTTP ingest on the same port.
- Listens on `127.0.0.1:4317` for OTLP/gRPC ingest on a separate port.
- Stores data in `./waggle.db` (a SQLite database in the current directory).
- Drops events older than **24h** every 10 minutes.
- Auto-opens a browser to the UI.

## Point an exporter at it

OpenTelemetry SDK defaults Just Work — the SDK default is gRPC, so just set the endpoint:

```sh
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
export OTEL_SERVICE_NAME=my-service
```

For HTTP/protobuf instead:

```sh
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
```

Waggle accepts both **protobuf** and **JSON** OTLP/HTTP payloads on the same endpoints — content-type negotiation is automatic.

| Endpoint | Signal |
|---|---|
| `POST /v1/traces` (HTTP) | spans |
| `POST /v1/logs` (HTTP) | log records |
| `POST /v1/metrics` (HTTP) | metrics |
| `TraceService.Export` (gRPC) | spans |
| `LogsService.Export` (gRPC) | log records |
| `MetricsService.Export` (gRPC) | metrics |

See [[OTLP Ingest|OTLP-Ingest]] for backpressure semantics and the full transport table.

## See some data

If you don't have a service to point at it yet, run the bundled load generator:

```sh
# In a second terminal, with waggle still running:
go tool task loadgen
```

That streams realistic traces, logs, and metrics from the *real* OTel Go SDK — exactly what your own services would emit. See [[Loadgen]].

## Where to next

- [[UI Guide|UI-Guide]] — what the screens do, keyboard shortcuts, query builder.
- [[Configuration]] — flags and environment variables.
- [[Query Language|Query-Language]] — build the same queries the UI does, programmatically.
- [[Limitations]] — what waggle isn't designed for.
