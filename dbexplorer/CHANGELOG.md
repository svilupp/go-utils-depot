# Changelog

## 0.3.1 - 2026-12-10

### Added

- New `self update` command installs the latest dbexplorer release from
  `svilupp/go-utils-depot` over the running binary, using `eget`. The new
  binary is checked with `--version` before and after the swap; on any
  failure the current binary is kept or restored, and the error says whether
  it changed. Prints a JSON result (`status`: `updated`, `up_to_date`, or
  `newer_than_release`). It needs no config file.

## 0.3.0 - 2026-10-18

### Added

- Named Google authentication profiles selected by source or endpoint, with
  atomic endpoint overrides and credential-free discovery.
- Explicit `access_token` authentication through `token_env` for externally
  supplied OAuth tokens or bearer placeholders; no private key is needed
  in the hosted config and no ADC fallback occurs.

### Fixed

- Partition persistent query/metadata evidence and job receipts by credentials,
  target, profile, and policy. Opaque bearer-token identities bypass persistent
  reuse and cannot resume jobs across commands.
- Reject redirects from the authenticated BigQuery client.
- Reject non-string authentication references and token-variable names, and
  reject invalid token control bytes before making requests.
- Direct expired injected-token users to the trusted launcher instead of ADC login.

### Changed

- Replace organization-specific examples in bundled help and configuration with
  generic placeholders.

## 0.2.0 - 2026-09-27

### Added

- Targeted relation discovery with `inspect catalog --match` and clearer
  task-oriented help for documentation, queries, and schema inspection.
- More resilient knowledge indexing: damaged notes are reported and skipped
  without hiding healthy documents; doctor reports link and header issues.
- More precise search ranking, query parameter validation, and recovery hints.

### Fixed

- PostgreSQL numeric values render as decimal strings, BigQuery FLOAT64 values
  decode correctly, and query duration and UTC timestamps are reported accurately.
- Local documentation reads no longer require a writable activity log.

## 0.1.0 - 2026-09-13

### Added

- Discover, search, read, and validate a configured database knowledge catalog.
- Inspect configured endpoints, relation metadata, samples, and access checks.
- Run parameterized, read-only PostgreSQL and BigQuery SQL with outer limits,
  timeout controls, cost checks, and BigQuery job resumption.
- Record database activity locally with log rotation, bounded caches, and
  validation receipts.
- Emit machine-readable JSON with human-readable output, structured errors,
  hints, and stable exit codes.
