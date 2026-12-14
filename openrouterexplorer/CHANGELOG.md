# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Keep it brief!

## [0.2.1] - 2026-12-10

- New `self update` command installs the latest openrouterexplorer release from `svilupp/go-utils-depot` over the running binary, using `eget`. The new binary is checked with `--version` before and after the swap; on any failure the current binary is kept or restored, and the error says whether it changed. Prints a JSON result (`status`: `updated`, `up_to_date`, or `newer_than_release`). Needs no config or API key.

## [0.2.0] - 2026-07-12
- Resolves and freezes canonical model slugs before chat or replay, failing clearly on unknown or ambiguous models.
- Replay now preserves the full routing, privacy, cost, fallback, and Fusion policy in a secure provider-neutral bundle.
- Dry-runs and `schema --json` expose clearer safety, billing, delegation, and bundle provenance metadata.

## 0.1.0 - 2026-06-27

### Added

- Browse and filter the OpenRouter model catalog under a saved price/privacy policy — one YAML intent compiles to both a catalog filter (`GET /models`) and a request-side `provider` routing object (including the "no training" switch).
- Read true per-call cost, serving provider, and data region with `gen <id>`; inspect `model`, `endpoints`, `providers`, `credits`, `rankings`, and `benchmarks`.
- Send policy-routed `chat` and multi-model `fusion` completions (billable, `--yes`/`--dry-run` guarded); `replay` recorded conversations against OpenRouter by handing off to the logfire-trace CLI.
- Strict agent contract: JSON on stdout, human status on stderr, exit codes 0/1/2, an offline `schema --json` machine contract, and a `--human` table mode.
