---
name: using-learnlog-cli
description: Track issues, proposals, and decisions from completed Codex and Claude sessions with learnlog, review them as an inbox, and run session reflections. Use when learnlog is installed and a task needs to record, query, or reflect on session learnings.
---

# Using learnlog

```sh
eget svilupp/go-utils-depot --tag 'learnlog/' --to ~/.local/bin
learnlog --version
learnlog self update
```

Use `learnlog --help` for command groups, `learnlog --version` for the build ID, and `learnlog help issues create` for a command's inputs and examples. `learnlog doctor` shows the selected database. Set `--db PATH` or `LEARNLOG_DB` to target a different database.

## Output and errors

Ordinary commands write one JSON object to stdout. Success exits 0 with `ok: true` and `result`. Failure exits 1 with `ok: false`, `code`, and `error`. Use `hint` when present. `--human` displays full record IDs and sends errors to stderr. Help and version are plain text. `create --example` and `decisions record --example` print JSON input objects.

| Error code | Recovery |
| --- | --- |
| `invalid_arguments` | Read the command help and correct the flags or positional arguments. |
| `invalid_provider` | Use `--provider codex` or `--provider claude`. |
| `invalid_input` | Check the input path and JSON shape. Run the command with `--example` where available. |
| `ledger_missing` | Run `learnlog init` for the selected database. |
| `ledger_upgrade_required` | Review `learnlog --db PATH init --dry-run`, then run `learnlog --db PATH init`. |
| `invalid_ledger` | Use `doctor` to inspect the path and select a Learnlog ledger with `--db PATH`. |
| `not_found` | Check the database in `doctor` and copy the ID from `list`. Try `--include-deleted` when looking up deleted records. |
| `idempotency_conflict` | Reuse the original input or choose a fresh key for the new record. |
| `decision_required` | Restore a dismissed finding with `decisions record`, action `reopen`, and a reason. |
| `invalid_transition` | Check the finding with `show --include-deleted` and review its decision history. |
| `import_conflict` | Inspect the conflicting records with `import --dry-run`. |
| `self_update_failed` | The error says whether the installed binary changed. Follow the hint: install eget, fix folder permissions, or reinstall with the eget command it shows. |
| `query_failed`, `operation_failed` | Read the error and any hint. |

`learnlog self update` installs the latest release from `svilupp/go-utils-depot` over the running binary with eget. It checks the new binary with `--version` before and after the swap, keeps or restores the current binary on failure, and does not open a ledger. The result has `status` (`updated`, `up_to_date`, or `newer_than_release`), `previous_version`, `version`, and `path`. `--human` prints one summary line.

## Issues and proposals

Both `issues` and `proposals` support `create`, `list`, `show`, `update`, `delete`, and `restore`. Lists return arrays. Other commands return the affected record. Use `--include-deleted` on `list` or `show` to inspect soft-deleted records. Existing links stay queryable.

```sh
ISSUE_ID=$(learnlog issues create --input docs/examples/issue.json | jq -er '
  if .ok then .result.id
  else error([.code, .error, .hint // empty] | join("\n")) end')
learnlog proposals create --issue "$ISSUE_ID" --input docs/examples/proposal.json
learnlog issues list --repo github.com/example/labs --package apps/checkout --label verification
learnlog proposals list --issue "$ISSUE_ID" --status backlog
learnlog proposals list --group verification --kind practice --status backlog
```

Run the examples from the `learnlog/` directory in this repository. An issue requires `title`, `description`, `labels`, and `severity`. Give each issue one or more lowercase, hyphen-separated labels. The allowed severities are `low`, `medium`, and `high`. Optional fields include `repository`, `package_path`, `tool`, `source`, and `evidence`. A citation needs a positive `line` or native `item` ID and can include an `excerpt`. When citing a trace, include `source` with `provider`, `session_id`, `revision`, and `session_role`. Include `parent_session_id`, `trace_path`, `workspace`, and `end_line` when known. Evidence from a linked child carries its own optional `source`. Updates to reflected issues preserve their stored source and evidence. [Issue input](examples/issue.json) · [Proposal input](examples/proposal.json)

