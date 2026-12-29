# Changelog

## 0.7.0 - 2026-12-14

- Read TOML and YAML in a single scrolling view. Section headings stand out, simple inline lists show one item per line, and multiline text keeps its line breaks. Long values wrap on narrow screens.
- Select a row or list item to annotate its original source line. The composer shows the filename and line range. Notes keep the source excerpt and hash through resume and export. Replies to older threads keep their original context.
- Keep large or unparseable configurations reviewable as wrapped source text. Above 16,384 lines, each annotation covers a group of consecutive lines. Revlet withholds configurations containing a known application credential and skips AI review when it cannot complete the check.

## 0.6.4 - 2026-12-13

To get the Live click fix, update using the complete archive so `browser/` and the executable come from the same release. Binary-only users can run `revlet self update` with `eget` on `PATH`. After either upgrade, run `revlet daemon restart`, or `revlet daemon restart --tailscale` to restore tailnet access.

- Run JavaScript in trusted HTML previews across File Edit, annotation, Inbox Preview, and website reviews. Local files can load scripts, modules, stylesheets, and images from their folder and subfolders. Website previews resolve assets against the final URL after redirects.
- Keep keyboard focus on interactive controls and reconnect annotations when a preview reloads. Scripts can trigger clicks without changing the reviewer's selection or starting dictation.
- Restore ordinary mouse clicks in Live mode when attaching to a tab, choosing **Browse normally**, or pressing Escape.
- Keep **Load more** working when two requests for the same document finish together.

## 0.6.3 - 2026-12-10

- Add `revlet self update`. It installs the latest release from `svilupp/go-utils-depot` over the running binary with `eget`, checking the new binary with `--version` before and after the swap. On any failure the current binary is kept or restored, and the error says whether it changed. Only the binary is replaced; the `browser/` companion files are not. After an update, run `revlet daemon restart` so the shared inbox daemon uses the new binary. `--json` adds a `restart_hint` field.

## 0.6.2 - 2026-12-07

- Add `revlet daemon restart` to start or restart the inbox without a review ID. Pass `--tailscale` to restore HTTPS access through existing review and inbox links.

## 0.6.1 - 2026-12-03

- Resume an interrupted Finish from the saved draft targets. Revlet freezes edits during recovery and publishes the handoff after it verifies the originals.
- Check a lost Save, Undo, Redo, or Restore acknowledgement after Finish or resume. Use **Recover draft** to reopen or copy a parked buffer in the same tab.
- Bind notes and dictation to the Markdown or HTML revision selected in the browser. A moved source target can leave a saved note waiting for reselection.
- Keep Finish and editor controls reachable on narrow or zoomed screens. Preserve the editor during selection drags, restore focus to a valid target, and open the full Markdown file when a block owns hidden link definitions.

## 0.6.0 - 2026-12-03

- File Edit shows up to ten recent diffs per file, with links from reviewer replies. History survives reload and resume of a pending review.
- Open raw Markdown from a rendered block with Cmd/Ctrl+click or its pencil. One action opens the whole file if the block source is ambiguous. Toolbar **Edit source** opens the whole Markdown or HTML file. Cmd/Ctrl+click in the isolated HTML preview also opens the whole file.
- Press Enter or choose **Save & close** to save the working draft without calling the reviewer. Shift+Enter inserts a newline. Clicking outside before submission discards the buffer. **Finish & apply** checks original hashes and applies the current drafts.
- Undo the last draft change or redo the last undo for the current file. **Changes** records human and reviewer edits, Undo, Redo, and Restore. Restore either side of a retained diff, or use the toolbar to recover the immediate predecessor even if its diff was evicted.
- Keep the Finish button fully visible on phone-width reviews.

## 0.5.2 - 2026-12-02

- Add **Dismiss all** to close the waiting reviews shown in the inbox after confirmation.
- Add CLI commands to list and dismiss inbox requests and save an annotation item's overall comment.
- Read exact inbox passes, preview and apply selected dismissal batches, and guard note saves by revision.
- Name the default AI-assisted file workflow **File Edit** in CLI help and the Revlet skill.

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
