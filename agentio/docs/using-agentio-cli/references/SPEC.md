# agentio specification

This specification records the CLI 0.4.0 contract (JSON `v:2`) and its release criteria. Check the installed binary and test results before relying on a particular build. The feature-request document contains proposals beyond this implemented scope.

## Interface and protocol

Build an independent Go module and one Cobra binary for macOS and Linux. The public verbs are `run`, `watch`, `wait`, `cancel`, `jobs`, `describe`, `store`, `report`, `map`, and `read`. `list` and `ls` alias `jobs`; `check` aliases `run --quiet-success`; `run` and `check` capture merged output unless `--split` is given; `status` is a check-once form of `wait`. Execute argv after `--` directly; never invoke a shell implicitly. Stdin is closed by default; `--stdin inherit` opts into inherited stdin and requires `--block`. PTYs are out of scope.

Every operational command produces one versioned JSON object on stdout, including errors. Cobra help and version are explicit human-readable exceptions; document and test them. No TTY-dependent format switch or progress heartbeat. Diagnostics must not corrupt the object. Version 2 uses `v: 2`, a state, and applicable ref, cursor, artifact, and error fields. Replies identify a job only by its `ref`; a bare `job` ID appears only where no store identity is known. `launch` appears only on `state:error` replies, where it says whether a child could have started. Routine receipts should remain compact; qualified references and state can exceed 256 bytes. Clamp parsed budgets below 512 bytes to 512; watch clamps to 2,048. Reject values above 1 MiB before execution. Argument-parse errors use at least the 512-byte envelope. The complete serialized response defaults to at most 4 KiB, including escaping, paths, errors and continuation tokens, and stays within the effective budget. A failure excerpt is explicitly labelled with its stream: `output` for merged capture. With `--split`, the excerpt is stderr (stdout if stderr is empty), and when stderr exists an additional `stdout_excerpt` can expose diagnostics hidden by a generic stderr failure. Excerpts are sized from the response budget: retained output that fits together with the rest of the reply is shown complete; otherwise split streams share the space by size, each tail starts at a line boundary (a rune boundary only for a line without a usable newline), and room for a preview or follow-up read is kept whether or not previews are enabled. Excerpts take priority over job labels. Serialization does not HTML-escape `<`, `>` or `&`. `--budget-bytes` and `--budget` name the same serialized-byte limit. Map responses are a single valid JSON object formatted across at most 20 physical lines, with at most one node on each node line and controls escaped. Other responses may be compact single-line JSON.

Stable control exits: `0` successful operation or successful job; `1` observed child failure or confirmed cancellation; `2` control or inspection error; `3` yielded or deadline pending; `4` unknown outcome. A pending response must fail a shell `&&` chain. `child_exit` and termination signal are separate from the control exit. Explicit `run --block --exit-code child` returns the child status for compatibility; launch and control errors retain their control semantics. For namespace pages use this precedence: control error (including capture error and GAP) = 2, unknown = 4, observed failure or confirmed cancellation = 1, pending = 3, otherwise 0. A child signal counts as observed failure. In child-exit compatibility mode a numeric child code may collide with control codes; the JSON state and child fields disambiguate it.

## Terminal output previews

Single-job `run`, `wait` and `watch` may add `preview` to a normal succeeded or
failed terminal observation with clean, complete capture. `kind:empty` means all
captured output was empty. `kind:raw` contains the complete valid UTF-8 output as
`output` for a merged job, or as `stdout` and/or `stderr` for a split job; an
omitted stream is empty. Tiny JSON remains raw text.
`kind:summary` carries `parser`, `text` and `sources` entries with a `stream` and
zero-based half-open `bytes` range. It describes one scoped recognized tool
result, not necessarily all output or global success. Parsers must conservatively
recognize known output; never represent raw and summary as duplicate evidence.
Failed replies retain existing failure excerpts and may add a specific diagnostic
only when it contributes new information.