A proposal requires `title` and `description`. Use `group` and `kind` on new proposals. Reuse a group slug such as `verification` across related ideas. Use lowercase letters and digits, with hyphens between words. The kinds are `change` for a specific edit, `practice` for a step to repeat, and `diagnostic` for a check that answers an open question.

Use `issue_ids: []` for a standalone proposal. Link active issues with `issue_ids` or repeated `--issue` flags. Earlier linked inputs can omit group and kind. Pass JSON with `--input FILE` or stdin. Set `--idempotency-key KEY` on create to reuse the same record ID on an exact retry.

`learnlog proposals create --example` prints a grouped standalone input.

```json
{
  "issue_ids": [],
  "title": "Check the deployed build ID",
  "description": "Compare the build ID from the deployment with the ID returned by the smoke check.",
  "group": "verification",
  "kind": "practice"
}
```

Optional proposal fields include `repository`, `package_path`, `tool`, `source`, and `evidence`. Use the same source and citation fields as issues. A proposal with `source` needs at least one citation. Proposal updates preserve recorded provenance.

| List | Filters |
| --- | --- |
| `issues list` | `--label`, `--severity`, `--repo`, `--package`, `--tool`, `--provider`, `--session-role` |
| `proposals list` | `--issue`, `--status`, `--group`, `--kind`, `--repo`, `--package`, `--tool`, `--provider` |
| Both | `--include-deleted`, `--limit`, `--offset` |

Proposal scope filters use the proposal's own fields. Use `--group ungrouped` to find older linked proposals with no saved group.

Pass a JSON patch to `update` with `--input FILE` or stdin. Combine a proposal patch with `--status` or `--note` when its JSON omits the corresponding `status` or `implementation_note`. A proposal starts in `backlog`. Move it to `in_progress` when work starts. Entering `done` requires an implementation note and sets `done_at`. Reopening or editing the note preserves that timestamp. A later transition to `done` records a new completion time and note.

```sh
learnlog proposals update "$PROPOSAL_ID" --status in_progress
printf '%s\n' '{"title":"Check the deployed build ID"}' |
  learnlog proposals update "$PROPOSAL_ID" --status done \
    --note 'Checked the deployed build against the candidate in smoke.sh. PR 123.'
learnlog proposals delete "$PROPOSAL_ID"
learnlog proposals show "$PROPOSAL_ID" --include-deleted
learnlog proposals restore "$PROPOSAL_ID"
```

### Review an inbox

Start with a topic and the actions ready for review.

```sh
learnlog proposals list --group verification --status backlog
learnlog proposals show "$PROPOSAL_ID"
```

Read the proposal's evidence and any linked issues. Check the target against current code, product behavior, or guidance. Decide whether the proposed action still applies.

| Kind | What to check before taking it forward |
| --- | --- |
| `change` | The named edit addresses a supported opportunity. The proposal states what should change and how to check the result. |
| `practice` | The cited step helped. The proposed conditions for repeating it still apply. |
| `diagnostic` | The question remains open. The proposed check can answer it or narrow the cause. |

Before filing a proposal, look for an equivalent action across groups and statuses. Include `ungrouped` in the search. Compare the target, action, and check. Reuse an existing proposal when it already covers the work. Keep independent actions as separate proposals, even within one group. An idempotency key reuses the ID for an exact create retry. Checking for equivalent actions also covers differently worded inputs and records filed by other sessions.

```sh
learnlog sql "SELECT id, title, group_name, kind, status, deleted_at
              FROM proposals
              WHERE lower(title || ' ' || description) LIKE '%fallback font%'
              ORDER BY updated_at DESC LIMIT 25"
```

Use severity and counts to see where issues cluster. Several sessions can describe the same incident.

