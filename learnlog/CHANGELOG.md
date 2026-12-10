# Changelog

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-10

First release published to `svilupp/go-utils-depot`.

### Added

- New `self update` command installs the latest learnlog release from `svilupp/go-utils-depot` over the running binary, using `eget`. The new binary is checked with `--version` before and after the swap; on any failure the current binary is kept or restored, and the error (`self_update_failed`) says whether it changed. Release builds report their release version from `--version` and `doctor`.
- Save evidence-backed proposals from `normal` and `no_change` reflections with zero issues. Group proposals by topic, classify them as `change`, `practice`, or `diagnostic`, and filter by group, repository, package, tool, or source provider.
- Record each covered Codex human turn with its native ID and input digest. Repeated sweeps, overlapping trace files, and imported coverage can reuse the same turn record.

### Fixed

- Reflect on verified continuations of the same Codex chat. Recover the last completed work in an earlier trace if a verified successor shows that its unfinished tail was superseded. Replay uncovered turns with citations to the original files and keep native forks and generated jobs out of selection.
- Recover an uncertain Cloop launch with the original attempt ID and saved evidence packet. Check for overlapping turns again when committing results.
- Include more relevant evidence from linked workers and report when evidence is missing, partial, or capped. Keep scheduled sweeps within the configured native start cutoff when Claude writes large opening records.

### Ledger and transfer

- Upgrade to format 6 with native turn coverage. Migration preserves record IDs, timestamps, links, provenance, and prior revision coverage. Import reads formats 4 through 6 and reports conflicting coverage. [Upgrade commands](docs/SKILL.md#queries-transfer-and-migration)
