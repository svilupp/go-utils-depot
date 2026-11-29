# Changelog

## 0.5.1 - 2026-11-28

- Filter the inbox by status, sort by name or submission date, and group
  worktrees by repository.
- Preview the current file in a read-only view and open saved handoffs from
  finished requests.
- Identify requests with duplicate titles and keep the current inbox view
  after Finish or Dismiss.
- Fix Tailscale HTTPS startup on macOS.

## 0.5.0 - 2026-11-28

- Add a shared review inbox. Open or dismiss pending reviews by file and
  submitting folder. Pending reviews stay available after the caller stops
  waiting, and saved feedback survives a daemon restart.
- Print separate review and owner inbox links. Tailnet reviewers can use the
  HTTPS link for a single review.
- Save a handoff for each finished pass. Reject stale Finish requests and
  allow a retry after resolving a file conflict or export error.
- Keep annotations scoped to the selected batch item when items share a
  supporting file. Preserve pending reviews and configuration during cleanup.
- Export annotations as JSON on stdout by default and include saved annotation
  counts in diagnostics.

## 0.4.1 - 2026-11-04

- Clear the outgoing document when switching annotation items. Discard late responses after a switch or return to the index.

## 0.4.0 - 2026-10-30

- Add Zen mode for full-width reading. Exit Zen or press Escape to restore the review panels and drafts.

## 0.3.0 - 2026-10-24

- Open a review from another device on the same tailnet with `--tailscale`. Revlet uses HTTPS and prints the private review URL on stderr.
- Choose Default, Fast, or Ultrafast in the header for later Codex review turns.
- Show a completion dialog with **Close tab** and **Dismiss** after Finish.

## 0.2.1 - 2026-10-23

- Rebuild with Go 1.27.2 and `golang.org/x/net` 0.60.0; align lint tooling with the patched toolchain.

## 0.2.0 - 2026-10-18

### Added

- Human annotation batches with document comments, item notes, custom enums,
  ordered ratings, selection, manifest grouping, durable resume, and JSON or CSV
  export. Typed annotation needs no model provider.
- Optional manual or automatic AI follow-ups scoped to the saved batch item.
  Human notes persist independently of follow-up failures.
- Private rotating operation diagnostics and a content-free diagnostics export.

### Changed

- Raise the per-artifact document and replacement limit to 15 MiB and load
  selected document content in pages.
- Add public depot documentation and five-platform release bundles containing
  the pinned live-browser helper, dependencies, licenses, and usage skill.

### Fixed

- Update the pinned Go toolchain to 1.27.2 and `golang.org/x/net` to 0.60.0
  to address the release vulnerability scan.

## 0.1.0 - 2026-10-04

### Added

- Anchored Markdown and isolated HTML review, read-only website snapshots, and
  live Chromium evidence capture.
- Cloop-managed Codex, Claude Code, and Pi review children; typed and voice
  comments, scoped proposals, conflict checks, durable resume, and bounded handoffs.
- Light and dark themes, keyboard submission, optional dictation on selection,
  and configurable Codex scheduling tiers.
- Explicit live-tab selection, masked screenshots, bounded metadata recording,
  and detached historical review without website writes.