```sh
learnlog sql "SELECT repository, package_path, tool, count(*) AS issues,
                     count(*) FILTER (WHERE severity = 'high') AS high_issues,
                     count(DISTINCT provider || '/' || session_id) AS sessions
              FROM issues
              WHERE deleted_at IS NULL
              GROUP BY repository, package_path, tool
              ORDER BY high_issues DESC, sessions DESC, issues DESC" --human
```

1. Read the issue and its evidence with `issues show`. Check what was required at the time and what happened after the last retry.
2. Check the current code or guidance. Prioritize recurring failures and consequential first incidents with a remaining gap. A workaround can leave the expected workflow broken. A proposal should name the affected component and the check that would have caught the failure.
3. Use `proposals list --issue "$ISSUE_ID"` to find existing proposals. Link issues to a single proposal when the same change addresses them. Keep each source issue and check the updated link list before retiring a redundant proposal.

The `issue_ids` patch field replaces the full link list. To add an issue, merge it with the saved IDs.

```sh
saved=$(learnlog proposals show "$PROPOSAL_ID") &&
  patch=$(printf '%s\n' "$saved" | jq -e --arg related "$RELATED_ISSUE_ID" '
    select(.ok and (.result.issue_ids | type == "array"))
    | {issue_ids: (.result.issue_ids + [$related] | unique)}
  ') &&
  printf '%s\n' "$patch" | learnlog proposals update "$PROPOSAL_ID"
```

Private local links with access tokens are ordinary tool output. Credential and API-key audits belong to separate tasks. A failed authentication step can matter when it blocked expected work.

## Decisions

```sh
learnlog decisions record --example
learnlog decisions record --idempotency-key job-123-check --input decision.json
learnlog decisions list --repo github.com/example/shop --action autofix --limit 20
learnlog decisions list --proposal "$PROPOSAL_ID" --human
```

Record a verified authorized improvement with `autofix` or a verified user-directed improvement with `apply`. Both require `repository`, `target`, `change`, `reason`, and `proof`. In `proof`, include the revision or PR, the original condition, a variation, and a nearby case that should retain its behavior. Use `reason` to explain why the change was justified.

```json
{
  "action": "autofix",
  "repository": "github.com/example/shop",
  "target": "tools/check",
  "change": "Replace the obsolete setup command",
  "reason": "The stale command fails on clean clones. Both modes use the same supported setup and no new work is added.",
  "proof": "123abcd · clean and linked checkouts pass. Missing manifest still fails."
}
```

Add `proposal_id` to complete an active proposal and save the proof as its implementation note in the same transaction. A proposal already marked `done` keeps its completion timestamp. Use `supersedes` to link a correction to a prior receipt on the same subject. The earlier receipt remains in history.

```sh
jq -n --arg id "$PROPOSAL_ID" '{action:"dismiss", proposal_id:$id, reason:"The existing check already covers this case at 123abcd."}' |
  learnlog decisions record --idempotency-key review-123-dismiss
jq -n --arg id "$PROPOSAL_ID" '{action:"reopen", proposal_id:$id, reason:"The clean checkout exposes an uncovered case."}' |
  learnlog decisions record --idempotency-key review-123-reopen
```

For an issue, use `issue_id` in place of `proposal_id`. Dismissal archives the named finding and keeps its status, evidence, and links. Use `reopen` with a reason to restore a dismissed finding. Use the existing `restore` command for an ordinary deletion.

Every write takes `--idempotency-key KEY` and one JSON object from `--input FILE` or stdin. Use ASCII field names as shown in the examples. An exact retry returns the original receipt even after later decisions. On success, `.result` contains `id`, `at`, `action`, `reason`, and the applicable fields `repository`, `target`, `change`, `proof`, `proposal_id`, `issue_id`, `subject_title`, and `supersedes`. A finding receipt uses its title and known repository at the time of the decision.

`decisions list` returns a `.result` array, newest first. Combine `--repo`, `--proposal ID`, `--issue ID`, and `--action` to match receipt fields. Use `--limit` from 1 to 200, default 50, and `--offset` to page through it.

## Reflection