Recognition reads at most 64 KiB across the retained streams, using complete
streams or bounded head/tail windows. It accepts at most four windows. Text
recognition accepts 8,192 complete lines and 8 KiB per line. Partial window-edge lines are excluded; CRLF
and ANSI SGR color are normalized while source offsets retain original bytes.
Malformed controls, invalid UTF-8, overlapping windows and ambiguous matches
decline recognition. Expired, lost or unavailable evidence cannot produce an
automatic preview or read suggestion.
Summary previews include `sampled:true` if recognition did not inspect all
captured output in full. Unread regions can contain other results. The field is
omitted after complete inspection, which still does not make the summary an
exhaustive account. The disclosure shares the preview budget and is never
dropped independently to make a sampled summary fit.

Tested shapes include native and App5 run-quiet, Vitest, pytest, Oxlint, Oxfmt,
TypeScript/tsgo, Ruff check/format, ty, Go package results, and Wrangler
upload/deploy/dry-run reports. This is format recognition, not executable or
version detection. Small complete output takes precedence over recognition.
Success summaries retain a small other stream in full or are omitted; they do
not imply that every line in the summarized stream has been shown. Go summaries
identify reported packages without deriving aggregate counts from a window.
Wrangler upload, deployment and dry-run reports remain distinct.
Oxlint agent-format counts require a complete stream consisting only of known
diagnostic lines. Pytest counts retain deselected tests. A single Go package
footer requires its adjacent matching `PASS` or `FAIL` line.
In merged output, line recognizers skip lines that do not match, so interleaved
stderr lines do not prevent a summary. Diagnostic selection scans all bounded lines before retaining at most eight
candidates, with errors before warnings and encounter order within each severity.

JSON recognition precedes line splitting and requires one complete document in
one fully observed stream within the shared 64 KiB limit. A document broken by an
interleaved line does not parse and falls back to raw output. Minified documents may
exceed the text line limit. It rejects invalid UTF-8, duplicate keys, trailing
documents, ambiguous schemas, more than 32 nesting levels or 16,384 value tokens.
Supported shapes are Oxlint diagnostic objects (`oxlint-json`), nonempty Ruff
diagnostic arrays (`ruff-json`) and Vitest/Jest-compatible result objects
(`test-json`). Required schema fields, severity/location values and test totals
are validated. Test assertion counts must match reported test counts; nested
suite totals are validated separately. An empty anonymous array has no reporter
identity. Unknown JSON does not undergo text-summary recognition.
JSON summaries report counts and, when present, a bounded first error/failure;
their source is the complete document. On failure they may overlap the existing
tail excerpt when the whole document was not already shown: aggregate counts add
information from missing bytes. A completely displayed JSON failure is not
repeated. Existing excerpts and child outcomes remain unchanged.

Preview and optional `follow_up.argv` together occupy at most 1,024 actual
serialized bytes and must also fit the complete response budget. Unknown large
success output, binary output, uncertain capture, and insufficient budget can
omit the preview. Absence does not establish empty output. `--no-preview` on
`run`, `wait` and `watch` disables these additions, not existing failure excerpts.
Do not follow child-printed paths automatically or infer the hidden output of a
quiet wrapper from its success line. Read a known path directly when needed; map
only when an index is useful.
When a failure diagnostic cannot fit or its prefix is missing from the existing
excerpt, `follow_up.argv` may provide a generated `agentio read` command for
retained source bytes. It is an argument vector, never a shell command derived
from output. `read --preview` can paginate that selection normally.

Preview is terminal-only and omitted from namespace and pending observations,
unchanged watch replies and watch observations whose cursor selects `--logs`.
Optional additions never set `more`, displace mandatory events, or acknowledge
unrepresented entries; budget and event pagination can omit them. Advanced watch
cursors avoid repeating a preview, while a fresh terminal watch after run or wait
can repeat one. The addition changes neither the watch cursor format nor the store
schema.

## Process lifecycle

