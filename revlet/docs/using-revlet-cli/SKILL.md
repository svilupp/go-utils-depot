---
name: using-revlet-cli
description: Use Revlet to edit and compare Markdown or HTML drafts, annotate TOML and YAML settings, collect annotations and ratings, or review websites and live Chromium tabs. Covers File Edit, the inbox, Tailscale sharing, and saved handoffs.
---

# Using Revlet CLI

Revlet opens a private browser review where the user annotates documents, rates batch items, or iterates with an AI reviewer. The calling agent waits for the final handoff. The shared inbox keeps pending reviews available if the caller exits.

## Choose the review mode

| Need | Command | Write boundary |
|---|---|---|
| User reviews files via Tailscale | `revlet annotate plan.md prototype.html --tailscale --no-browser` | Share the HTTPS review link. Originals stay read-only. |
| Review configuration settings | `revlet annotate review.toml deploy.yaml jobs.yml --export notes.json` | Select source rows or list items to annotate. Finish exports notes and preserves the originals. |
| Annotate tasks or rate generated outputs without AI | `revlet annotate task-a.md task-b.md` | Originals stay read-only |
| Edit drafts or ask for proposals in **File Edit** mode | `revlet design.md prototype.html` | **Finish & apply** writes the current drafts to the selected originals |
| Review saved server HTML with scripts and linked assets | `revlet website https://example.com` | Saved snapshot stays read-only |
| Review an existing tab with a signed-in session or unsaved state | `revlet live --session <browserpilot-session>` | Captures evidence from a borrowed tab; no site edits or automated site actions by the reviewer |

File Edit shares one AI conversation across the selected files. Annotation batches scope optional AI conversations to each item. Use `revlet resume <id>` to continue a saved review. For snapshots and live Chromium attachment, read [website modes](references/websites.md).

## Prepare assets when needed

Existing artifacts need no template or reformatting. If asked to create an artifact, write it into the user's working directory before launching Revlet; do not edit the skill's templates in place.