```sh
agent-playbooks read --exact --metadata-only session-reflections pr-reflections
learnlog reflect sweep --all-history --dry-run --limit 5 | jq -e '
  if .ok then [.result[] | select(.state == "eligible") | .source | {provider,trace_path}]
  else error([.code, .error, .hint // empty] | join("\n")) end'
learnlog reflect session --provider "$PROVIDER" --trace "$TRACE_PATH"
learnlog reflect sweep --interval 1h --limit 8
learnlog reflect status --attempt "$ATTEMPT_ID"
```

Use the metadata-only command to check skill availability. A successful full read of `session-reflections` within the source session skips that revision. New human work can open another revision.

Preview and live runs apply the same eligibility checks. A sweep selects completed primary revisions after 12 quiet hours by default. A targeted `reflect session` defaults to zero quiet time and still requires a completed, inactive primary revision. Learnlog holds sessions with unknown role or activity. It skips generated sessions, subagents, and forks. Blocked candidates leave capacity for later eligible sources.

Automatic discovery includes every age and searches dated and legacy flat Codex rollouts under `CODEX_HOME/sessions`, archived Codex rollouts under the sibling `archived_sessions` directory, and Claude project sessions under `CLAUDE_CONFIG_DIR/projects`. A custom `--codex-root` changes which sibling archive is searched. Plain `.jsonl`, gzip `.jsonl.gz`, and Zstandard `.jsonl.zst` work for automatic discovery, manifests, and direct selection. Discovery walks the native roots recursively, including nested Claude child and workflow paths. It reports inaccessible locations and symbolic directory cycles. A discovered child skip does not establish that the child contributed evidence to its parent. The physical file remains the citation path. Revisions and byte boundaries use the decoded JSONL bytes. Exact copies share coverage. A conflicting same-path family or unreadable source is visible in the reply.

To use a Codex reviewer for a Claude trace, select frozen replay and the Codex model and effort:

```sh
learnlog reflect session --provider claude --trace "$TRACE_PATH" \
  --mode replay --replay-driver codex --codex-effort high
```

The same replay options apply to sweeps. Codex receives the redacted evidence and a fresh read-only job. The source, covered turns, and citations stay tied to Claude. Auto mode may choose a native fork. Explicit fork mode requires `--replay-driver source`.

Verified Codex continuations from the same chat qualify as primary. Learnlog checks the inherited boundary, then uses frozen evidence replay for uncovered turns. When the sweep sees a quiet continuation superseding an older aborted tail, it can also select that file through its last completed boundary. Archived and compressed sources use replay. In auto mode, a verified archived-session error from a native fork also triggers replay. Learnlog preserves the physical source, logical revision digest, and original line or item coordinates.

Use `--manifest FILE` on a sweep to supply a JSON array of objects with nonempty string fields `path`, `provider`, and optional `session`. Each entry requires `codex` or `claude` as its provider. Unknown or duplicate fields make the manifest invalid. An explicit `--provider` filters the validated entries. If supplied, `session` must match the native session ID for that row to be eligible.

`reflect session` returns one result object. `reflect sweep` returns an array, one row per inspected source. A row has `source` and `state`, plus `source_key` when the trace could be identified. A live attempt can report its execution `driver` and its effective `model` and `effort` from Cloop. When applicable it includes `reason`, `outcome`, `attempt_id`, `created_issue_ids`, and `created_proposal_ids`. Read every row even when the command exits 0. A periodic sweep emits one reply per pass.

| `state` | Meaning and next step |
| --- | --- |
| `eligible` | The source passed preview checks. Use its provider and trace path to reflect on that session. |
| `skipped` | Read `reason`. `already_reflected` carries the saved outcome and empty created ID arrays. `no_conversation` identifies a Claude trace with a session ID and only known setup records. |
| `completed` | Read the outcome and follow created IDs with `issues show` and `proposals show`. |
| `failed` | Inspect the attempt, correct the confirmed failure, and use `--retry-failed` to retry. |
| `unresolved` | Read the missing evidence or resource detail. When an attempt exists, inspect it and the same Cloop service before repeating the selection. |