- `agentio run -- COMMAND ...` persists the job before launch and starts a detached per-job supervisor. After launch acknowledgement it observes the job for up to `--max-wait` (default 30 seconds, overridable by `AGENTIO_MAX_WAIT`; `--yield` is a hidden alias) and returns early when it observes completion, so one call starts a job and returns its result. `--quiet-success` (and `check`) stores quiet success on the job: a clean success reply carries only `state`, `ref` and, when applicable, `reattached`; any failure, pending state, capture or control error keeps the full reply. A later `wait` or `status` of that job is quiet the same way without a flag; `wait --show` returns the full reply. A keyed reattachment renders by the caller's verb: `run` shows output, `check` is quiet. Treat client-to-supervisor and supervisor-to-child as separate launch boundaries. Transfer argv, cwd and only required environment over private local handoff; sanitize inherited descriptors so a yielded client closes its stdout. A persisted supervisor claim fences duplicate child launches. Launch acknowledgement has a bounded deadline independent of the observation window; timeout returns the job ref with `state:unknown` and `LAUNCH_ACK_TIMEOUT`, never an automatic retry. `--detach` returns after launch acknowledgement and is exclusive with a nonzero `--max-wait`; `--block` waits until completion. Only an observed child exit establishes success or failure.
- `agentio wait JOB` blocks for terminal state or an actionable control/capture failure. `--timeout` and `--max-wait` are aliases on both wait and watch. `--timeout 0s` checks once; an explicit deadline limits observation, never cancels the child. `status [JOB]` forces a check-once wait and rejects a nonzero timeout. Wait has no default time limit or built-in 600-second ceiling; watch defaults to 20s and accepts up to 24h. Host adapters select a deadline supported by their invocation boundary and repeat observations with the same ref as needed; the CLI cannot extend that boundary.
- `agentio cancel JOB` requests TERM for the owned process group, waits five seconds, then requests KILL if needed. Report request and confirmation separately. The supervisor persists and owns escalation so a cancelling client can die without aborting KILL. Fence cancellation before child launch against a later launch. Bound the post-KILL confirmation and pipe-drain waits; return unknown if ownership or termination cannot be confirmed. A natural exit racing cancellation reports the observed exit, not invented cancellation. Escaped descendants are outside the containment guarantee. Refuse destructive signaling if supervisor identity/ownership cannot be proved, including after PID reuse.
- Interrupting a waiter, a keyed reattachment or a bounded `run` after launch acknowledgement ends observation with exit 3 and `state:interrupted`; the job keeps running. A `run` interrupted before acknowledgement returns `state:unknown`, `LAUNCH_UNCONFIRMED`, exit 4 and the ref. Interrupting the original `run --block` requests cancellation. A lost client does not imply a lost job. Bound drain time after child exit, since descendants may retain pipe descriptors. Report capture failure separately from child outcome.
- Persist allocation, launch and acknowledgement states. OS launch and the database transaction cannot be atomic: a crash across that boundary can leave an unknown launch outcome. Return the existing job reference where possible, preserve uncertainty, and never automatically rerun. An unkeyed launch requests a new execution.

## Durable state and namespaces

Use local SQLite for job metadata and a namespace event sequence, with terminal state and event committed in one short transaction. Store logs separately and publish only byte ranges that exist. No permanent global daemon or database server. An explicit recovery pass by a CLI invocation detects orphaned supervisors using process identity, marks unprovable outcomes unknown, and performs bounded cleanup; it must never infer success or signal an unverified PID. Bound lock waits and WAL/checkpoint growth; do not hold transactions while waiting, draining or parsing. Distinguish ordinary client-crash persistence from power-loss durability, and recover unknown ownership honestly after reboot or supervisor loss.

Namespace comes from `--ns` or `AGENTIO_NS`; flag wins. Adapters should include run and agent identity. A namespace is an organizational label, not a security boundary. Each opaque cursor encodes a generation and sequence scoped to its namespace and observation filter. Sequence numbers are transactionally allocated and never reused after pruning. Every consumer keeps its own cursor; reads do not consume another consumer's events. Run and single-job receipts do not advance namespace cursors.

A namespace wait without a cursor bootstraps from a transactionally consistent current-state snapshot and journal boundary. Persist the snapshot or use versioned state so every page reads the same view; use distinct opaque snapshot continuation and event cursor tokens. Expired snapshot continuation returns GAP and requires resynchronization. An item too large to fit must produce a bounded error identifying it and a valid path to progress, never a repeated identical page. Page all selected existing outcomes before advancing to later events. If no outcome is ready and no job is active, return `idle`; otherwise register observation, recheck committed state, and sleep. Notifications are hints; bounded local fallback checks stay inside the invocation. A cursor wait returns only unseen transitions. A cursor acknowledges only represented entries, never entries omitted to meet a budget. Expired history returns `GAP` and a bounded resynchronization page rather than silently skipping events.

