# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Keep it brief!

## [0.19.0] - 2026-12-10

- `get` now recognizes AI spans by their attributes as well as their names. OpenTelemetry GenAI spans (`chat <model>`, `invoke_agent <name>`, `execute_tool <tool>`), PydanticAI runs, Pi/Langfuse observations (`pi.durable.*`), OpenInference spans and `model.*` transcript logs are kept.
- A trace with no AI spans, such as a plain HTTP request, is now kept whole with a stderr note instead of being saved as `[]`.
- New `self update` command installs the latest logfire-trace release from `svilupp/go-utils-depot` over the running binary, using `eget`. The new binary is checked with `--version` before and after the swap; on any failure the current binary is kept or restored, and the error says whether it changed. Prints a JSON result (`status`: `updated`, `up_to_date`, or `newer_than_release`), or a summary with `--human`. Needs no config or credentials.

## [0.18.1] - 2026-11-28

- Start linked Firestore transcripts from the newest matching segment. Report ambiguous matches, cycles, and chains that exceed the limit.
- Fetch all available spans for each linked trace, within the query limit and requested span scope. Report truncated lookups while keeping the primary chat capture.
- Redact sensitive fields in replay receipts and protect source captures and recipes from output-path collisions.

## [0.18.0] - 2026-10-30

- Added opt-in Logfire v2 queries, with safer credential diagnostics and health checks.
- Fixed the false `init` warning for v2 tokens, deep links, single-span replay, and chat tool-call history.
- Prevented chat replay inspection flags from triggering provider execution or silently selecting the wrong recipe.

## 0.17.2 - 2026-10-23

- Document region-aware trace, span, and conversation deep links using generic identifiers in CLI help and the usage skill.

## [0.17.1] - 2026-09-27

### Fixed

- Resolved lint failures in CLI output handling and test cleanup.

## [0.17.0] - 2026-08-31

### Changed
- `get` now emits JSON by default, always saves the fetched capture under
  `./logs/` (or `output_dir`), and reports the exact path on stderr. Use
  `--human` for terminal summaries/trees; `--output` and `--output-dir` choose
  where the reusable JSON is stored. `--stdout` remains a deprecated alias
  and no longer disables saving.
- Live replay attempts now save one receipt per provider attempt under
  `./logs/replay/` (or `replay_output_dir`). Replay `--output-dir` and
  `LFT_OUTPUT_DIR` override that location. Inspection and dry-run remain
  side-effect free.
- `query`, `profiles`, replay candidate/turn/inspection reports, and dry-runs
  now emit JSON by default; use `--human` for width-aware terminal output.
- Removed Quarto/HTML report generation. Use saved JSON with jq, replay
  inspection, or `logfire-viewer`.

### Breaking
- Scripts that expected `get --stdout` to avoid filesystem writes must use a
  local cleanup directory or redirect the saved path via `--output-dir`.
- `--html` and `--open` are removed; export a human view with
  `--human > report.txt` or open the JSON in `logfire-viewer`.
- Replay receipts are now written automatically; set `replay_output_dir`,
  replay `--output-dir`, or `LFT_OUTPUT_DIR` when the default `logs/replay/`
  location is unsuitable.

## [0.16.2] - 2026-08-21

### Fixed
- Replay no longer sends AI-SDK `reasoning` content parts verbatim to Anthropic, which caused HTTP 400 (`Input tag 'reasoning'...`). Signed reasoning parts (with an Anthropic provider signature) become `thinking` blocks; unsigned ones are stripped. Google gets the same stripping. Messages left with no content after stripping are omitted entirely, for Anthropic, Google, and OpenAI.

## [0.16.1] - 2026-07-25
Docs-only release, no behavior changes.
- Fixed stale docs: `--since` (now `min_timestamp`, no SQL rewriting), `--dry-run --json | jq`, trace-ID shortcut accepts flags; deprecated flags consolidated into one README appendix.
- `query --help`: added a tool-call counting SQL recipe; clarified replay flag help (`--temperature`/`--max-output-tokens`, `--output` vs `--output-dir`, `--format`, replay `-p` ≠ `--profile`).
- Skill docs synced (receipt v2, removed nonexistent `lft fetch`) and extended with an "Aggregate trace analysis: common pitfalls" section.

## [0.16.0] - 2026-07-12
- Adds safe provider-neutral replay bundles and provider-aware Gemini schema normalization before inference.
- Receipt v2 writes one redacted, hashed, timeout-aware record per attempt; provider failures now exit non-zero.
- Multi-span replay requires a stable span ID, while preflight clearly reports transformations, blockers, and billing state.

## [0.15.0] - 2026-07-08

