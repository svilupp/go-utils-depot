# Changelog

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.1] - 2026-12-10

First release in this depot, for macOS and Linux.

### Added

- `agentio self update` installs the latest release from `svilupp/go-utils-depot` over the running binary with `eget`. It checks the new binary with `--version` before and after the swap, and keeps or restores the current binary on any failure. The reply is one JSON object with `state` `updated`, `up_to_date` or `newer_than_release`. The command never opens, creates or migrates a job store.
- `run` starts a detached job and returns a store-qualified `ref`. `wait`, `watch`, `status`, `jobs`, `describe` and `cancel` observe and control it.
- `read` and `map` return bounded pages of job logs and files, with cursors to continue.
- A terminal single-job reply includes a bounded `preview` of small or recognized output.
- `store status`, `store prune`, `store pin` and `store configure` manage capacity and retained evidence.
- Job stores use persistent per-user state by default. Receipts for jobs completed more than three days ago are archived and stay readable with `describe JOB`.