Journal terminal and ownership transitions, child stage reports, and actionable control/capture failures, not output bytes or timers. Legacy namespace wait filters out stage events. Stage history is pruned before outcome events under journal pressure; affected consumers receive GAP and must reconcile current state. A newly latched `capture_error` is cursor-addressable and wakes observers with control exit 2 even if the child still runs; do not invent a child exit or emit an event for each lost chunk. Readiness matching is deferred.

## Logs and retention

`run` and `check` merge capture by default: stdout and stderr share one pipe, as with a shell `2>&1`, and are stored in kernel write order as one `output` stream. `--split` captures stdout and stderr separately. The launch-key fingerprint includes the capture mode. Streams keep absolute byte offsets. `agentio read REF/output --bytes START:END` (or `REF/stdout`, `REF/stderr` for a split job) and `--tail BYTES` select retained ranges; report coverage, lost ranges and expiry. Reading a stream the job did not capture returns `STREAM_NOT_CAPTURED` naming the available stream. Do not promise causal ordering across split streams. Continue draining pipes when retention is exhausted; rotate or discard explicitly and report lost ranges. Storage or capture failures appear in status and wake observers, never silently kill a job. Active-job quotas and metadata reserve prevent unbounded growth. The log policy retains at most 64 MiB per job: a 56 MiB prefix pool, plus rotating 1 MiB tail segments. Merged output uses the whole pool and eight tail segments, retaining roughly 7–8 MiB of recent output once filled. Split capture limits stdout to 52 MiB of the pool and keeps four tail segments per stream, roughly 3–4 MiB each. The total store quota defaults to 16 GiB with 256 MiB metadata; unpinned terminal job artifacts expire after their recorded retention, seven days by default. Unpinned completed jobs and ordinary file captures can be reclaimed sooner under storage pressure. File captures otherwise expire after seven days unless retained by a registered job report. Unknown jobs without a completion timestamp are not expired. `coverage` reports the contiguous retained prefix; `coverage_ranges` reports all retained intervals; `lost` reports missing intervals. Reads retain original byte offsets, and split failure excerpts prefer recent retained stderr, with bounded stdout context where available. Retention expiry and lost ranges must be visible.

Default state to `~/Library/Application Support/agentio/state` on macOS. On Linux use `$XDG_STATE_HOME/agentio/state` when `XDG_STATE_HOME` is absolute and `~/.local/state/agentio/state` otherwise. `--state-dir` overrides `AGENTIO_STATE_DIR`, which overrides the default. Existing stores stay at their original paths. Create missing state directories automatically. Accept existing writable directories and preserve unrelated files. Rebuild a missing quota initialization marker only after validating the existing ledger. Preserve the ledger and refuse to initialize a replacement over existing store evidence. Do not persist the inherited environment wholesale or echo full commands by default. `agentio jobs --ns NAME` is the nonblocking discovery operation; it must list allocated, launching, running and unknown jobs after a lost launch receipt, with bounded pagination; it must not wait for terminal events. Do not persist sensitive data merely for observability.

Treat state directories within the system temporary directories as disposable.
Publish a new store generation at a fresh physical path if the selected generation
loses its ledger or database, or if its selection or directory is deleted. An
unqualified command can use the same state-directory argument to open fresh state.
Keep surviving files in place. Qualified references retain their original store
identity and report `STORE_UNAVAILABLE` when its bookkeeping is gone. Retained
launch keys apply to a single generation. Deleting temporary state never authorizes
a signal to its child. A supervisor continues draining and reaping its child after
loss of its temporary store. Restore an unlinked supervisor health socket at its
original path while the supervisor is running, using the existing authentication token.

## Captures and inspection

Log reads and `map` are joined by direct `read PATH` for local regular files. Captures are immutable bounded byte observations with identity, source range and hash. A reference always returns the same bytes or `STALE_REF` after expiry. It does not claim the entire live file was atomically observed. Do not silently splice different observations or claim an unchanged full-file hash from a partial scan.

