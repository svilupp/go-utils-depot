# learnlog

Learnlog records issues, proposals, and decisions from completed Codex and Claude sessions in local SQLite. Issues describe problems worth tracking. Proposals track changes, practices to repeat, and diagnostics. A proposal can stand alone or link to related issues.

## Install

```sh
mkdir -p ~/.local/bin
eget svilupp/go-utils-depot --tag 'learnlog/' --to ~/.local/bin
learnlog --version
learnlog --help
learnlog reflect sweep --dry-run --limit 5
learnlog init
```

Put the install directory on `PATH`. Releases cover macOS, Linux, and Windows. Update an installed binary with `learnlog self update`, which needs `eget` on `PATH`.

`learnlog doctor` shows the selected database. Use `--db PATH` or `LEARNLOG_DB` to select a different database. On a fresh install, the preview uses a temporary in-memory ledger. To upgrade a recognized older ledger, run `learnlog --db PATH init --dry-run`, then `learnlog --db PATH init`.

Version 0.2.0 uses ledger format 7 for decision history. Upgrading preserves records, links, and reflection coverage. Use a format 7 binary after upgrading. [Migration and transfer](docs/SKILL.md#queries-transfer-and-migration)

## Review and track work

```sh
learnlog issues list --repo github.com/example/labs --label verification
learnlog proposals list --group verification --kind practice --status backlog
learnlog issues show "$ISSUE_ID" | jq -e '
  if .ok then .result | {title, source, evidence}
  else error([.code, .error, .hint // empty] | join("\n")) end'
learnlog proposals show "$PROPOSAL_ID"
learnlog proposals update "$PROPOSAL_ID" --status done --note 'Added the fallback-font check to first-draft review. PR 123.'
```

Use IDs from the list results. `learnlog issues create --example` prints an issue input. `learnlog proposals create --example` prints a grouped standalone proposal input. For flags and examples, see `learnlog help proposals create` and `learnlog help proposals list`.

Review the proposal's evidence and any linked issues. Check the current workflow before marking a proposal `in_progress`. Link related issues to one proposal when the same change addresses them. [Review an inbox](docs/SKILL.md#review-an-inbox)

JSON is the default. Read `.result` on success and `.code`, `.error`, and `.hint` on failure. Use `--human` for terminal tables with full record IDs. `--version` prints the build ID. `learnlog sql` runs read-only queries. `learnlog export` and `learnlog import` transfer issues, proposals, decisions, and coverage between databases.

## Record a decision

```sh
learnlog decisions record --example
learnlog decisions record --idempotency-key job-123-check --input decision.json
learnlog decisions list --repo github.com/example/shop --human
```

Record a verified discretionary improvement as `autofix` or a verified user-directed change as `apply`. Use `dismiss` and `reopen` for an explicit decision about one issue or proposal. Keep the original input and the key to retry a write. [Decision commands and examples](docs/SKILL.md#decisions)

## Run a reflection

Live reflection requires the local Cloop service, access to the native harness, and the reflection skills. Start `cloop serve` in another terminal if needed.

```sh
cloop api health
agent-playbooks read --exact --metadata-only session-reflections pr-reflections
learnlog reflect sweep --dry-run --limit 5 | jq -e '
  if .ok then [.result[] | select(.state == "eligible") | .source | {provider,trace_path}]
  else error([.code, .error, .hint // empty] | join("\n")) end'
learnlog reflect session --provider "$PROVIDER" --trace "$TRACE_PATH"
```

Copy `provider` and `trace_path` from an eligible row, or run `learnlog reflect sweep --limit 3` to reflect on up to three revisions. Automatic discovery includes all ages, dated Codex sessions and archives, and Claude project sessions in plain JSONL, gzip, or Zstandard. A sweep requires 12 quiet hours by default and reports eligible revisions deferred by the execution limit. A successful full read of Session Reflections inside a source session suppresses reflection for that revision. Use the metadata-only check during setup.

Verified Codex continuations from the same chat qualify as primary. Learnlog preserves each citation’s original trace path and uses high reasoning effort for both drivers by default. Use `--mode replay --replay-driver codex` to review frozen Claude evidence with Codex. Larger reflections review complete redacted evidence in pages, then reconcile observations across the revision. Read `evidence_coverage` and `linked_evidence` for gaps before relying on a result. [Eligibility and recovery](docs/SKILL.md#reflection)

Reflection uses PR Reflections to find useful ideas, then applies the issue threshold. For example, a check that verified a draft with fallback fonts can become a standalone `verification` practice. Leave the proposal list empty when the session supports no follow-up.

Read each row's `state`, `reason`, and `outcome`. A completed row lists `created_issue_ids` and `created_proposal_ids`. `issues_found` creates one or more issues and may create proposals. `normal` and `no_change` can create standalone proposals with zero issues. `insufficient_evidence` creates zero records and names the missing evidence. Use `learnlog reflect status --attempt "$ATTEMPT_ID"` to inspect an attempt.

The CLI reference covers command inputs, recovery, and configuration. [CLI reference](docs/SKILL.md)
