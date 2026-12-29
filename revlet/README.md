# Revlet

Review Markdown, HTML, TOML, YAML, website snapshots, or live Chromium tabs in a
browser. Annotate and rate document batches without an AI provider, edit drafts
directly, or discuss selected artifacts with an AI reviewer through Cloop. The shared inbox keeps pending
reviews available after the calling command exits.

Release `revlet/v0.7.0`.

## Install

For annotation, file reviews, and website snapshots, install the binary:

```sh
eget svilupp/go-utils-depot --tag 'revlet/' --file 'revlet' --to ~/.local/bin
revlet --version
```

On Windows, select `--file 'revlet.exe'`.

Live Chromium review also needs the bundled helper. Download your platform archive
from the [releases page](https://github.com/svilupp/go-utils-depot/releases), verify
it against `checksums.txt`, and extract the complete archive into a dedicated
directory. Keep `browser/` next to the executable and add that directory to `PATH`.
The binary-only eget installation does not install these companion files.

Archives include the pinned BrowserPilot helper, dependency hashes, licenses,
configuration example, usage skill, and optional Pi session extension. Live review
requires Node 22+; annotation and file review do not require Node.

For Live review, update using the complete archive so `browser/` and the executable come from the same release. Binary-only users can run `revlet self update` with `eget` on `PATH`. After either upgrade, run `revlet daemon restart`, or `revlet daemon restart --tailscale` to restore tailnet access.

## Quick start

```sh
revlet annotate answer-a.md answer-b.html \
  --ordered-enum 'quality=reject,needs-work,strong' \
  --selectable --export judgments.json
revlet resume <review-id>
revlet export <review-id> --format csv --out judgments.csv
```

Typed annotation needs no Cloop, parent conversation, or model credentials.
Each file becomes one item; a manifest can group supporting documents. Inputs
remain read-only. Ratings and notes persist before optional AI follow-ups.
See [batch annotation](docs/using-revlet-cli/references/annotation.md).

## Review TOML and YAML

```sh
revlet annotate review.toml deploy.yaml jobs.yml --export notes.json
```

Choose a file from the batch index. Sections stand out, simple inline lists show one item per line, and long values wrap. The reader preserves comments and authored line breaks. In a double-quoted value, `"build\nship"` appears on two lines. The literal `'build\nship'` stays on one.

Select a row or list item to see the filename and original line in the comment box. Items from one inline list share a source line. **Finish review** exports the notes with source excerpts and hashes. Typed notes work without a model, and the originals stay unchanged.

Files over 1 MiB or 16,384 lines and files that fail to parse use wrapped source text. Above 16,384 lines, the comment box shows the selected range. Revlet withholds files containing a known application credential. Use sanitized copies to keep other sensitive settings out of reviews and exports. [Configuration review details](docs/using-revlet-cli/references/annotation.md#review-toml-and-yaml-settings)

## Review inbox

The first review starts the inbox daemon on `127.0.0.1:38743`. Use the
private link printed as `revlet: inbox` or click **Inbox** in an owner review.

**Waiting** shows requests that need a decision. Switch to **All**,
**Finished**, or **Dismissed** to find saved requests. **Sort** orders them by
name or submission date. **Group by repo** keeps worktrees from the same
repository together.

Select **Open** to continue a review or **View handoff** to read a finished
result. For TOML and YAML, **Preview** shows the current file as plain text,
while **Open** shows the retained copy in the configuration reader.
**Preview** opens the current Markdown or HTML file at its recorded
path in a read-only view. HTML previews run the document’s JavaScript in
an isolated frame. For requests with the same title, compare their review
IDs and any export names shown.

Finish and Dismiss keep the current inbox view. **Dismiss** closes one request;
**Dismiss all** closes the waiting requests shown after confirmation. Waiting
callers receive exit status `1`. Saved feedback stays in review history.

From a terminal, `revlet inbox list` prints waiting reviews as JSON,
`revlet inbox status <id> --pass <n>` reads one pass, `revlet inbox dismiss`
closes selected passes (`--all --dry-run` previews a batch), and
`revlet inbox note` saves an annotation item's overall comment.

Ctrl-C stops the CLI from waiting. The review remains available in the inbox.
Saved notes, ratings, and snapshots survive a daemon restart. Use
`revlet list` to find a review ID, `revlet resume <review-id>` to reopen the
review, or `revlet show <review-id>` to read its latest completed handoff.
`revlet daemon restart` starts or restarts the inbox without a review ID; add
`--tailscale` to restore HTTPS access for existing review and inbox links.

## Review over Tailscale

Enable MagicDNS and HTTPS certificates in Tailscale. Connect both devices to
the same tailnet and grant the viewer access through its policy.

```sh
revlet annotate answer-a.md answer-b.html --tailscale --no-browser
revlet resume <review-id> --tailscale --no-browser
```

Keep the source machine awake. Share the full HTTPS URL printed as
`revlet: browser` with the intended reviewer. That link grants access to one
review. Keep the `revlet: inbox` link private because it can list and dismiss
pending requests. Pass `--tailscale` when resuming a review for HTTPS access.
Remote dictation needs microphone permission for the site and transcription
configuration through `revlet init`.

## AI-assisted review

Install a compatible `cloop` executable separately and authenticate the selected
Codex, Claude Code, or Pi CLI. All reviewer turns require Cloop's `read-only-v1`,
`driver-session-id-v1`, `final-message-v1`, and selected-driver fork capability.
Codex additionally requires `codex-service-tier-v1`; screenshot review requires
`codex-images-v1`.

```sh
revlet check
revlet design.md prototype.html
revlet website https://example.com --standalone
revlet annotate answer.md --follow-up manual
```

Revlet detects a calling agent and forks a separate review child when a verified
parent ID is available. A plain shell defaults to standalone Codex. Use
`--parent <verified-session-id>` when detection needs help, or `--standalone` when
an isolated review is intended. Resume preserves the saved conversation.

Revlet reuses a compatible local Cloop server or starts a private instance.
`revlet init` creates private configuration; [revlet.example.toml](revlet.example.toml)
shows its fields. Driver authentication stays with the installed CLIs. Voice is
optional and requires transcription credentials; audio goes to that service.

## File Edit

`revlet file.md page.html` opens a File Edit review. Cmd/Ctrl+click a rendered
Markdown block, or choose its pencil, to edit its raw source; **Edit source**
opens the whole Markdown or HTML file. Enter or **Save & close** saves the
working draft without calling the reviewer, and Shift+Enter inserts a newline.

**Changes** beside the file name shows up to ten recent diffs per file from
human edits, reviewer edits, Undo, Redo, and Restore. Restore either side of a
retained diff, or use the toolbar to undo or redo the last draft change. History
survives reload and resume of a pending pass. **Finish & apply** checks the
original hashes and writes the current drafts; an interrupted Finish can be
resumed from the saved targets. An active File Edit link, including one shared
over Tailscale, grants raw source and draft editing.

For Codex review turns, use the header **Speed** control to choose Default,
Fast, or Ultrafast. The choice applies to later turns and persists on resume.

## Commands

| Command | Purpose |
| --- | --- |
| `annotate` | Human notes, custom enums, ratings, selection, and optional AI follow-ups |
| `export` | Export saved judgments as JSON on stdout or write a JSON or CSV file |
| `revlet file.md page.html` | File Edit: draft editing, diffs, and optional AI proposals |
| `website` | Read-only anonymous server-HTML snapshot |
| `live` | Read-only evidence from an explicitly selected local Chromium tab |
| `resume`, `list`, `show` | Reopen a review, list saved status, or read the latest handoff |
| `inbox` | List, inspect, or dismiss inbox passes and save overall comments |
| `daemon restart` | Start or restart the inbox daemon |
| `diagnostics` | Export typed operation logs and count-only summaries |
| `check`, `init`, `schema`, `version` | Setup and machine-readable discovery |
| `clean` | Remove disposable cache. Add `--reviews` to include eligible inactive reviews. |

Use `--help` on each command for flags. Live setup and limitations are in
[live-browser.md](docs/live-browser.md).

## Review and data boundaries

Select a block or evidence card, enter a comment, and press **Send** or
**Cmd/Ctrl+Enter**. Dictation is optional. **Finish & apply** checks the original
files before applying the current drafts. **Finish review** saves the handoff in
annotation, website, and live modes. Those modes keep the originals read-only.

Use **Zen** in the header for full-width reading. **Exit Zen** or **Escape**
restores the controls and drafts. Finish returns the owner to the inbox and
shows a completion dialog on shared review pages.

Documents and replacement artifacts have a 15 MiB limit per file. Large documents
load in pages. HTML previews run author scripts in an isolated frame. Only
review trusted HTML. Use Live mode to inspect a signed-in or already rendered page.

The inbox listens on loopback by default. `--tailscale` adds an HTTPS listener
on the assigned tailnet IP. Review IDs, links, and progress go to stderr.
The final `REVIEW_COMPLETE` handoff or `--json` receipt goes to stdout and
is capped at 8,000 bytes. `show` prints the full saved handoff.

Configuration defaults to `~/.config/revlet/config.toml` with mode `0600`.
The inbox ledger lives at `~/.local/state/revlet/inbox.sqlite`. Snapshots,
notes, transcripts, and handoffs persist under `~/.local/state/revlet/reviews`.
Disposable cache uses `~/.cache/revlet`. XDG overrides are supported.
Diagnostics contain operation metadata and counts. Exports and retained review
data can contain the reviewed material.

Multi-file application uses one atomic replacement per file and can partially
complete after an I/O failure. Inspect saved state before retrying a conflict.
Never concurrently edit originals during an assisted review.

See [CHANGELOG.md](CHANGELOG.md) and the
[usage skill](docs/using-revlet-cli/SKILL.md), including its references and templates.
