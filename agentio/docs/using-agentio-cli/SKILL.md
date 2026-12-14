---
name: using-agentio-cli
description: Run commands through agentio in one call. Use `agentio check` for tests, linters, type checks and builds (silent on success, output on failure) and `agentio run --key --max-wait` for long jobs such as CI watches, deploys and Docker builds, polling with bounded `wait`/`watch`. Also inspects bounded logs and immutable file captures and recovers store capacity. Use when agentio is installed and a task runs checks, long-running jobs or needs bounded artifact navigation. Native agent tasks require the host's own wait facility.
---

# Using agentio

```sh
mkdir -p ~/.local/bin
eget svilupp/go-utils-depot --tag 'agentio/' --to ~/.local/bin
agentio --version
```

Put the install directory on `PATH`. Agentio runs on macOS and Linux.

Before using v0.4.0 with existing jobs, finish them and export any receipts or logs you need. When v0.4.0 opens an older store, it deletes that store and starts fresh. The old job refs stop working. To preserve the old store, set `AGENTIO_STATE_DIR` and `AGENTIO_REGISTRY_DIR` to fresh directories before using v0.4.0. Update JSON consumers for protocol `v:2`.

Agentio 0.4.0 uses JSON protocol `v:2`. See the [specification](references/SPEC.md)
and [glossary](references/GLOSSARY.md) for the CLI contract. Check the installed
binary with `command -v agentio` and `agentio --version`.

## Two kinds of work

**One call starts a job and returns its result.** `run` and `check` wait up to
`--max-wait` (default 30s, or `AGENTIO_MAX_WAIT`) and return as soon as the job
finishes. Never launch and then call `wait` in a separate step.

| | Checks | Long jobs |
|---|---|---|
| Examples | tests, linters, type checks, builds, smoke checks | CI watches, deploys, Docker builds, migrations, full suites |
| Command | `agentio check -- CMD` | `agentio run --key K --max-wait D -- CMD` |
| On success | `state` and `ref` only, about 62 B | output shown when it fits |
| On failure | complete output if it fits, else line-aligned tails | same |
| Still running | exit 3; `wait REF --max-wait D` (stays quiet) | exit 3; poll with `wait` or `watch --logs` |

### Checks: silent when they pass

```sh
agentio check -- make test
# {"ref":"aio:k3fqx2ma:j7q2mzxkra4cd","state":"succeeded","v":2}   exit 0
agentio check -- sh -c 'npm run lint && npm run typecheck'
# {"child_exit":1,"excerpt":{"data":"src/a.ts:3:7 error …","stream":"output"},…}   exit 1
```

`check` is `run --quiet-success`. A pass costs one short line whatever the
command printed; read the log only if you need it (`agentio read "$REF/output"`).
A failure includes its output: complete when it fits the 4 KiB budget, otherwise
its end from a line boundary plus a `follow_up.argv` read for the rest. The job
stores its quiet mode: a later `wait REF` is quiet on success too; add `--show`
to see the output. Run several checks in one `check` with `sh -c '… && …'` when one result
suffices; that is cheaper than one agentio call per tool.

### Long jobs: one bounded call, then poll

```sh
agentio run --key deploy-42 --max-wait 100s -- ./scripts/deploy.sh staging
# Only if it returned state:running (exit 3), in the next call; repeat while exit 3:
agentio wait "$REF" --max-wait 100s
# Or follow new output as it arrives, continuing with the returned cursor:
agentio watch "$REF" --logs --max-wait 100s
```

- Set `--max-wait` about 10 seconds below your tool-call timeout (Claude Code
  defaults to 120s, so 100s). Always pass `--max-wait` to `wait`: without it,
  wait has no limit and can outlive the tool call.
- `--key` makes the launch recoverable. If a reply is lost (for example the host
  killed the call), repeat the identical command with the same key: it reattaches
  to the original job, finished or not, instead of starting another.
- A killed or interrupted `run`, `check` or `wait` never cancels the job (only
  `run --block` does). An interrupted bounded call exits 3 with
  `state:interrupted` and the ref. A `run` interrupted before launch
  acknowledgement returns `state:unknown` with `LAUNCH_UNCONFIRMED` (exit 4) and
  the ref; observe it by ref, never rerun.
