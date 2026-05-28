# MCP Server

Waggle ships a read-only [Model Context Protocol](https://modelcontextprotocol.io) server so an MCP client — Claude Code, Claude Desktop, or anything that speaks MCP — can explore your stored traces, metrics, and logs.

It's a thin adapter over the same query engine the UI uses: every tool maps onto an existing store read path or the structured [[Query Language|Query-Language]] builder. There's no new query logic, and the write paths (ingest, clear, retention) are **never** exposed — an agent can read but not mutate.

## Transports

One set of tools, two ways to connect.

### Over HTTP — talk to a running waggle (recommended)

The endpoint is mounted at `/mcp` on the UI listener and is **on by default** (`--mcp` / `WAGGLE_MCP`, see [[Configuration]]). Point your client at a running waggle:

```sh
claude mcp add --transport http waggle http://127.0.0.1:4318/mcp
```

This reads the live database the running server is writing to, so an agent sees data as it lands. The endpoint follows the UI listener — if you split listeners with `--ui-addr`, `/mcp` moves with the UI, not with ingest.

### Over stdio — point at a database file

The `waggle mcp` subcommand serves the same tools over stdin/stdout against a database file, for clients that spawn the process directly. No server needs to be running:

```sh
claude mcp add waggle -- waggle mcp --db-path /path/to/waggle.db
```

| Flag | Env | Default | Notes |
|---|---|---|---|
| `--db-path` | `WAGGLE_DB` | `./waggle.db` | SQLite file to open (read-only use). |
| `--log-level` | `WAGGLE_LOG_LEVEL` | `info` | Logs go to **stderr** — stdout is reserved for the MCP protocol. |

## Tools

All tools are read-only. Discovery tools (`list_*`) let an agent learn the schema before composing a `query`.

| Tool | Purpose | Default / max rows |
|---|---|---|
| `list_services` | Services reporting spans, with span / error counts | — |
| `list_fields` | Queryable attribute keys for a dataset (the schema) | 100 / 500 |
| `list_field_values` | Observed values for one attribute key | 50 / 200 |
| `list_span_names` | Distinct span names | 50 / 200 |
| `query` | Run a structured query over spans / logs / metrics | 100 / 1000 |
| `list_traces` | Recent root spans matching service / time / error | 25 / 100 |
| `get_trace` | Full trace waterfall (spans, events, links) by trace id | — |
| `search_logs` | FTS5 search over log bodies | 50 / 200 |
| `recent_queries` | Recently run structured queries (deduplicated) | 50 / 200 |

### The `query` tool

`query` takes the same structured-query AST documented in [[Query Language|Query-Language]] — `select` aggregations (`count`, `sum`, `avg`, `min`, `max`, `p50`/`p90`/`p95`/`p99`, `rate_*`), `where` filters, `group_by`, `order_by`, `having`, and `bucket_ms` for time-series. Leave `select` empty for raw matching rows. `dataset` is one of `spans`, `logs`, `metrics`. Unknown fields resolve against event attributes automatically, so metric names work as fields (`MAX(requests.total)`) — see [[Datasets and Schema|Datasets-and-Schema]].

## Time ranges

The query engine is intentionally absolute-only (it keeps the server stateless), so the MCP layer resolves time for you. Every query-style tool accepts a `time_range` object:

```jsonc
{ "last": "1h" }                              // relative window ending now (Go duration)
{ "from": "2026-05-15T09:00:00Z", "to": "…" } // absolute RFC3339 or integer unix nanoseconds
```

`last` takes precedence over `from`/`to`. When `time_range` is omitted entirely it defaults to **the last 1 hour**.

> **Heads-up:** if your data is older than the window you ask for, you'll get zero rows. waggle's default `--retention` is `24h`, so relative windows like `{"last":"1h"}` are the common case — but when querying an older `.db` over stdio, reach for absolute `from`/`to`.

## Result-size guardrails

MCP results are fed back into a model's context, so every list tool caps hard at the limits in the table above (smaller than the UI's). A `query` that hits its row limit returns `"truncated": true` with a note to narrow the time range or add filters — so an agent knows to refine rather than assuming it saw everything.

## Read-only by design

The MCP server is handed the same `store.Store` the rest of waggle uses, but only the read methods are bound to tools. Ingest (`WriteBatch`), `clear`, and retention are unreachable through MCP. The HTTP endpoint inherits the UI listener's bind address (localhost by default) and CORS handling.

## See also

- [[Query Language|Query-Language]] — the AST the `query` tool accepts.
- [[Datasets and Schema|Datasets-and-Schema]] — the wide-event model and `meta.*` fields.
- [[API Reference|API-Reference]] — the `/api/*` HTTP surface the UI uses (and the same store behind MCP).