Default scans permit 8 MiB input, one second of checked processing, depth 64, 10,000 nodes, and 64 MiB of accounted retained memory. Memory accounting is not an RSS ceiling, and a scan cannot interrupt a single filesystem read or regex match. Independently bound input bytes, node count, parser depth, work/time, retained memory and serialized output. Measure actual resource use separately. Reject special files and streams in v1. Report source size, captured coverage, format, scan completeness, parse errors, omitted entries and output truncation separately.

Use zero-based half-open source byte spans; line numbers are one-based and absolute only when preceding line count is known. Preserve original bytes, CRLF, final newlines, Markdown frontmatter, JSON duplicate keys and key order. Snapshot-scoped node IDs are ordinals; labels and JSON Pointers are navigation aids, not unique identity. A complete node has exact bounds and size. An incomplete node has `bytes:[start,null]`, `size_bytes:null`, `captured_bytes:[start,end]`, and `complete:false`; exact reads return `INCOMPLETE_NODE`, while known captured ranges remain readable.

`map PATH` captures and maps; `map REF --at NODE` focuses; `map REF --after PAGE` pages nodes within the same capture. `map PATH --bytes START:END --format text` creates a new observation, with relative lines unless absolute positions are known. An unfinished JSON container needs a fresh scan from its known start with a larger explicit scan budget, not invented context at an arbitrary offset. Markdown maps headings and sections while respecting fences; JSON maps ordered keys and known subtree sizes/counts; JSONL reports record ranges and malformed positions; text/logs provide bounded blocks and optional regex anchors; YAML is labelled text in v1.

When qualified map metadata is omitted to fit a small response, `metadata_budget` tells the caller which budget to use with the same `ref`. Legacy replies can carry `metadata_selector` and `metadata_state_dir:same`. Required node completeness and extent fields remain present.

`read REF --at NODE` returns the complete selected source span or `TOO_LARGE` with a smaller valid selector. Large scalars permit UTF-8-aligned `--bytes START:END` raw fragments sized after JSON escaping, without claiming a complete JSON value. `--preview` and log `--tail` are explicit partial reads with coverage and continuation when cut. Invalid UTF-8 is flagged; raw access uses bounded base64 with encoding metadata, never silent replacement. Caller-controlled conditional unchanged checks are deferred; if added, they must require matching capture bytes, range and selection.

## Observation and handles

Single-job `wait` and `status` may add `reports`, using the existing retained
child stage representation, including `evidence:child_reported`, parent IDs,
finished durations and artifact handles. This is a live observation, not an
immutable snapshot. Outcomes, failure excerpts and previews take priority.
`reports_more:true` discloses a report list cut by the response budget or a
lookup that could not complete before the deadline. Continue through
`describe JOB --reports` and its existing report-page cursor. Wait does not add
a second cursor or change its exit code from child-reported stage outcomes.
Absence of reports does not establish that no stages exist. `--no-preview`
does not disable reports. Namespace waits omit report summaries.

`watch JOB` bootstraps current process state, capture integrity, the first failed
stage (otherwise a running or latest stage) and bounded failure context. It
returns one opaque cursor. Follow with `watch REF --after CURSOR`; `more:true`
continues immediately. Default observation is 20 seconds; `--max-wait 0s` checks
once. Timeouts never cancel the child. Keep observation windows below the host's
invocation deadline with startup/serialization margin. Native agent wait and
host model re-entry remain outside the CLI.

`watch JOB --logs` adds unseen retained log ranges (`output`, or `stdout` and
`stderr` for a split job) and wakes on output; the cursor retains that choice.
Split streams take turns when a response cannot fit both. Gaps remain explicit; no cross-stream order is claimed. Default watch wakes
on outcome, uncertainty, errors and stages, not raw log volume. Unchanged replies
omit old stage details and failure excerpts. `job.state`, `capture.state`,
`observation` and `more` describe different facts. Artifact integrity is reported
separately by stage `artifact_state`. Child failure remains exit 1 after its event
has been consumed; control/capture errors retain precedence.