### Added
- `profiles` command (alias `config`): lists all configured profiles with description, token status (✓/✗ + source, e.g. `env:VAR unset`), region/org/project, and default marker; `--json` for scripting. Profiles support a new `description:` field in config.yaml
- Help now documents the `$LOGFIRE_READ_TOKEN` / `$LOGFIRE_TOKEN` env fallback on `--profile`; pasting a bare chat ID suggests `get -c`

### Fixed
- One profile with an unset `${VAR}` token no longer fails loading the entire config; the error surfaces only when that profile is actually used
- Replaying a guardrail/classifier span no longer pulls in unrelated tool definitions from other spans in the trace, which could cause native Google replays to fail with a 400 error or cause weaker models to call an unrelated tool instead of producing the expected classification.
- Tool schemas replayed against Google's native API now have unsupported JSON-Schema keywords (additionalProperties, exclusiveMinimum, etc.) stripped recursively, including nested schemas, preventing spurious 400 errors.

## [0.14.0] - 2026-06-29

### Added
- `replay` now supports Python / PydanticAI traces, auto-detected alongside Vercel AI-SDK traces; use `--format pydantic-ai` (or `--format ai-sdk`) to force a specific adapter
- Tool-call roundtrips, multi-turn truncation, and sampling overrides (e.g. `--temperature`) work on the PydanticAI replay path

## [0.13.0] - 2026-06-27

### Added
- OpenRouter is now a replay provider: `replay --provider openrouter` (or any `openrouter/…` model, which self-routes) sends recorded conversations through OpenRouter's OpenAI-compatible API; authenticate with `OPENROUTER_API_KEY`
- `--provider NAME` forces provider routing verbatim (`anthropic|google|openai|openrouter`), skipping model-prefix inference
- OpenRouter Fusion replay: `--fusion` routes through `openrouter/fusion` (a panel answers, a judge synthesizes); `--fusion-panel a,b,c`, `--fusion-judge MODEL`, and `--fusion-max-tokens INT` configure a custom panel. Fusion is billable and fans out to N panel + 1 judge calls per sample — an unsilenceable cost warning prints before sending (even under `--dry-run`), and panel/judge reject `openrouter/fusion` as a recursion guard

## [0.12.1] - 2026-06-05

### Added
- `--version` / `-v` now prints the version (commit + build time); config loading still prefers `~/.config/logfire-trace/config.yaml` but falls back to the legacy `config.yml` when the canonical file is absent

## [0.12.0] - 2026-06-05

### Added
- `get -c` falls back through an optional `firestore.lookup_chats_collection`: a chat ID missing from the primary collection is resolved via the lookup collection's `conversationId`, then re-queried against the primary (empty config value = disabled)
- Enable it by adding `lookup_chats_collection: <collection-name>` under the `firestore:` block in `~/.config/logfire-trace/config.yaml` (or answer the "Lookup chats collection" prompt in `lft init`); leave it empty/absent to disable

## [0.11.0] - 2026-05-15

### Changed
- `/v1/query` requests now send `json_rows=true` and parse the row-oriented response directly, per Logfire's request to stop sending wide column-format queries that hammered their infrastructure
- All trace/chat/conversation lookups send `min_timestamp` so Logfire can prune partitions instead of scanning history; default lookback is 30 days, override with `--since`

### Added
- `get` command grew `--since` / `-S` (default `30d`, e.g. `--since 90d`)
- `query --sample` previews the result shape at 50 rows with a `[sample mode]` banner — recommended first step for agents on unfamiliar queries
- `query` prints a stderr tip when SQL has no top-level `LIMIT` and `--sample` is not set

## [0.10.1] - 2026-05-06

### Fixed
- `get -c <conversation-id>` now resolves chats whose Firestore documents store the canonical `conversationId` field (the legacy-only lookup could miss documents using the canonical field)

### Added
- `FindChat` falls back to the legacy `layercodeConversationId` field after trying canonical `conversationId`, so older documents written before the rename remain reachable
- Replay chat-document JSON detector accepts both `conversationId` and `layercodeConversationId`

### Changed
- Renamed `ChatDocument.LayercodeConversationID` → `ConversationID` (firestore tag `conversationId`); legacy field exposed as `LegacyConversationID` and surfaced via `ChatDocument.Conversation()` which prefers canonical
- Saved chat JSON now writes `conversationId` instead of `layercodeConversationId`

## [0.10.0] - 2026-05-03

