# CLI output contract

`logfire-trace` emits one JSON value on stdout for data commands by default.
Diagnostics, save confirmations, linked-fetch notes, and replay receipt paths
go to stderr. Pass `--human` for terminal-oriented output; `--width COLUMNS`
controls width-sensitive views and never changes the JSON or saved artifact.

## Fetch and query

- `get TRACE_ID` emits the selected span array. `--all` controls whether the
  saved and emitted trace includes non-AI spans. If none match the AI
  filter, `get` keeps the whole trace and prints a note to stderr.
- `get --chat`, `get --user`, and `get -c` emit the existing resolved chat
  object.
- `query SQL` emits an array of row objects. `query --human` renders a stable,
  width-aware table with sorted columns.
- `profiles` and `config` emit the existing profile document. Use
  `profiles --human` for the terminal table.

Successful fetches always save JSON. The path is printed as an absolute
`Saved: ...` line on stderr. Choose a destination with `--output FILE`, then
`--output-dir DIR`, then config `output_dir`; the fallback is `./logs/` under
the current working directory. Linked captures use the same directory.

For a chat with linked traces, the CLI saves a separate sibling file for each
trace. The primary chat is saved before linked lookups begin. A linked lookup
that exceeds 10,000 spans reports the limit on stderr and keeps the chat
capture.

### Query route compatibility

`query_route` selects `v1` or `v2` per profile; omission selects v1.
`LOGFIRE_QUERY_ROUTE` applies to environment fallback only. Token prefixes do
not select a route. V1 uses GET with a `columns`/`rows` envelope. V2 uses POST
with a `schema`/`data` envelope. Both return the same row-oriented CLI output.
Empty arrays succeed; missing, null, malformed, or wrong-route envelopes fail.

V1 permits an omitted minimum timestamp. V2 rejects an unbounded query before
sending it. Nonzero bounds use RFC3339 UTC at whole-second precision. `get`,
`query`, and remote replay use a 30-day default. `init` and `check` validate a
bounded scalar result. Requests do not fall back to another route.

API diagnostics omit credentials, SQL, request URLs, and raw server bodies.
Saved capture formats, replay reports, receipt schemas, and viewer inputs stay
the same. See [query route configuration](../README.md#query-api-route).

## Replay reports

- A live replay emits the existing aggregate `ReplayOutput` object. Its
  per-attempt receipts are written independently.
- `--list-replay-spans` emits an array of `ReplaySpanSummary` objects for a
  trace source. Each row includes stable `span_id`/`trace_id` values and selection
  metadata. Chat-file invocations with `--list-replay-spans`, `--span`, or
  `--format` exit with a usage error before provider setup. Run span discovery
  on the recipe trace instead.
- `--inspect` emits an `Inspection` object.
- `--turns` emits an object containing `source`, `selected_span`, `candidates`,
  `turn_graph`, and `suggestions`.
- `--dry-run` emits the existing provenance object with `preflight`, `source`,
  `config`, and `would_call` sections, plus `inspection`, the effective
  `request`, and `steps` for a forward replay plan.

For replay reports, `--output FILE` saves the same JSON document while stdout
continues to emit JSON (or the `--human` rendering). Receipt `--output-dir`
settings do not create directories during inspection or dry-run.

Use `--human` with these modes for readable reports; `--width COLUMNS` and
`--no-color` control terminal rendering only. Width resolves from the explicit
flag, terminal size, `COLUMNS`, then a 100-column fallback. Inspection, turns,
candidate discovery, and dry-run do not call a provider or create receipts.

Live receipt paths use `--output-dir`, then `LFT_OUTPUT_DIR`, then config
`replay_output_dir`, and finally `./logs/replay/`. Receipt files keep the
`lft.replay.receipt/v2` schema and are written once per provider attempt,
including failures and timeouts.

Replay receipts redact sensitive fields. Choose aggregate `--output` paths
separate from the input capture and recipe files.

## Save once, analyze repeatedly

Prefer an explicit output flag for an investigation:

```bash
logfire-trace get "$TRACE_ID" --all --output-dir logs/investigation/ > /dev/null
logfire-trace replay "logs/investigation/trace_${TRACE_ID}.json" --inspect | jq '{replayable, selected_span}'
```

Reuse the local path for inspection, replay, and `logfire-viewer`; passing the
remote ID again downloads a new snapshot.
