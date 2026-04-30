# UI Guide

The waggle UI is one explore page that switches dataset (spans / logs / metrics) via a pill in the URL, plus a query-history view and a specialised trace-waterfall page. The same query builder, filters, group-by, aggregations, and time range work across all three signals — there is no separate "logs UI" or "metrics UI".

## Pages at a glance

| Path | What it does |
|---|---|
| `/events?dataset=spans` | The unified explore page, scoped to spans. |
| `/events?dataset=logs` | Same page, scoped to logs (FTS5-backed body search). |
| `/events?dataset=metrics` | Same page, scoped to metrics. Metric names appear as attribute fields. |
| `/traces`, `/logs`, `/metrics` | Redirects into `/events` with the right `dataset` preset. |
| `/traces/$traceId` | Trace waterfall + span detail pane. |
| `/history` | Recent queries, deduplicated by AST. |

Every URL serialises the full query state — filters, group-by, aggregates, time range, granularity — so links reproduce the exact view a colleague was looking at.

## The explore page

The page has three stacked sections, top to bottom:

1. **Dataset pill + time range** — pick the signal, pick the window. Time range is absolute on the wire (RFC3339Nano); the relative-range picker (`Last 1h`, `Last 15m`) resolves before the request goes out.
2. **Query builder** — Honeycomb-style. `WHERE`, `SELECT` (aggregations), `GROUP BY`, `ORDER BY`, `HAVING`, `LIMIT`. Field names autocomplete from the live attribute catalog scoped to your selected service.
3. **Results** — either a chart or a table. Multi-`SELECT` queries render one chart per aggregation (each with its own y-axis and Edit-chart popover).

### Charts

When a query has a time bucket (`bucket_ms > 0`), each `SELECT` becomes its own stacked chart with an SI-suffixed y-axis (`1.4G`, `600m`, `1.2M`). Each chart has an **Edit chart** popover for missing-values handling — connect, zero, gap.

If there's a `GROUP BY`, the chart splits one line per group. The Overview tab below the charts rolls each aggregation up into a single column for at-a-glance comparisons.

### Raw rows mode

If `SELECT` is empty, the result is a table of matching events ordered by time descending — same filters, but no aggregation. Use this when you want "show me the actual rows" rather than a count or percentile. Limit defaults to 500 rows in this mode.

Raw mode is incompatible with `GROUP BY`, `HAVING`, and `bucket_ms` (the validator rejects those combinations).

## Trace waterfall

Click a trace-id from the spans list (or paste one into the URL) to open `/traces/$traceId`. The waterfall:

- Honeycomb-style horizontal bars, parent → child by depth.
- Click any span to open the right-hand attribute pane.
- Service name and operation name are shown alongside the bar; bars are coloured by service.
- The right pane shows two namespaces: `meta.*` (waggle-stamped — see [[Datasets and Schema|Datasets-and-Schema]]) and user attributes.
- The trace ID at the top of the page links back to the `/events` query that produced it (when you arrived via the explore page — the URL carries a `source_query` shortcode).

### "Filter by" from a span attribute

Inside the span attribute pane, click any attribute pill to add it as a filter to the originating query and jump back. The originating query is recovered from the `query_history` table by content hash (`history_hash` round-trips on the URL), so the filter applies to *the query you came from*, not a fresh one.

## Logs Tail

The `/events?dataset=logs` page has a **Tail** tab — a `less`-style focused follow view. Query and chart collapse out of the way so the feed fills the pane.

Lines render in a zerolog-inspired console format:

- Bold severity pill on the left.
- White log body.
- Cyan `key=` with logfmt-style values for attributes.
- Bold-red highlights for common error attributes (`error`, `exception.message`, `exception.type`, …) on `ERROR`-level rows.
- ANSI SGR escapes in log bodies are honoured.

The Copy button writes the visible buffer to the clipboard as plain text (ANSI stripped).

### Keyboard shortcuts (modelled on `less`)

| Key | Action |
|---|---|
| `/` | Search (highlight matches — body, attribute keys, attribute values) |
| `&` | Filter (hide non-matching lines; pattern persists when the prompt closes) |
| `n` / `N` | Next / previous match |
| `Enter` / `Shift+Enter` | Same as `n` / `N` while the search prompt is focused |
| `Esc` | Close prompt (search clears; filter is kept) |
| `F` | Toggle Follow (resume tailing) |
| `g` / `G` | Jump to top / bottom |

Both prompts support **smart case** (lowercase pattern = case-insensitive, any uppercase = sensitive) and a `.*` toggle for regex. Filter has an extra `!` toggle for "show lines that DON'T match". Filter and search compose — `&pay` narrows to payment lines, then `/declined` highlights card declines within that view.

## Query history

Every successful `/events` query lands in a local `query_history` table keyed by a content hash of the AST (time range *excluded*, so re-running the same query at different times bumps a counter rather than piling up rows).

The `/history` page lists those rows ordered by `last_run_ns` desc. Click any entry to rehydrate the URL and re-run against its original time window.

The `history_hash` is also threaded through trace links so the trace-view's "filter by" flow can recover the exact originating query without putting it all on the URL.

## URL-driven state

A few things to know:

- **Time range is always absolute on the wire.** The UI's relative picker (`Last 1h`) resolves to ISO timestamps before sending. That means a shared link points at a fixed window, not a sliding one.
- **Group-by, aggregations, filters, granularity** all serialise. A pasted URL reproduces the exact query.
- **Dataset is a URL parameter**, not state in the page. Bookmark `/events?dataset=metrics` if you want metrics by default.

## Sidebar

Two entries — explore (`/events`) and history (`/history`) — plus a footer that shows the OTLP endpoint waggle is currently listening on. The footer reflects `--ingest-addr` overrides, so you don't have to remember which port you flipped.