| Skip reason | Meaning and next step |
| --- | --- |
| `terminal_boundary_unconfirmed` | The primary trace is held. In a preview, read `boundary.signal`. |
| `continuation_unverified` | Learnlog could not verify the continuation's base or native turns. Check that the original trace is available under the Codex root. |
| `continuation_requires_replay` | The verified continuation or completed earlier prefix was selected with `--mode fork`. Run with `--mode replay` or the default mode. |
| `turns_already_reflected` | Coverage already contains the selected native turns. The row carries empty created ID arrays and omits the prior outcome and revision. |
| `turn_coverage_changed` | Turn coverage changed during the attempt. Repeat selection to pick up remaining turns. |
| `sweep_limit` | The source qualified and was deferred by the job limit. Increase `--limit` or target the listed source. |
| `turn_evidence_limited` | At least one selected turn lacked supporting evidence. Inspect the trace and its completed boundary. |
| `evidence_resource_limit` | The evidence or page plan reached a configured bound. Check `evidence_coverage.first_missing`, increase `--max-evidence-bytes` or `--max-evidence-pages`, and preview again. |
| `linked_evidence_incomplete` | Some proven child evidence could not be included. The linked counts and first missing coordinates identify the gap when available. |
| `native_source_requires_replay` / `paged_evidence_requires_replay` | Use the default mode or `--mode replay` for this source. |

A verified continuation reports `continuation: true`. A completed earlier prefix selected through a verified successor reports `recovered_prefix: true`. Optional `human_turns` lists each selected native turn's `id` and input `digest`. The optional `linked_evidence` object reports counts for linked workers, included workers, and cases where evidence was unavailable, limited, or partial. `link_limit_reached` indicates that the child link list reached its cap.

`evidence_coverage` reports planned and verified pages, native events, spans, and their serialized JSON array bytes. A native event counts as verified after all its spans validate. Preview plans show zero verified coverage for new attempts. `first_missing` locates the next unverified or unavailable event or span, including the parent line for linked evidence when known. `adjudicated` records validation of the whole-revision result. A large individual event can have several spans, each with its original line and item. A cited span retains its complete redacted text and byte offsets within the redacted event.

| `outcome` | Meaning |
| --- | --- |
| `issues_found` | At least one issue has supporting evidence. Proposals are optional. |
| `normal` | Routine work, an expected guard, or a new request. Zero issues. Standalone proposals are optional. |
| `no_change` | The session or an existing control resolved the friction, with no lasting consequence or remaining gap. Zero issues. Standalone proposals are optional. |
| `insufficient_evidence` | The evidence could not support a conclusion. Both created ID arrays are empty. An improved packet can justify another attempt. |

A completed row can report proposal IDs with an empty issue ID array. Inspect both arrays regardless of the outcome. Coverage applies across retries and trigger changes. If the terminal line advances without new human work, `covered_revision` identifies the earlier verified prefix.

For recovery, run `learnlog reflect status --attempt "$ATTEMPT_ID"` and query the original Cloop service using the `cloop_id` displayed in the attempt history. A paged reflection has one parent attempt ID and several recorded Cloop IDs. An `in_flight` reason identifies an active lease. For `related_attempt_pending`, inspect the returned attempt ID and resolve the earlier attempt first. This includes a later terminal revision whose native trace cannot establish a distinct human turn.

For `recover_attempt`, repeat the original selection with the same database, runs directory, and service URL. Learnlog uses the saved evidence and settings when available. A pending job retains its saved execution driver even when the replay flag changes. Older packets without a driver use their source provider. Accepted page jobs are observed under their assigned IDs, and verified stage receipts are reused. Every supplied page citation needs an explicit disposition. The worker checks exact decoded prefixes before launching new stages and before filing. Issues, proposals, and coverage are committed together after final adjudication. A preflight resource limit without an attempt ID can be retried with increased limits. If a limit was reached after dispatch, reconcile the recorded jobs before releasing the attempt and retrying with new settings. For `recovery_packet_changed` on an older attempt without a saved packet, restore the original settings and evidence before recovering. An attempt with uncertain launch or completion stays unresolved if observation fails, including a missing Cloop job, HTTP 401, or an unusable cached receipt.

