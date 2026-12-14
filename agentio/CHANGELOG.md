# Changelog

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## 0.4.0 - 2026-12-11

Before using v0.4.0 with existing jobs, finish them and export any receipts or logs you need. When v0.4.0 opens an older store, it deletes that store and starts fresh. The old job refs stop working. To preserve the old store, set `AGENTIO_STATE_DIR` and `AGENTIO_REGISTRY_DIR` to fresh directories before using v0.4.0. Update JSON consumers for protocol `v:2`.

- **Breaking: protocol `v:2` and store schema 3, with no migration.** Every reply has `"v":2`. Replies identify jobs only by `ref`; the bare `job` ID field is gone wherever a `ref` is present, including list items. `launch` is removed from replies that carry a job state and remains only on `state:error` replies (for example `ALLOCATION_FAILED` with `launch:not_started` or `launch:unknown`).
- **Breaking: short refs.** A job ref is `aio:` + an 8-character store ID + `:j` + a 12-character job ID in lowercase RFC 4648 base32, such as `aio:k3fqx2ma:j7q2mzxkra4cd` (26 characters instead of 70). Refs in the earlier 32-hex format return `INVALID_REF`.
- **Breaking: earlier stores are deleted, never upgraded.** When agentio finds a store written by an earlier build in its state directory (a 32-hex `.store-id` or `.agentio-store-<32hex>` generation directories), it deletes that store's database, logs, captures, quota files and identity and starts fresh. Unrelated files in the directory are untouched. Old jobs and refs are gone. The schema-1 upgrade path is removed.
- **Merged capture by default.** `run` and `check` give the child one pipe for stdout and stderr, like shell `2>&1`, stored in write order as one stream: `agentio read REF/output`. A failure `excerpt` has `stream:"output"` and no `stdout_excerpt`; a raw preview is `{"kind":"raw","output":"…"}`. The merged stream keeps the combined retention of both streams (64 MiB per job, no stderr floor, an 8 MiB rolling tail). `--split` keeps the previous separate `REF/stdout` and `REF/stderr` capture and excerpt shape. Reading a stream the job did not capture returns `STREAM_NOT_CAPTURED` naming the available one. The launch key fingerprint includes the capture mode, so `--split --key K` after a merged `--key K` run returns `LAUNCH_KEY_CONFLICT`.
- **Quiet mode is stored on the job.** `check` and `run --quiet-success` record it, so a later `wait` or `status` of a check is quiet on a clean success without a flag; `wait --show` shows the output. `wait --quiet-success` is removed. A keyed reattachment renders by the caller's verb: `run` shows, `check` is quiet.
- **One call starts a job and returns its result.** `run` now waits up to `--max-wait` (default 30s, or `AGENTIO_MAX_WAIT`) instead of five seconds, and returns as soon as the job finishes. Help, README and the skill teach one call and warn against launching and then calling `wait`. `--yield` remains a hidden alias of `--max-wait`.
- Add `check`, an alias of `run --quiet-success`. A clean success replies with only `state` and `ref` (about 62 B, `{"ref":"aio:…","state":"succeeded","v":2}`), whatever the command printed; failures, pending states, capture and control errors keep the full reply.
- Add `--detach` for deliberate parallel launches; it replaces `--yield 0s` in the docs and is exclusive with a nonzero `--max-wait`.
- An interrupted bounded `run` (TERM, INT) now exits 3 with `state:interrupted` and the ref, like an interrupted `wait`, once the supervisor has acknowledged the launch. The job keeps running; only `--block` cancels on interruption. Interrupted before acknowledgement, it returns `state:unknown` with `LAUNCH_UNCONFIRMED` (exit 4) and the ref. Repeating the identical command with the same `--key` recovers a lost reply.
- Failure excerpts follow the response budget instead of fixed 2 KiB and 1 KiB caps. Output that fits is shown complete; otherwise the excerpt is cut at a line boundary (with `--split`, stderr and stdout share the space by size). `follow_up` reads request only bytes not already shown. Room for a preview or follow-up is reserved whether or not previews are enabled, so `--no-preview` never changes excerpts. A 1.8 KB lint failure that was cut mid-path now fits whole in 2,157 B.
- JSON replies no longer escape `<`, `>` and `&` (6 bytes each); they are emitted literally.
- Lower per-job latency: the supervisor wakes on SIGCHLD instead of a 100 ms poll, and clients poll with a backoff from 2 ms to 50 ms. A bounded wait never starts a check in its last 25 ms, so a short `--max-wait` reports the last observed state instead of a spurious `unknown`. Median wall time for `run -- true` dropped from 231 ms to 34 ms, and for a 0.3 s job from 525 ms to 377 ms.

## [0.3.1] - 2026-12-10

First release in this depot, for macOS and Linux.

### Added

- `agentio self update` installs the latest release from `svilupp/go-utils-depot` over the running binary with `eget`. It checks the new binary with `--version` before and after the swap, and keeps or restores the current binary on any failure. The reply is one JSON object with `state` `updated`, `up_to_date` or `newer_than_release`. The command never opens, creates or migrates a job store.
- `run` starts a detached job and returns a store-qualified `ref`. `wait`, `watch`, `status`, `jobs`, `describe` and `cancel` observe and control it.
- `read` and `map` return bounded pages of job logs and files, with cursors to continue.
- A terminal single-job reply includes a bounded `preview` of small or recognized output.
- `store status`, `store prune`, `store pin` and `store configure` manage capacity and retained evidence.
- Job stores use persistent per-user state by default. Receipts for jobs completed more than three days ago are archived and stay readable with `describe JOB`.