- Use `run` (not `check`) when you need output on success, such as a report. A
  keyed reattachment renders by the caller's verb: `run` shows, `check` is quiet.

### Captured output

stdout and stderr are merged by default into one stream in write order, like
shell `2>&1`: read it with `agentio read "$REF/output"`, and a failure `excerpt`
has `stream:"output"`. Add `--split` to `run` or `check` only when the streams
must stay apart: then read `"$REF/stdout"` and `"$REF/stderr"`, and a failure
has a stderr `excerpt` plus `stdout_excerpt`. Reading a stream the job did not
capture returns `STREAM_NOT_CAPTURED` naming the available one. `--split` with a
key used by a merged run returns `LAUNCH_KEY_CONFLICT`.

### Avoid wasted calls

- `run --detach` (or the old `--yield 0s`) followed by `wait`. Use `--detach`
  only when you have other work to do before collecting the result, for example
  several parallel jobs in one namespace collected with `wait --ns NAME`.
- `wait` after a reply that is already terminal (`succeeded`, `failed`).
- One `check` per tool when a single combined command would do.
- `read` of a passing check's log when the pass is all you needed.

## Replies and observation

Use `--ns` or `AGENTIO_NS` to group related jobs. The default state directory is
persistent. `--state-dir` and `AGENTIO_STATE_DIR` can select another store.
Parse the JSON even on a nonzero exit. Save returned handles and process entries
before advancing the cursor. Choose `--max-wait` windows that leave
time for startup and serialization before the host deadline. If the host yields
first, collect the original invocation's JSON with the host execution handle.
The agentio job ref comes from that JSON.