- Use [authoring principles](references/authoring.md) for decision-first prose and useful visuals.
- Use [format patterns](references/formats.md) for Markdown anchors, Mermaid and interactive HTML.
- For [TOML and YAML](references/annotation.md#review-toml-and-yaml-settings), pass the original file directly to `revlet annotate`. Use a sanitized copy if it contains sensitive settings. Keep the filename extension so Revlet can select the reader.
- Start from the [proposal template](assets/proposal.md) or [HTML brief template](assets/brief.html) when useful.

Keep the user's existing structure and voice unless the requested review calls for a change. Files must be UTF-8 regular files, at most 15 MiB each. Revlet treats HTML documents as trusted and runs their JavaScript in an isolated frame. Relative scripts, stylesheets and images can load from the document's directory and subdirectories.

## Preflight and parent conversation

Human annotation with the default `none` follow-up policy skips provider setup. For batch fields, manifests, navigation, and exports, read [the annotation workflow](references/annotation.md).

Run `revlet check` before a long AI-assisted review; add `--live` for live-browser prerequisites. These checks make no model turn. Use `revlet schema` and command `--help` for the installed CLI's detailed contract.

With `driver = "auto"`, Revlet detects Codex, Claude Code or Pi and forks the caller's conversation into a separate review child. If a saved config pins another driver, use `--driver auto` deliberately. Never guess a parent session ID or resume the parent directly.

- If detection cannot identify the parent, supply a verified `--parent <session-id>`.
- Pi requires the full session UUID. Revlet's optional `pi/revlet-session.ts` extension exports `REVLET_PI_SESSION_ID` to Pi shell commands; verify detection with `revlet check`.
- Claude can export its session ID through the `revlet claude-env-hook` SessionStart hook; otherwise supply a verified parent explicitly.
- Use `--standalone` only when an isolated review is intended, not as a silent workaround for missing parent context. A plain shell without caller markers defaults to standalone Codex.

```sh
revlet check
revlet design.md api.md
revlet --driver claude --parent "$CLAUDE_SESSION_ID" prototype.html
revlet --standalone design.md
```

All reviewer model turns require compatible Cloop read-only capabilities. If checks fail, fix the reported configuration, authentication or Cloop mismatch; do not bypass Revlet with an unsafe direct model invocation. `revlet init` configures private settings; never put credentials in artifacts or handoffs.

## Run and wait

Start the review and let the command runner yield once stderr prints the review ID, `revlet: browser`, and `revlet: inbox`. Retain the CLI handle when the task needs the final stdout handoff. `--no-browser` prints the links without opening a tab. The handoff is capped at 8,000 bytes, including when using `--json`.

The first review starts the inbox daemon on `127.0.0.1:38743`. Open the private inbox link or click **Inbox** in an owner review. Use the files and submitting folder to find the request, then choose **Open**. Keep the owner link private. It can list and dismiss every pending review.

**Waiting** includes pending requests after the CLI stops. Use **All**, **Finished**, or **Dismissed** to find saved requests. **Sort** orders the view by name or submission date. **Group by repo** keeps each repo's worktrees together. Finish and Dismiss return to the same view. **View handoff** reads the saved result of a finished review.

Use `revlet inbox list` to get waiting review IDs, passes, and any batch item IDs as JSON. Pass the selected ID and pass to `revlet inbox dismiss <id> --pass <number>`. To select a batch, preview it with `revlet inbox dismiss --all --dry-run` and pass the chosen pairs as `revlet inbox dismiss <id/pass>...`. On exit status 1, read any `failed` entries before retrying their passes.

Use **Preview** to see the current file at its recorded path, including after dismissal. HTML remains interactive. TOML and YAML appear as plain text. Use **Open** for the saved review and its formatted configuration reader. File Edit shows its current draft. If the file moved or was deleted, Preview shows the recorded path and an error. If two requests have the same title, compare their review IDs and export names.

The user selects a subject, comments, and sends with Cmd/Ctrl+Enter. Annotation mode saves notes and item judgments; AI-assisted modes also show replies and any permitted proposals. Voice is optional. Leave Send and Finish to the user unless explicitly asked to operate them.

In an active File Edit review, Cmd/Ctrl+click a rendered Markdown block or choose its pencil to open its raw source. If Revlet cannot isolate the block, the same action opens the whole file. Use **Edit source** for a whole Markdown or HTML file. Enter or **Save & close** saves to `work/` without a reviewer call. Shift+Enter inserts a newline. Click outside before submission to discard the buffer.

Use the toolbar arrows to undo the last draft change or redo the last undo for the open file. **Changes** beside the file name shows recent diffs and can restore either side of a retained edit. **View change** in a reviewer reply opens its diff. Reopening the pending pass restores its history and protected predecessor. [Markdown and HTML patterns](references/formats.md)

Codex AI reviews show **Speed** in the header: **Default**, **Fast**, or **Ultrafast**. The requested tier persists across resume and applies to later turns without changing reasoning effort. Annotation-only reviews hide the selector because no AI review turns run. Cloop checks the local Codex catalog before starting a turn and downgrades a known unsupported tier from Ultrafast to Fast to Default. It does not retry a turn that may have run. Unknown models or stale cached metadata leave the choice to Codex; a requested tier does not prove delivered speed. An installed Cloop update takes effect in new server processes; an already-running shared server uses its loaded version until restarted.

Finish returns owner pages to the inbox and shows a completion dialog for shared links. **Dismiss** closes one request. **Dismiss all** closes the waiting requests shown on the page after confirmation. Waiting callers exit with status 1, and saved feedback stays in review history.

- In File Edit mode, **Finish & apply** checks original hashes, takes artifact locks, and applies the current drafts. Wait for Finish before editing the selected originals.
- **Finish review** in annotation, website, and live modes saves the handoff and keeps inputs read-only. Annotation batches also write the requested `--export` file.
- **Ctrl-C** stops the CLI wait and leaves the review open. Saved feedback survives a daemon restart.

## Share a review over Tailscale

Pass `--tailscale` when creating or resuming the review. Keep the source machine awake. Tailscale MagicDNS, HTTPS certificates, and a tailnet policy that permits the viewing device are required. Revlet serves HTTPS on the assigned tailnet IP. It runs `tailscale up` for a disconnected client and can open the Tailscale app on macOS if needed.

Send the full `.ts.net` review URL from `revlet: browser`. It grants access to that review, including raw source and draft editing in an active File Edit pass. The remote owner inbox can see all pending rows and can open reviews enabled with `--tailscale`. Dictation requires voice configuration via `revlet init` and microphone permission for the HTTPS site.

## Consume the handoff and recover

Read the returned handoff and any annotation export before continuing the calling task. Inspect changed files after a File Edit review. If a wait was interrupted, use `revlet inbox status <id> --pass <number>` to check that pass. Read its `full_review` path when available. When it includes `export_sha256`, verify the export before using it because a later pass can replace the file. `revlet show <id>` reads the latest completed handoff.

```sh
revlet list                       # saved review IDs and status as JSON
revlet resume <id>                # reopen and wait for a handoff
revlet resume <id> --tailscale    # reopen over HTTPS
revlet show <id>                  # retrieve the latest completed handoff
```

Resume starts the inbox daemon if needed and reuses the saved driver, model, and child conversation. Resuming a finished or dismissed review opens another pass. Live reviews resume detached by default. See [website modes](references/websites.md).

Run `revlet daemon restart` on the host to start or restart the local daemon. After `revlet self update` (needs `eget`; replaces only the binary), restart the daemon so it runs the new binary. For Live upgrades, extract the full archive to update `browser/` too. For existing tailnet links, run `revlet daemon restart --tailscale` and reload the same URL.

If applying proposals reports a conflict, inspect the originals and saved review state rather than overwriting concurrent changes. Multi-file application is not a cross-file transaction: an I/O failure can leave some files applied. Durable `before/`, `after/`, `work/`, transcript and handoff data live under `$XDG_STATE_HOME/revlet/reviews` (default `~/.local/state/revlet/reviews`).

`revlet clean` removes disposable cache. Use `clean --reviews` when the user asks to delete eligible inactive history. Pending inbox requests are kept.

## Batch annotation details

Use `revlet inbox note <id> 'Overall comment' --pass <number> --revision <revision> --item <item-id>` to save an item's overall comment from the terminal. Take the pass and revision from `inbox status`. For a single-item batch, omit `--item`.

Read [the annotation workflow](references/annotation.md) for custom enums, item notes, supporting artifacts, optional follow-ups, and JSON or CSV export. Leave the browser open until save confirmation and consume the retained export before continuing the calling task.
