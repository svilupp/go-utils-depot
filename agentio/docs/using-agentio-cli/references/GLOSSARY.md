# Agentio glossary

Use values returned by the CLI. Byte ranges are zero-based and half-open:
`[0, 4]` covers bytes 0 through 3. CLI 0.4.0 uses JSON protocol `v:2`.

| Term | Meaning |
| --- | --- |
| `job` | In a watch reply, a nested object describing the process outcome. A bare job ID string appears only where no store identity is known; replies otherwise identify jobs by `ref`. |
| `ref` | A reference to a job, log, capture or namespace. `aio:STORE:REFERENCE` handles locate the original store through a local registry. A job ref is 26 characters of lowercase base32, such as `aio:k3fqx2ma:j7q2mzxkra4cd`; earlier 32-hex refs return `INVALID_REF`. Bare IDs require their original state directory. |
| Temporary store | A disposable store under a system temporary directory. Fresh work can use a new store after cleanup. Qualified handles keep their original store identity. |
| Namespace | A label grouping jobs for discovery and namespace observation. `--ns` overrides `AGENTIO_NS`; it is not a security boundary or extra store capacity. |
| `label` | Optional job name supplied by `run --label`. Listings and single-job observations include it when it fits; `describe JOB` retains the full label. |
| Effective response budget | The requested `--budget` or `--budget-bytes`, floored at 512 bytes, or 2,048 for watch. The default is 4,096; values above 1 MiB are rejected. |
| `status` | A check-once alias of `wait --timeout 0s`. Nonzero timeouts are rejected. |
| `jobs` | A bounded job listing, also called `list` or `ls`. `--recent` includes retained completed jobs. |
| Launch key | An optional caller key scoped to a store and namespace. Matching argv, cwd and capture mode observe the same retained job. |
| Capture mode | `run` and `check` merge stdout and stderr into one `output` stream by default (shell `2>&1` order). `--split` keeps `stdout` and `stderr` separate. Reading a stream the job did not capture returns `STREAM_NOT_CAPTURED`. |
| Quiet success | Stored on a job by `check` or `run --quiet-success`. A clean success replies with only `state` and `ref`, including on a later `wait` or `status`; `wait --show` shows the output. |
| `--timeout` / `--max-wait` | Equivalent observation duration flags on wait and watch. A timeout leaves the child running. Wait has no default limit; watch defaults to 20s. |
| `next` | Another page of a legacy namespace snapshot, jobs listing or map. Pass it to the same command's `--after`. |
| `cursor` | A continuation for the command that returned it. Watch, legacy namespace wait, read, prune and report-page tokens are distinct. Each consumer owns its position. |
| `more` | More material remains in this bounded response's selection. Continue immediately with the returned cursor. It does not establish whether the child is still running. |
| `preview` | Optional terminal single-job evidence: `empty` means the captured output is empty, `raw` contains the complete UTF-8 output (`output`, or `stdout`/`stderr` for a split job), and `summary` describes a scoped recognized result and source ranges. Absence does not mean silence. |
| `follow_up.argv` | Optional generated `agentio read` argument vector for retained failure evidence absent from the excerpt; shares the preview byte cap. |
| `preview.sampled` | Present as `true` when recognition skipped captured bytes. Other results may exist outside the inspected windows. Omitted after full inspection, but summaries remain scoped. |
| `preview.parser` | Recognized output shape, not executable identity. `oxlint-json`, `ruff-json` and `test-json` summarize complete bounded reporter documents; `test-json` covers the shared Vitest/Jest shape. |
| `observation` | Watch reports `changed`, `unchanged` or `timeout`. A timeout ends observation, not the child. Report pages use `live` to distinguish mutable summaries from immutable artifacts. |
| `launch` | `not_started` or `unknown` on a refused launch (`state:error`), saying whether a child could have started. Replies with a job state omit it. Never automatically repeat an unknown launch. |
| `job.state` | The process state in a watch reply. Only an observed exit establishes child success or failure. |
| `capture.state` | The job's retained-log integrity in a watch reply. This is separate from process outcome and stage artifact integrity. |
| Stage | A child-reported named step with optional parent, timestamps and outcome. It is not a verified application postcondition. |
| `reports` | A live list of retained stage records in single-job wait/status or `describe --reports`. Child stage failure does not override the process exit. |
| `reports_more` | A wait/status report list exceeded the response budget or could not be read before the deadline. Use `describe JOB --reports` for full pagination; it has a separate cursor. |
| `duration_ms` | Elapsed milliseconds between a child stage's start and finish reports. Omitted while the stage is running. |
| `artifact_state` | Whether a stage report file was captured completely, partially or failed. Registration failure can leave a retained handle with `registration:unconfirmed`. |
| Capture | An immutable bounded byte observation of a file. Its local reference starts with `cap:`; a qualified reference includes that local part. It does not promise an atomic whole-file snapshot. |
| `source_complete` | Whether the entire observed source was captured without a detected concurrent change. A complete tail selection may still have `source_complete:false`. |
| `input_truncated` | The source selection exceeded the capture input limit. This differs from response truncation. |
| `selected` | On a log read, the source range requested by the selector. |
| `returned` / `bytes` | Source range carried in `data`: log reads use `returned`, file reads use `bytes`. |
| `coverage` / `coverage_ranges` | The retained prefix and all retained intervals on a log read. File captures use `coverage` for their observed range. |
| `lost` | Log source ranges no longer available. A selected range intersecting loss is incomplete. |
| `partial` | File-read mode flag. It can be true for a complete explicit range; check coverage and truncation separately. |
| `truncated` | This response contains only part of the available selection. Continue with `cursor`; legacy `next_bytes` needs `--preview` for automatic fitting. |
| `fragment` | Raw JSON/JSONL content returned as text, not a parsed JSON value. |
| `scan_limit:not_indexed` | Bytes were retained without a document index. Use a fresh `map PATH` to build one. |
| `name_omitted` | Watch omitted a stage name to preserve identity and continuation within budget. Recover it with `describe --reports`. |
| `pinned` | Job evidence protected from retention cleanup and explicit prune until unpinned. |
| Archived receipt | A private JSON record of a job completed more than 72 hours ago. `describe JOB` can return its metadata and outcome after the live record expires. |
| Retained history | Completed jobs have no fixed count ceiling. Byte or bookkeeping pressure reclaims oldest completed unpinned evidence across namespaces. |
| Storage budget | Software allowance, separate from filesystem free space. New stores default to 16 GiB total and 256 MiB metadata; existing budgets can grow in place. |
| `GAP` | The cursor's required history is unavailable. Re-observe current state and reconcile expected jobs; do not infer success. |

`watch` keeps output, process outcome and capture integrity separate. For log
reads, check `state`, `coverage_ranges`, `lost`, `capture_error` and
`size_bytes_complete`, even when the read exits 0. A pending legacy namespace
wait may return `cursor` without `next`; save it and wait again for expected
outcomes.