Namespace watch uses the existing snapshot and journal, with stage events added
to its filter. It returns a namespace handle and one cursor form for snapshot
pages and later events. `GAP` requires fresh observation. Single-job and namespace
watch cursors are distinct; each consumer advances only its own cursor.
Single-job gap checks and event selection share one read transaction so pruning
cannot silently consume missing events. Truncated ownership-warning overlays do
not set `more`; they have no advancing event page. At minimum budgets, omit
optional excerpts and stage names (`name_omitted:true`) before stage identity,
state or artifact references; full names remain in `describe --reports`. The first
single-job watch observes current state, not every historical stage;
`describe JOB --reports` pages retained stage summaries. Summary pages observe
live state with a fixed initial row boundary, not an immutable event snapshot.

Replies use `aio:STORE:REFERENCE` handles for jobs, logs, captures and watched
namespaces. A job ref is `aio:` + an 8-character store ID + `:j` + a 12-character
job ID in lowercase RFC 4648 base32 (`a-z2-7`), for example
`aio:k3fqx2ma:j7q2mzxkra4cd`. Refs in the earlier 32-hex format return `INVALID_REF`. A stable store identity is registered in
the user's configuration directory under `agentio/stores`, overridable with
`AGENTIO_REGISTRY_DIR`. Qualified handles ignore ambient default-store changes;
an explicit `--state-dir` must match. Missing or mismatched stores fail without
creating substitutes. Explicitly opening a moved store registers its new path;
a second extant copy with the same identity is rejected. The registry contains
local paths, not commands or environment. Treat unreadable original identities
as unavailable, never absent. Serialize registry mutations per identity and
recheck after locking; read only bounded regular metadata files. Bare references still require their
original state directory.

`describe JOB` returns store locator, namespace, label, timestamps, retention,
pin state and a SHA-256 argv/cwd fingerprint. It does not store or reveal raw argv
or environment. `--export PATH` creates a private new receipt file and refuses
overwrite. `run --label NAME` accepts at most 128 UTF-8 bytes. Launch receipts
and single-job observations include nonempty labels when they fit. Namespace
snapshot listings include them without changing snapshot outcomes or pagination;
event-only pages need not repeat them. Outcome, cursor and failure evidence take
priority over labels. Recover omitted labels with `describe JOB`. The command
fingerprint identifies argv and cwd; it does not identify source contents or
certify result freshness. A refused launch (`state:error`) reports `launch` as
`not_started` or `unknown`; only a known pre-launch failure permits reasoning that
no child started.

`jobs` defaults to active and unknown jobs. `jobs --recent` includes retained
terminal jobs and snapshots up to 128 matching records in descending creation
time with job ID as a tie-breaker. Optional `--label` selects exact matches
before the limit. The snapshot binds the selection to its store generation and
namespace. Continue with `jobs --after NEXT` and those same store and namespace
settings. If a job is pruned between pages, its snapshot row may carry an
expired ref without `created` or `label`. A recent cursor gap requires restarting
the original selection.

`run --key KEY` accepts 1 to 128 UTF-8 bytes and requires closed stdin. In
each store and namespace, a key binds one retained job. The store records the
key digest and a separate fingerprint of argv, cwd and capture mode. The key reservation, job
and allocation event commit together before launch. Allocation pressure cleanup
checks for an existing claim before reclaiming selected candidates. A matching
reattachment observes the existing job, including an uncertain launch, and adds
`reattached:true` when the response budget has room. A mismatched fingerprint
returns `LAUNCH_KEY_CONFLICT` before a new process is started, including `--split`
after a merged launch with the same key. Use a fresh key to test changed source or
environment. Retention removal releases the key without retargeting the old job ID.

## Direct reads and continuation

`read PATH` internally captures and returns content. Path reads, tails and explicit
previews fit the whole serialized response. `read REF --after CURSOR` binds to
the same capture, selection and paging direction, accounting for escaping and
cursor overhead. Tail pages run backwards; byte offsets identify their order.
Existing node/range reads remain exact unless previewed; `--exact` requires the
complete selection and conflicts with `--preview`. An exact source selection
over 8 MiB returns `INCOMPLETE_SELECTION`. Legacy `next_bytes` remains available
but requires preview for automatic fitting on the next call.