When you establish that there is no recoverable result, release an unresolved attempt or an expired running lease with `learnlog reflect status --attempt "$ATTEMPT_ID" --release --reason "$EVIDENCE"`. Use `--retry-failed` to launch a new attempt after release.

A sweep uses spare capacity to recover attempts. When `recovery_deferred` appears, fresh work filled the sweep limit. Target the original session to recover the held attempt.

### Boundary signals

The optional `boundary` field appears in JSON output from `reflect session --dry-run` and `reflect sweep --dry-run` only for primary rows held with `terminal_boundary_unconfirmed` and is omitted for recovered prefixes and in `--human` output. `boundary.latest_human_line` is the latest human input recognized in the decoded trace, including an unfinished follow-up. Compare it with `source.end_line`, the last confirmed completion. Both lines are 1-based and appear when known.

| `boundary.signal` | Meaning |
| --- | --- |
| `active_hook` | The hook marks the session active and is at least as recent as the trace activity. This signal takes precedence. |
| `codex_turn_completion` | Learnlog needs a valid `task_complete`, `turn_complete`, or `turn_completed` event for the matching turn. |
| `claude_assistant_completion` | Learnlog needs a final assistant response with nonempty text and `end_turn` or `stop_sequence`. |

### Native hooks and configuration

Pipe hook JSON to `learnlog reflect capture --provider codex` or use `--provider claude`. The payload needs `session_id`, `cwd`, and `hook_event_name`. Include `transcript_path` when available. `UserPromptSubmit` marks the session active. `Stop` and `SessionEnd` mark it idle. Hooks and sweeps should use the same database. Capture preserves the historical Git checkout even if another repository later occupies the same path. Native trace repository metadata takes precedence over a conflicting capture.

| Setting | Effect |
| --- | --- |
| `--db`, `LEARNLOG_DB` | Select SQLite. The order is explicit flag, environment variable, then `learnlog/ledger.sqlite` under the OS user config directory. |
| `CODEX_HOME`, `CLAUDE_CONFIG_DIR` | Select native harness data directories. `--codex-root` and `--claude-root` override discovery. |
| `CLOOP_API_URL`, `CLOOP_API_TOKEN` | Connect to Cloop for live reflection. The default URL is `http://127.0.0.1:38741`. `--cloop-url` overrides the URL. |
| `--skill`, `--pr-skill` | Choose local files for Session Reflections and PR Reflections. |
| `--cooldown`, `--since`, `--all-history`, `--native-start-floor`, `--limit`, `--parallel` | Sweeps default to 12 quiet hours, all ages, ten selections, and two concurrent revisions. A positive `--since` filters by file modification age. Use `--native-start-floor RFC3339` to exclude sessions started before the supplied native time. Unknown native starts stay visible as unresolved. `--all-history` explicitly selects all ages. Set `--limit 0` to admit every eligible revision. |
| `--replay-driver` | Choose `source` (default) or `codex` for frozen replay. Native forks use their source provider. |
| `--codex-model`, `--claude-model` | Choose the model for each driver. Check `learnlog reflect sweep --help` for the defaults. |
| `--codex-effort`, `--claude-effort` | Both default to `high`. Codex accepts `low`, `medium`, `high`, `xhigh`, and `max`. Claude accepts `low`, `medium`, `high`, and `max`. |
| `--evidence-bytes`, `--job-timeout` | Defaults are 36 KiB of encoded evidence per request and 15 minutes of observation per Cloop job. The request limit leaves at most 48 KiB for one evidence page. A job may continue after observation times out. |
| `--max-evidence-bytes`, `--max-evidence-pages` | Defaults are 8 MiB of serialized evidence per revision and 256 evidence pages. Supported maxima are 48 MiB and 1,024 pages. Raise them for larger revisions or lower per-page bytes to distribute dense findings across more pages. |
| `--host-alias alias=hostname` | Canonicalize an SSH alias for repository identity. Repeat for multiple aliases. |