| Reply | Next action |
| --- | --- |
| Running job or observation timeout | Keep the job ref and any cursor. Continue waiting for the result or watching for stage changes. |
| `more:true` | Continue immediately with that command's returned `cursor`. It does not mean the job is still running. |
| `unchanged` | Keep the cursor. Empty output does not establish failure or completion. |
| Failed job | Inspect `child_exit`, signal, `stage`, labelled failure excerpts and artifact handles. Preserve the project's test configuration. |
| Capture or control error | Treat it separately from the process result. A child can succeed with incomplete evidence. |
| Unknown launch or outcome | Inspect the existing job by ref. Use [launch recovery](#recover-a-lost-launch-reply) if the ref is missing. |
| `GAP` | Start a new observation without `--after`; reconcile expected jobs. Missing history is not success. |

`watch REF` starts with a snapshot of job outcomes and child stages. Pass the
returned cursor with `--after` to wait for changes. Add `--logs` on the first
single-job watch for new output ranges. The cursor remembers this choice. Live output is opt-in so a noisy command does not cause repeated model turns.
The default budget is 4,096 serialized bytes, including metadata, escaping and
the cursor. `--budget` and `--budget-bytes` clamp to at least 512 bytes, or 2,048
for watch. Values above 1 MiB fail before execution. `--timeout` and `--max-wait`
are aliases on wait and watch; watch defaults to 20s, wait has no default limit.

Inspect a terminal single-job `preview` before reading more output. `kind:empty`
means the output is empty; `kind:raw` gives the complete UTF-8 output as `output`
(`stdout`/`stderr` for a split job), with an omitted stream empty. `kind:summary` is a scoped recognized result with source
byte ranges, not necessarily a complete account of the output or job success.
`sampled:true` means recognition skipped some captured bytes and can miss other
results. It is omitted when all output was fully inspected for recognition.
Absence of a preview does not mean silence. Preview and optional `follow_up.argv`
share a 1,024-byte serialized cap within the response budget. `--no-preview` on
`run`, `wait` or `watch` disables these additions, not failure excerpts or wait's
child reports. Pending, unchanged and namespace replies omit previews, as does
watch with `--logs`.
Previews do not change `more` or advance the cursor. A fresh terminal watch can
repeat a run/wait preview; an advanced watch cursor avoids repeating it.

Small output, including run-quiet status lines and tiny JSON, is returned directly.
Known text reporters supply scoped results; failure previews prefer errors over
warnings. Complete Oxlint/Ruff JSON and Vitest/Jest-compatible JSON reports can
provide counts and a first failure (`oxlint-json`, `ruff-json`, `test-json`). JSON
recognition requires the whole document within the shared 64 KiB read limit;
unknown, ambiguous or truncated reports remain explicit-read cases. Use the
child exit and capture fields for the job outcome. If a passing preview answers
the question, no further read is needed. Full retained logs remain accessible by
appending `/output` (or `/stdout`, `/stderr` for a split job) to the job ref.

Read a known path directly when more evidence is needed; use `map` when an index
is needed. Child-printed paths are not followed automatically. A quiet wrapper's
success line does not reveal its hidden output. Use `describe JOB --reports`
to find retained step artifacts.

`watch --ns NAME` starts a namespace snapshot. Continue with its returned namespace
`ref` and `cursor`. It includes outcomes, child stages and failure excerpts; raw
log streaming selects one job. Each consumer keeps its own cursor. Reusing an
older cursor can redeliver entries. An idle namespace returns immediately;
resume after new jobs launch instead of polling for launches. An ownership
warning with `unverified_truncated:true` is not a page continuation; use `jobs`
to enumerate unknown jobs. Small-budget stage replies can use
`name_omitted:true`; recover names with `describe JOB --reports`.

## Handles and recovery

Use the returned `ref` (`aio:STORE:REFERENCE`, such as
`aio:k3fqx2ma:j7q2mzxkra4cd`) for follow-up commands; replies carry no separate
job ID. Refs in the earlier 32-hex format return `INVALID_REF`. It resolves
the original store through a local registry even if `AGENTIO_STATE_DIR` changes.
An explicit `--state-dir` must match. Missing stores fail; they are never silently
recreated for a qualified handle. After moving a store, register it with
`agentio --state-dir /new/location store status`. Copying a live store to a second
path creates an identity conflict. An unreadable original identity must be
restored before a different path can replace its registration.

A store under the system temporary directories is disposable. Commands that
start fresh work can use the same `--state-dir` after cleanup. Qualified refs keep
pointing to their original store and report `STORE_UNAVAILABLE` if its ledger or
database is gone. Launch keys apply to the original store. Use a persistent store
for retry receipts or evidence that should survive temporary cleanup.
Agentio restores a missing quota marker from a valid ledger.

Agentio never upgrades a store written by an earlier build (32-hex `.store-id`
or `.agentio-store-<32hex>` generation directories). It deletes that store's
database, logs, captures, quota files and identity and starts fresh; unrelated
files in the state directory are untouched. Old jobs and refs are gone.

Bare `cap:` references still work with their original state directory. For
logs, append `/output` (or `/stdout`, `/stderr` for a split job) to the job ref.

```sh
agentio describe "$REF" --export ./job-receipt.json
agentio describe "$REF" --reports
```

Export creates a private new file. The receipt contains locator, namespace,
label, timestamps and an argv/cwd fingerprint; it omits raw argv and environment.
Stage summaries page with `--reports --after CURSOR`. They observe live state;
registered artifact captures are immutable.
The argv/cwd fingerprint does not identify source contents or result freshness.

### Recover a lost launch reply

Look in the original store and namespace. `jobs --recent` lists up to
128 matching retained jobs newest first, including completed jobs. Add an
exact `--label NAME` filter before that limit. Check `agentio jobs --help` when
switching builds. On 0.2.0, use `jobs --ns NAME` for active and unknown jobs
and `wait --ns NAME --timeout 0s` for retained outcomes. Pass a returned `next`
to that command's `--after` for the next page.

Resume a recent listing with `jobs --after NEXT` in the original store and
namespace. The cursor carries the selection. On `GAP`, repeat the original
selection.

Use `run --key KEY` for retryable launches with closed stdin.
Check `agentio run --help` when switching builds. Reuse the key in the original
store and namespace to observe a retained job with matching argv, cwd and capture mode.
A mismatch returns `LAUNCH_KEY_CONFLICT`. Use a fresh key for a new execution,
including one testing changed source or environment. After pruning, the same
key can start a fresh job. Use a listing when you only need to look up a ref.

## Read evidence

```sh
agentio read ./check.log --tail 2KiB --budget-bytes 4096
agentio read ./report.md --section Failures
agentio read "$CAPTURE_REF" --after "$CURSOR"
agentio read "$REF/output" --tail 2KiB
```

A direct path read captures up to 8 MiB and returns content immediately. Ordinary captures can be
reclaimed under pressure before their seven-day expiry.
Without `--section` it does not build an index: a later map reports
`scan_limit:not_indexed`, not a complete empty document. Use `map PATH` for an index. A tail
captures the file's end. Continue with the returned capture reference and cursor
to read the same bytes after the source changes. Reading the path again creates
a new observation. Check `coverage`, `source_complete` and `input_truncated`.
An incomplete section search returns `SEARCH_INCOMPLETE`; duplicate Markdown
headings require a mapped node instead.

Path reads, tails and `--preview` fit the serialized response. `--exact` requires
the full selection. Existing capture node/range reads remain exact by default.
For `TOO_LARGE`, keep the selector and add `--preview`, then use `--after`.
Legacy `next_bytes` needs `--preview` on each page. Cursor continuation preserves
selection and direction; tail pages run backwards through the selected bytes.
Tokens from read, watch, reports and map are not interchangeable.

JSON/JSONL content is raw text with `fragment` metadata, not a parsed value.
Byte ranges are zero-based and half-open. Text tails align UTF-8 boundaries;
invalid bytes remain explicit base64. `partial:true` can describe a complete
explicit range. `truncated:false` only says the selection fit this reply.

For a document index, use `map PATH`, then `map REF --at NODE` or
`read REF --at NODE`. Page maps with `map REF --after NEXT`, repeating `--at NODE`
when focused. If `metadata_budget` is returned, repeat `map REF` with that
`--budget` to recover full metadata. Maps support text, Markdown, JSON and JSONL; YAML is labelled text.
`--anchor REGEX` matches text/YAML line content without its terminator. Scan
limits bound input, work, depth, node count and accounted memory, not process RSS.
Check scan completeness and parse errors. `INCOMPLETE_NODE` requires an explicit
preview or a fresh larger observation. Missing captures return `STALE_REF`.

Job logs retain up to 64 MiB: a 56 MiB prefix pool plus eight rotating 1 MiB
segments of recent output (with `--split`, 4 MiB of the pool is reserved for
stderr and each stream has four segments). `coverage_ranges` lists retained
intervals; `lost` reports missing ranges. Check `state`, `lost`, `capture_error`
and `size_bytes_complete` even when read exits 0. Split streams have no
cross-stream causal ordering.

## Capacity and retained evidence

Agentio archives receipts for jobs completed more than three days ago during
normal CLI use. It writes private JSON receipts to `job-archive/` in batches at
most once per minute per store. Use `agentio describe JOB` after the live record
expires. The reply includes the recorded outcome and `archived:true`. Logs and
artifacts follow their configured retention and pins.

```sh
agentio store status
agentio store prune --expired --dry-run
agentio store prune --expired --dry-run --after "$CURSOR"
agentio store prune "$REF" --older-than 0s
# Apply only when removal is within the user's authorized task.
agentio store prune "$REF" --older-than 0s --apply
agentio store pin "$REF"
agentio store configure --retention 24h
```

There is no retained-job count ceiling. New stores allow 16 GiB total storage
and 256 MiB metadata. Existing stores keep their budgets; grow them in place:

```sh
agentio store configure --quota-bytes 16GiB --metadata-bytes 256MiB
```

Unset quota environment overrides before changing persisted budgets. Status
separates software allowances from actual filesystem free bytes. A new directory
or namespace is unnecessary for ordinary capacity recovery.

Allocation and log capture automatically reclaim oldest completed, unpinned jobs
under storage pressure, across namespaces and before their retention age if
needed. Ordinary file captures also rotate. Pin evidence that must survive cleanup.
Active jobs (128 concurrent maximum), pinned jobs and unverified supervisors are
protected. Missing history is reported as expired/missing; never infer success.
Do not bypass agentio merely because the shared store has hundreds of completed
jobs or because those jobs came from other sessions. The cleanup policy handles
that history. Real filesystem failures or protected data can still prevent work;
inspect `error.cause` and status. `launch:not_started` on an allocation error
means this call started no child. For a launched or uncertain job, follow
[the recovery guidance](#handles-and-recovery).

Prune previews by default. Applying processes at most 16 candidates that fit
the reply and rechecks pins and supervisor absence. Active and pinned jobs are
protected; unverified ownership blocks removal. `--expired` cannot remove recent
jobs. `--older-than 0s` deliberately permits recent completed evidence. `more:true`
requires another batch with `--after CURSOR` and the same selection flags.
Blocked candidates are retained and make an applied batch exit 4; the cursor
still advances so later candidates can be inspected. Pin/active-state rechecks
and concurrent removal have separate actions; they are not ownership failures. The
cursor fixes the original age cutoff, not the live pin/ownership state. To apply a
previewed batch, repeat its
original arguments with `--apply`; its returned cursor selects the next batch.
A preview is not a reservation; review changes when other
clients are writing. Pin job evidence with `store pin`; `store unpin` releases
that protection. Retention changes affect future jobs only; durations range from
`1h` to `8760h` (use `24h`, not `1d`).

Do not infer that a missing supervisor establishes success or makes deletion
safe.

## Child stages

A quiet step wrapper can use the optional inherited reporting context.
Every finished step retains its name, outcome, duration and captured combined
log before acknowledgement, including successful nested steps. Job-owned captures
remain until normal job cleanup, including after the outer job ends. Partial
successful captures preserve the private source and print its path without
changing child success. Outside agentio it works as a standalone wrapper.
Applications can call:

```sh
"$AGENTIO_REPORT_BIN" report stage-start compile --label Compile
"$AGENTIO_REPORT_BIN" report stage-finish compile --outcome failed --artifact ./compile.log
```

Use unique IDs and optional `--parent ID`; at most 64 stages are retained per job.
A repeated finish with `--artifact` checks the supplied file against the
retained capture. Omit it to retrieve the original receipt after deleting the source.
Check capture acknowledgement before deleting the source. `artifact_state` can
be complete, partial or failed. A publication error can return a retained
artifact with `registration:unconfirmed`; keep that handle. Reports are
`child_reported` evidence, not verified postconditions or process outcomes.

## Other controls

`run` executes argv after `--` directly. See [two kinds of work](#two-kinds-of-work). Use `--block` when a script must wait with no deadline.
Stdin is closed unless you use `--stdin inherit` with `--block`.
`status [JOB]` is `wait --timeout 0s`; it rejects nonzero timeouts. `wait JOB` has
no built-in 600-second limit. A timed wait never cancels. Repeat bounded waits
with the same ref to stay below the host deadline. `list` and `ls` alias `jobs`.
Nonempty job labels appear in listings and single-job replies
when they fit; use `describe JOB` to recover an omitted label.
Single-job wait/status replies can include `reports` with child stage states,
parent IDs, `duration_ms` and artifact handles. `reports_more:true` means the live
list was truncated or could not be read before the deadline. Use
`describe JOB --reports` for its full paginated form. Absence of reports does
not establish that no stages exist. Child reports do not change the process exit.
Legacy namespace wait uses snapshot `next`, then event `cursor`; save each after
processing represented entries. Single-job commands ignore the namespace filter.

Use `cancel JOB` only when cancellation is requested. It sends TERM to the owned
process group and escalates to KILL after five seconds if necessary. Inspect
request and confirmation separately. Escaped descendants are outside containment.
Interrupting `wait`, a bounded `run` or a keyed reattachment stops observation
with exit 3.
Interrupting the original `run --block` requests cancellation.

`agentio self update` installs the latest release over the binary (needs `eget`;
one JSON reply with `state` `updated`, `up_to_date` or `newer_than_release`). It
touches no job store. Running jobs keep their old supervisor binary. A new
build deletes stores written by an earlier schema when it opens them, so finish
jobs you still need before updating across schemas. Failure is `SELF_UPDATE_FAILED`
with exit 2 and says whether the binary changed.

Control exits are 0 success, 1 observed failure/confirmed cancellation, 2 control
or inspection error, 3 pending, 4 unknown outcome or ownership. Inspect child status separately.
For synchronous Make/CI compatibility, `run --block --exit-code child` returns
the child status; launch/control errors retain control semantics. Namespace is
an organizational label, not a security boundary.