Direct reads capture at most 8 MiB. Tails capture the end, not the prefix.
`source_complete`, `input_truncated`, coverage and continuation distinguish source
coverage from response truncation. `--tail` accepts integers and binary byte
units. `--section HEADING` selects an exact Markdown heading; duplicate headings
return `AMBIGUOUS_SECTION`, and incomplete scans return `SEARCH_INCOMPLETE`.
JSON/JSONL direct reads label raw content with fragment metadata, never as parsed
values. Preserve invalid bytes in base64; text tails align verified UTF-8
boundaries. Reading the source path again explicitly creates a new observation. Direct
reads without a section, and report captures, retain bytes without an index;
subsequent mapping reports `scan_complete:false` and `scan_limit:not_indexed`.
A fresh `map PATH` builds an index.

## Capacity and cleanup

`store status` exposes active/retained counts, pins, expiry candidates, logical
bytes, database usage/limit, ledger entries, filesystem available bytes and retention.
Normal CLI invocations can trigger a bounded, best-effort background check.
Batch archive writes at most once per minute per store. Archive the outcomes
and metadata of jobs completed more than 72 hours ago as private JSON receipts
in `job-archive/`.
Archived receipts survive routine expiry and can be read with `describe JOB`.
Routine expiry waits for the receipt of a job eligible for archiving. Storage
pressure and manual prune can reclaim evidence earlier. Artifact retention and
pin protection apply to the live store.

Retained jobs have no count ceiling (`retained_jobs.limit:null`). The old 247-job
admission rule is removed; actual database byte pressure triggers cleanup instead.
The active limit is 128. New-store budgets are 16 GiB total and 256 MiB metadata.
Existing stores keep their budgets; `store configure --quota-bytes 16GiB
--metadata-bytes 256MiB` grows them without changing identity. Shrinks and
conflicting environment overrides are rejected; live reservations remain valid.

Before allocation, reclaim expired jobs and prepare data/ledger headroom. Under
SQLite allocation pressure, retry only known pre-COMMIT capacity failures after
reclaiming oldest completed unpinned jobs. Never replay an uncertain COMMIT.
Log reservations and child artifacts also reclaim history on definite capacity
failure. Cleanup crosses namespaces, rechecks pins and supervisor absence under
job fences and skips blocked candidates. Cleanup uses five-second work slices;
allocation continues automatically from its saved position when a slice ends.
It retries until space is restored or all candidates are protected.
It attempts filesystem cleanup below 1 GiB available or 1% on smaller filesystems.
Ordinary captures rotate under slot/byte pressure; registered report captures
remain protected until their owning job is removed. Removed history is explicit,
never success. Real I/O faults, pinned/live evidence or unverified ownership can
still prevent reclamation; the policy is continuous operation with bounded storage,
not infinite disk or unlimited concurrent processes.

`ALLOCATION_FAILED` preserves cause and counts where known. Unkeyed runs
report `launch:not_started`. Keyed startup or lookup failures that leave any
prior attempt unresolved report `launch:unknown`. Permission, busy, disk, metadata and data quota failures
remain distinguishable; unavailable evidence yields `undetermined`.

`store prune [JOB]` previews expired unpinned completed jobs by default.
`--older-than DURATION` selects by completion age; `0s` deliberately includes
recent evidence. `--apply` removes at most 16 candidates that fit the response,
rechecking pin state and supervisor absence under the job fence. Unverified
ownership blocks removal. Remove logs, registered report captures and metadata,
then retain a bounded tombstone. Deletion and quota reconciliation must be
retryable after interruption. Active and pinned jobs remain protected. `more`
means another bounded batch. Continue with `store prune --after CURSOR` and
unchanged selection flags. Prune cursors bind store generation, selection,
original observation cutoff and last represented candidate. They advance past
blocked candidates, whose applied batch exits 4 without removing those jobs.
Previews can page without mutation. Rechecked pins, active jobs and concurrent
removal use distinct actions, not an ownership error. A cursor is not deletion approval: apply a
previewed batch using its original arguments, not its next-page cursor. Preview
does not reserve a batch against writers.

`store pin JOB` and `unpin JOB` change evidence protection. `store configure
--retention DURATION` permits 1 hour through 365 days and affects future jobs;
each job keeps its allocation-time policy. Storage budgets can grow in place with
`--quota-bytes` and `--metadata-bytes`; configure retention in a separate call.

