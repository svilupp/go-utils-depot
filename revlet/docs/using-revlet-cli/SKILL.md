---
name: using-revlet-cli
description: Use Revlet to show files over Tailscale, review Markdown, HTML, or live Chromium tabs, and collect annotations or ratings. Covers the shared inbox, optional AI assistance, website snapshots, and retrieving the handoff.
---

# Using Revlet CLI

Revlet opens a private browser review where the user annotates documents, rates batch items, or iterates with an AI reviewer. The calling agent waits for the final handoff. The shared inbox keeps pending reviews available if the caller exits.

## Choose the review mode

| Need | Command | Write boundary |
|---|---|---|
| User reviews files via Tailscale | `revlet annotate plan.md prototype.html --tailscale --no-browser` | Share the HTTPS review link. Originals stay read-only. |
| Annotate tasks or rate generated outputs without AI | `revlet annotate task-a.md task-b.md` | Originals stay read-only |
| Review existing or newly authored files | `revlet design.md prototype.html` | Only Finish & apply writes proposals to the selected originals |
| Review anonymous server HTML | `revlet website https://example.com` | Saved snapshot stays read-only; no website writes |
| Review an existing authenticated or client-rendered page | `revlet live --session <browserpilot-session>` | Captures evidence from a borrowed tab; no site edits or automated site actions by the reviewer |

Ordinary assisted file review shares one conversation across files. Annotation batches scope optional AI conversations to each item. Use `revlet resume <id>` to continue a saved review. For snapshots and live Chromium attachment, read [website modes](references/websites.md).

## Prepare assets when needed

Existing artifacts need no template or reformatting. If asked to create an artifact, write it into the user's working directory before launching Revlet; do not edit the skill's templates in place.

- Use [authoring principles](references/authoring.md) for decision-first prose and useful visuals.
- Use [format patterns](references/formats.md) for Markdown anchors, Mermaid and self-contained HTML constraints.
- Start from the [proposal template](assets/proposal.md) or [HTML brief template](assets/brief.html) when useful.

Keep the user's existing structure and voice unless the requested review calls for a change. Files must be UTF-8 regular files, at most 15 MiB each. HTML previews disable author scripts, event handlers and external stylesheets; use inline styles and native interactions, or use live mode for a running application.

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

Use **Preview** to see the current file at its recorded path in a read-only view, including after dismissal. If the file moved or was deleted, the preview shows the recorded path and an error. If two requests have the same title, compare their review IDs and export names to identify the intended request.

The user selects a subject, comments, and sends with Cmd/Ctrl+Enter. Annotation mode saves notes and item judgments; AI-assisted modes also show replies and any permitted proposals. Voice is optional. Leave Send and Finish to the user unless explicitly asked to operate them.

Codex AI reviews show **Speed** in the header: **Default**, **Fast**, or **Ultrafast**. The requested tier persists across resume and applies to later turns without changing reasoning effort. Annotation-only reviews hide the selector because no AI review turns run. Cloop checks the local Codex catalog before starting a turn and downgrades a known unsupported tier from Ultrafast to Fast to Default. It does not retry a turn that may have run. Unknown models or stale cached metadata leave the choice to Codex; a requested tier does not prove delivered speed. An installed Cloop update takes effect in new server processes; an already-running shared server uses its loaded version until restarted.

Finish returns owner pages to the inbox and shows a completion dialog for shared links. **Dismiss** in the inbox closes the request with exit status 1 for any waiting caller. Saved feedback stays in review history.

- **Finish & apply** checks original hashes, takes artifact locks, and applies file proposals. Wait for Finish before editing the selected originals.
- **Finish review** in annotation, website, and live modes saves the handoff and keeps inputs read-only. Annotation batches also write the requested `--export` file.
- **Ctrl-C** stops the CLI wait and leaves the review open. Saved feedback survives a daemon restart.

## Share a review over Tailscale

Pass `--tailscale` when creating or resuming the review. Keep the source machine awake. Tailscale MagicDNS, HTTPS certificates, and a tailnet policy that permits the viewing device are required. Revlet serves HTTPS on the assigned tailnet IP. It runs `tailscale up` for a disconnected client and can open the Tailscale app on macOS if needed.

Send the full `.ts.net` review URL from `revlet: browser`. It grants access to that review. The remote owner inbox can see all pending rows and can open reviews enabled with `--tailscale`. Dictation requires voice configuration via `revlet init` and microphone permission for the HTTPS site.

## Consume the handoff and recover

Read the returned handoff and any annotation export before continuing the calling task. Inspect changed files after an assisted edit. Use `revlet list` to check status after an error, dismissal, or interruption. If the review finished while the caller was away or stdout was truncated, use `revlet show <id>` for the full handoff.

```sh
revlet list                       # saved review IDs and status as JSON
revlet resume <id>                # reopen and wait for a handoff
revlet resume <id> --tailscale    # reopen over HTTPS
revlet show <id>                  # retrieve the latest completed handoff
```

Resume starts the inbox daemon if needed and reuses the saved driver, model, and child conversation. Resuming a finished or dismissed review opens another pass. Live reviews resume detached by default. See [website modes](references/websites.md).

If applying proposals reports a conflict, inspect the originals and saved review state rather than overwriting concurrent changes. Multi-file application is not a cross-file transaction: an I/O failure can leave some files applied. Durable `before/`, `after/`, `work/`, transcript and handoff data live under `$XDG_STATE_HOME/revlet/reviews` (default `~/.local/state/revlet/reviews`).

`revlet clean` removes disposable cache. Use `clean --reviews` when the user asks to delete eligible inactive history. Pending inbox requests are kept.

## Batch annotation details

Read [the annotation workflow](references/annotation.md) for custom enums, item notes, supporting artifacts, optional follow-ups, and JSON or CSV export. Leave the browser open until save confirmation and consume the retained export before continuing the calling task.
