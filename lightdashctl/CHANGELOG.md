# Changelog

## 0.3.1 - 2026-12-10

- New `self update` command installs the latest lightdashctl release from
  `svilupp/go-utils-depot` over the running binary, using `eget`. The new
  binary is checked with `--version` before and after the swap; on any
  failure the current binary is kept or restored, and the error says whether
  it changed. Prints a JSON result (`status`: `updated`, `up_to_date`, or
  `newer_than_release`). It needs no config file or auth.

## 0.3.0 - 2026-10-23

- Improve publication recovery and UUID pulls. `pull --into` accepts the remote baseline without changing local files.
- Reduce false custom-field warnings and clarify query and authoring diagnostics.
- Use generic help and configuration defaults; tenant knowledge packs and templates are not bundled.

## 0.2.0 - 2026-09-27

### Changed

- Added the `new`, `pull`, `status`, `apply`, and `delete` bundle workflow.
- Kept the former `build` commands and `docs copy` as deprecated aliases.
- Added `--check-data` on apply, complete CSV result export, and improved
  publication recovery and capability errors.

## 0.1.0 - 2026-09-13

### Added

- Discover Lightdash content, projects, spaces, dashboards, charts, explores,
  and fields by exact or searchable references.
- Read and search a configured local documentation catalog, including metric
  notes and content-as-code templates.
- Compile and run metric queries, saved charts, and dashboards with bounded
  results and async status recovery.
- Validate, preview, and apply native chart and dashboard bundles.
- Emit machine-readable JSON with human-readable terminal output, structured
  errors, hints, and stable exit codes.