The store uses schema 3. A store written by an earlier build (a 32-hex `.store-id`
or `.agentio-store-<32hex>` generation directories) is never upgraded: agentio
deletes its database, logs, captures, quota files and identity, then starts fresh.
Unrelated files in the state directory are untouched. Its jobs and refs are gone.
Any other unexpected schema version is an error.

## Child stages and artifacts

The supervisor injects local reporting context (`AGENTIO_REPORT_BIN`,
`AGENTIO_REPORT_STORE`, `AGENTIO_REPORT_JOB`) into the child. It replaces inherited
outer-job context. This is a same-user reporting channel, not authentication or
verified application assertions.

`report stage-start ID --label LABEL [--parent ID]` and `stage-finish ID
--outcome succeeded|failed [--artifact FILE]` retain at most 64 stages per job.
IDs are unique within the job, at most 64 permitted identifier characters;
labels use at most 128 UTF-8 bytes. Parents must be running in the same job.
Repeated matching start/finish reports are idempotent. Changed identity metadata
or outcome is a conflict. A repeated finish with an artifact verifies the supplied
file against the retained capture. Omit the artifact to retrieve the recorded
receipt after deleting the source. Reports after terminal job state are rejected.

Capture an optional report file synchronously before acknowledging publication.
The file cap is 8 MiB; mark partial capture explicitly. A failed capture latches
a job capture error even if the child exits 0. Failed or ambiguous publication
returns the retained artifact handle when known, with registration unconfirmed;
conservative retention can outlive a failed registration. Successful stage and
event-payload publication is one transaction. Historical event payloads do not
change when the stage summary changes. Registered captures remain readable until
owner cleanup, including after the source file is deleted.

The bundled quiet wrapper reports nested stage metadata, preserves successful
stage names/outcomes/durations, and captures every finished step's combined log
before acknowledgement. Successful nested artifacts remain readable while the
outer job runs and until normal owner cleanup afterward. Delete a successful
private source only after an explicit complete capture acknowledgement. Partial
successful captures retain the source, print its path and preserve child success.
A reporting failure preserves the source log; it makes a successful wrapper exit
2, while a failing child retains its failure status. Standalone wrapper operation
remains available.

Multi-source reads, arbitrary job-set watch, a universal host adapter, structured
postcondition assertions and language SDKs are deferred. This release does not
claim measured reductions in host model turns or tokens.

## Verification and release criteria

Test the JSON schema, exits and complete byte/line budgets including escaping and errors. Exercise quick completion, 10-minute silent waiting without heartbeat, 100 MB failure with bounded response and retained logs, waiter interruption, process-group cancellation and inherited descriptors. Inject crashes around allocation, launch, acknowledgement, event commit and supervisor loss; test reboot/identity ambiguity and no invented success. Two independent namespace consumers must see the same transitions across registration races, pagination and explicit retention gaps.

Test giant single lines and JSON scalars, deep JSON, duplicate keys, CRLF, fenced headings, malformed JSONL, invalid UTF-8, mutated sources, capture expiry, and each independent resource budget. Run lifecycle tests on macOS and Linux. Benchmark actual serialized returns, model re-entry, recovery calls, CPU/RSS and retained disk against the existing wrapper. The host must separately measure actual re-entry; a CLI cannot create a native agent turn on its own.

Also test metadata pressure with free data quota, pin/active-job protection, interrupted report cleanup, earlier-store reset, merged and split capture, moved/missing/duplicate store identities, escaped and invalid-byte direct tails, immutable read continuation, nested failed stages, stage-event pressure, report capture failure with child exit 0, and independent watch consumers.

Usability acceptance covers both timeout flag names, nonblocking status, list/ls
pagination, labels with JSON escaping at minimum budgets, preserved failure
excerpts, bounded wait reports with explicit truncation, successful nested logs
while the parent runs, and partial successful captures that retain their source.

Retention acceptance also tests thousands of retained rows without count rejection, metadata and
data pressure cleanup, active/pinned/unverified protection, ordinary-capture
rotation, and in-place budget growth that preserves live reservations.

Test missing quota markers and partial or complete deletion of a temporary store.
Confirm that a running child can finish after deletion and that its supervisor
can reopen a deleted health socket. Test the 72-hour archive cutoff, background
checks on normal CLI use, and retrieval of archived outcomes after live expiry.