### Added
- Chat replay support: pass a Firestore chat ID or a chat JSON fixture directly to `replay`
- `--recipe <trace_id|path>` supplies model, tools, and generation settings from a sibling trace; auto-discovered from chat fixture `metadata.trace.primary_trace_id` when omitted
- Source auto-detection across trace ID, chat ID, trace JSON, and chat JSON inputs (`replay/detect.go`)
- New flags: `--system-file`, `--temperature`, `--reasoning-effort` (`low|medium|high`), `--max-output-tokens`, `--skip-tools`
- `--dry-run` and `--dry-run --json` print the resolved `ReplayConfig` with per-field provenance
- Strict-tools validation: chats with tool calls but no tool definitions error out with the called tool names and remediation hints (`--recipe`, `--tools-file`, `--skip-tools`)
- Replay receipts: `--output-dir <DIR>` (env `LFT_OUTPUT_DIR`) writes one `lft.replay.receipt/v1` JSON per invocation (atomic, append-only)
- `--run-id <STRING>` stamps an optional grouping tag on receipts

### Changed
- `--model-override` renamed to `--model`; the old name remains as a hidden alias and emits a stderr warning. Setting both flags is a hard error.
- `--skip-tools` always emits a permanent stderr warning before each replay reminding that fidelity is degraded.
- Trace replays now actually apply `--temperature`, `--system-file`, `--max-output-tokens`, and `--reasoning-effort` to the provider request (previously read but dropped); `runReplay` rejects unexpected extra positional args with a clear error pointing at the `--flag=value` form
- `--output` and `--output-dir` reject mismatched path shapes (`.json` vs trailing slash) with corrective error messages that name the other flag

### Breaking
- Trace-replay `--dry-run` now prints a resolved-config provenance summary instead of a full `ReplayOutput` JSON. Use `--dry-run --json` to get structured output for tooling.

## [0.9.0] - 2026-03-27

### Added
- Turn-safe replay selectors and planning around `system`, `turn:N.user`, `turn:N.tool:M`, and `turn:N.response`
- Non-structural `--rewrite` plus sequential `--forward-from/--through` replay for contaminated multi-turn traces
- Replay turn normalization that handles assistant preludes and richer turn inspection metadata

### Changed
- `--turns`, `--inspect`, README, bundled replay skills, and CLI help now teach the canonical `turn:*` workflow first
- `--turns` now unwraps common `<user_input>` wrappers, marks synthetic server-update turns, and points system rewrites at the first real shopper turn
- `--inspect` now normalizes compatibility aliases like `msg:N` back to canonical `turn:*` labels

### Fixed
- `--no-thinking` now fails early for OpenAI `gpt-5.4` / `gpt-5.2` replays that still carry tool definitions
- Forward replay now skips response-less middle turns, preserves open-ended `--through` boundaries, and rejects `--count` even in `--dry-run`

## [0.8.0] - 2026-03-11

### Added
- Explicit replay intent flags: `--regenerate`, `--respond-to`, and `--replace`
- Replay span discovery with `--list-replay-spans` and explicit `--span <index|span_id>`
- Machine-readable `inspection` output plus human-readable `--inspect`
- Chat-first and conversation-first replay entry points: `--chat` and `--conversation`
- Actionable `--turns` output with canonical command suggestions
- Fixture-backed replay planner tests and query regression tests for multiline `--since` examples

### Changed
- Replay now plans and validates requests before any provider call; non-replayable plans fail fast with warnings and suggestions
- Default replay span selection now prefers non-guardrail spans, richer conversations, and spans with tools/xrefs
- `README`, replay skill docs, and CLI help now lead with `logfire-trace` and the shortest safe replay workflow
- `query --since` now uses a top-level SQL scanner instead of naive string matching

## [0.7.0] - 2026-03-10

### Added
- `--tools-file` flag for replay: override tool definitions from JSON (accepts Anthropic, Gemini, OpenAI payload shapes)
- `source` object in replay output with trace/span reference and recovered `chat_id`/`conversation_id`
- `tool_calls` array in replay response when model requests tool use (name, id, input)
- Conversation ID lookup now checks `conversation.id` and `ai.telemetry.metadata.conversationId` (not just Layercode key)
- `get` auto-recovers chat ID from conversation ID via Logfire query when trace lacks `chat.id`
- Actionable error when replaying a Firestore chat document instead of a trace file

### Changed
- Replay internals refactored: extracted `prepareReplay`, `buildSourceRef`, `executeCompletions`
- xref extraction prefers higher-priority keys across all spans before falling back
- Output renderers suppress unchecked `fmt.Fprint`/`color.Fprintf` return values
- Provider tool conversion accepts `parameters` key alongside `input_schema`/`inputSchema`
- Tests use `t.Setenv` instead of manual `os.Setenv`/`os.Unsetenv`

## [0.6.0] - 2026-03-08

### Changed
- Firestore integration is now fully config-driven and disabled by default
- `init` flow prompts for Firestore settings (GCP project, database, collections)
- Removed all hardcoded GCP project IDs, database names, and internal URLs

### Removed
- Hardcoded 1Password link and default Logfire project URL from init flow
- `.env.test` and `logs/` removed from tracking
