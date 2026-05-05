# Development

A short guide for building waggle from source, hacking on it, and running the test suite.

## Prerequisites

- **Go 1.26+** — module-pinned tools (`go-task`, `air` is a one-time install).
- **Node 22+** — for the Vite UI build. Node is *only* needed at build time; the released binary is pure Go.

One-time setup:

```sh
go install github.com/air-verse/air@latest
(cd ui && npm install)
```

## Running locally

```sh
go tool task dev
```

This starts both:

- **Go** with hot reload on `127.0.0.1:4318` (HTTP) and `127.0.0.1:4317` (gRPC) via `air -c .air.toml`.
- **Vite dev server** on `127.0.0.1:5173`, proxying `/v1` and `/api` to the Go server.

Open http://localhost:5173 for the UI with HMR. The OTLP ingest is still on `:4318` (HTTP) and `:4317` (gRPC); point exporters there.

## Tasks

Tasks are defined in `Taskfile.yml` and run via [go-task](https://taskfile.dev), pinned as a module-local tool in `go.mod` — no system install needed. Run `go tool task` with no arguments to list every target.

Useful targets:

| Task | What it does |
|---|---|
| `go tool task build` | Build the UI and compile a single static binary into `bin/waggle`. |
| `go tool task test` | Run Go and UI tests. |
| `go tool task test:go` | Go tests only. |
| `go tool task test:ui` | UI tests only (`npm test --if-present`). |
| `go tool task typecheck` | `tsc --noEmit` + `go vet`. |
| `go tool task fmt` | `gofmt` + `goimports` on Go sources. |
| `go tool task loadgen -- --rate 20` | Stream OTel traffic at a running waggle. See [[Loadgen]]. |
| `go tool task loadgen-bulk -- --db ./test.db --total 1000000` | Direct SQLite fill for benchmarking. |
| `go tool task bench-queries -- --db ./test.db` | Run the query-timing battery. |
| `go tool task release:snapshot` | Local goreleaser snapshot (archives + Docker image, no publish). Requires `goreleaser` on PATH. |
| `go tool task release:check` | Lint the goreleaser config. |
| `go tool task clean` | Remove `bin/`, `tmp/`, and the embedded UI dist directory. |

## Project layout

```text
cmd/
  waggle/        # server entry point
  loadgen/       # OTel trace/log/metric load generator (real OTel SDK)
  loadgen-bulk/  # Direct SQLite fill (bypasses ingest, for benchmarks)
  bench-queries/ # Query timing harness
internal/
  api/           # JSON API for the UI (/api/*)
  config/        # Flag + env parsing
  ingest/        # OTLP/HTTP decode + OTLP/gRPC handler + buffered writer + tee
  otlp/          # OTLP -> internal model transform
  query/         # Structured query builder (validates + compiles to SQL)
  server/        # HTTP + gRPC wiring (ingest + UI/API listeners)
  store/         # Storage seam + SQLite implementation (schema, queries)
  ui/            # Embedded React build (//go:embed all:dist)
ui/              # Vite + React + TanStack Router + Tailwind source
docs/            # Screenshots + benchmark.md (source-of-truth perf numbers)
```

## Where to start when adding…

| You want to add… | Files to touch |
|---|---|
| A new query operator | `internal/query/types.go` (op const), `internal/query/validate.go` (validation), `internal/query/builder.go` (SQL emission), `ui/src/features/query/*` (UI affordance) |
| A new virtual column | `internal/store/sqlite/schema.sql` (the column), `internal/query/builder.go` (`commonRealColumn` / `spanRealColumn` / `logRealColumn`), index if it's a hot field |
| A new API endpoint | `internal/api/router.go` |
| A new OTLP feature | `internal/otlp/transform.go` (mapping), `internal/store/models.go` if a new field is needed, `internal/store/sqlite/queries.go` (write path) |
| A new tee output format | `internal/ingest/tee.go` (`teeFormat` enum + per-format encoder) |
| A new screen in the UI | `ui/src/routes/*Page.tsx` + `ui/src/router.tsx` |

## Testing

Go tests live next to source (`*_test.go`). The end-to-end ingest tests under `internal/ingest/e2e_*_test.go` spin up a real OTLP/HTTP listener, push fixture payloads through, and assert on what landed in SQLite — that's the integration suite. There are also SDK-driven tests using the real OTel Go SDK (`sdk_integration_test.go`, `sdk_varied_test.go`, and `sdk_grpc_integration_test.go` for the gRPC transport).

For UI changes, run the Vite dev server (`go tool task dev`) and click through the relevant flow. There's no headless-browser suite; UI tests are `npm test`-driven where present.

## Releases

Releases are cut via [goreleaser](https://goreleaser.com/) on a tag push. Configuration lives in `.goreleaser.yaml`. Artefacts:

- Release archives (Linux / macOS / Windows × amd64 / arm64).
- Docker images on `ghcr.io/danielloader/waggle`.

The CI workflow runs the build + tests on every PR. See `.github/workflows/`.

## Code style

- Standard Go: `gofmt`, `goimports`, lower-case package names, `slog` for logging, no `any` where a concrete type fits.
- TypeScript: `tsc --noEmit -p tsconfig.app.json` is the gate. Strict mode on.
- No `// TODO` without an issue link.
- Tests for behaviour, not coverage. Prefer the `internal/ingest/e2e_*` style (real listener, real payloads) over heavy mocking.

## Pull requests

- Run `go tool task fmt && go tool task typecheck && go tool task test` locally.
- Reference an issue if there is one.
- Keep the diff focused — separate refactors from feature work.

## Useful debugging

- **`--dev` exposes `/debug/pprof/*`** — block + mutex profiles enabled. Helpful for chasing writer-loop stalls.
- **The writer logs `"writeBatch failed"` with the event count** if a transaction fails — usually means a schema mismatch or a malformed attributes JSON; the `internal/otlp` transformer is supposed to make that impossible, so it's a bug to investigate.
- **`/api/health`** returns `{"ok": true, "listen_addr": "...", "grpc_addr": "..."}` — quick liveness check.

## License

Apache 2.0 — see `LICENSE` in the repo root.