Claude Workflow evidence is linked through the native task completion and its journal. Learnlog keeps the child's own trace and item coordinates. A launched Workflow with missing completion receipts, an unverified child, or an unreadable journal leaves the parent unresolved as `linked_evidence_incomplete`.

For local auditing, `learnlog reflect decode --trace PATH` streams one trace's decoded bytes to stdout without opening a ledger or adding a JSON envelope. It writes diagnostics to stderr and exits nonzero on read, decompression, or size failure. A failing stream can contain earlier bytes. Use a private destination and check the exit status before relying on its content. The native reader limits each source to 512 MiB of logical data, each JSONL record to 32 MiB, and each trace to 500,000 records. Linked child and reduction work also have explicit bounds. A revision that cannot complete under these bounds stays uncovered.

## Queries, transfer, and migration

```sh
learnlog sql "SELECT repository, package_path, count(*) AS issues
              FROM issues WHERE deleted_at IS NULL GROUP BY 1, 2 ORDER BY 3 DESC"
learnlog sql "SELECT id, group_name, kind, provider, session_id, revision
              FROM proposals WHERE status = 'backlog' AND deleted_at IS NULL
                AND group_name = 'verification'"
learnlog export > learnlog.json
learnlog --db peer.sqlite init
learnlog --db peer.sqlite import --dry-run --input learnlog.json
learnlog --db peer.sqlite import --input learnlog.json
```

Query `issues`, `proposals`, `issue_proposals`, `issue_labels`, `issue_evidence`, `proposal_evidence`, or `decisions`. The `proposals` view exposes `group_name`, `kind`, `repository`, `package_path`, `tool`, `source`, and `evidence`. It also exposes `provider`, `session_id`, `revision`, and `session_role`. Older linked proposals may omit `group` and `kind` in JSON. SQL and list filters use `ungrouped` and `change` for those records.

Join `proposal_evidence.proposal_id` to `proposals.id` for one row per citation. Its `source` is the child source when present and the proposal source otherwise.

`sql` runs one read-only SQLite statement. Pass it as an argument, a file, or stdin. JSON returns ordered `columns` and `rows`. Use `--format jsonl` for large results. It streams a `columns` record followed by `row` records. Check the exit status before using the stream because a query can fail after returning rows.

Format 7 exports include issues, proposals with group and provenance, deletion timestamps, terminal coverage with any native turn proofs, and a `decisions` array with retry keys. Historical decisions from format 1 and 2 are carried in `legacy_decisions` when present. Import also reads formats 1 through 6. Pipe the JSON export to `import` or use `--input FILE`. Transfer accepts exports larger than 64 MiB. Import validates record links, work IDs, native turn proofs, and decisions. Equivalent receipts and coverage merge. Conflicting IDs, retry keys, corrections, dismissal histories, and coverage report conflicts.

Check `.result.conflicts` on a dry run. Live import rejects unresolved conflicts atomically. Use `--replace ID` to accept an incoming issue or proposal. Reflected source and evidence stay attached. To import an active copy of a dismissed finding, include the receipt that reopens it. Restore an ordinarily deleted record before importing an active copy.

A proposal with a completion receipt keeps a completion date and implementation note through replacement. Later edits and status changes can still transfer. Changes recorded during an active dismissal conflict on import. Decision receipts remain immutable through replacement.

Format 7 identifies Learnlog ledgers with a SQLite application ID and schema check. List, show, SQL, and dry-run commands open existing ledgers read-only. An absent ledger gives preview and record-list commands an empty in-memory view. SQL reports `ledger_missing` when the ledger is absent.

To upgrade a recognized older ledger, including format 6, run both commands against its explicit path. Migration preserves record IDs, timestamps, source, links, and coverage. Unresolved legacy history can block migration. Use a format 7 binary to read and write an upgraded ledger.

```sh
learnlog --db PATH init --dry-run
learnlog --db PATH init
```
