---
name: linear-cli
description: Interact with Linear via the `linear` Go CLI — fetch/create/update issues (including team override and point estimate), list issues by label/state/assignee, create/list/get/edit/delete/upsert comments, list teams/projects/labels/users, create projects, and read viewer identity across multiple workspaces with profile-based auth, workspace mutation guards, and structured `--error-json` errors. Use when an agent needs to read or modify Linear tickets, epics/projects, or workpad comments without touching the GraphQL API directly.
---

# Linear CLI

`linear self update` requires `eget` on `PATH` and returns JSON. The command runs without a profile or API key.

Single-binary Go CLI (`linear`) for the Linear API. Profile-driven, multi-workspace, with a workspace guard that refuses cross-workspace mutations and a `--error-json` envelope on stderr for agent consumption.

## When to Use

- **Read a ticket** by identifier or URL (`ENG-123`, `https://linear.app/.../issue/ENG-123/...`)
- **List issues** by label / state / assignee / team / created-date with cursor pagination (`issues list`); the team and created-date filters also support analytical reports
- **Create / update** issues (title, description, parent, labels, state, priority, assignee, `--team`, `--estimate`)
- **Discover** teams, projects, labels, and users (`teams list`, `projects list`, `labels list`, `users list`)
- **Create a project** (an epic-level grouping) with `project create`
- **Comments**: create, list, get, edit in place, delete, upsert (use this instead of `curl`-ing `api.linear.app/graphql`)
- **Idempotent workpad updates**: prefer `comment upsert --marker` over list+edit; the marker is auto-prepended so the next call edits in place
- **Multi-workspace**: switch via `--profile <name>` or `LINEAR_PROFILE`
- **Inside an orchestrated run**: always pass `--profile` and `--error-json` so the orchestrator can route errors
- **Agent provenance**: comment reads expose CLI-verified `agentAuthored`; do not infer authorship from the shared Linear user

## First Move

```bash
# Profile resolution order: --profile > LINEAR_PROFILE > default_profile in config
linear profile show                     # what am I configured for
linear --profile work get DEMO-14 -s     # quick sanity read

# Read
linear get ENG-123 -s                   # summary to stdout
linear get ENG-123 --json               # full JSON to stdout
linear get ENG-123 --field parent.identifier

# Comment workflow (workpad pattern)
linear comment list DEMO-15 --json --filter-prefix "## Review Workpad" \
  | jq -r '.[0].id' \
  | xargs -I{} sh -c 'cat workpad.md | linear comment edit {} --body-file -'
```

## Quick Reference

| Task | Command |
|------|---------|
| Show active profile | `linear profile show` |
| Show specific profile | `linear profile show <name>` |
| Show profile as YAML | `linear profile show [name] --output yaml` |
| List profiles | `linear profile list` |
| Read ticket (file) | `linear get ENG-123` (saves `logs/linear_ENG-123.json`) |
| Read ticket (stdout) | `linear get ENG-123 --json` |
| Read one field | `linear get ENG-123 --field parent.identifier` (any dotted JSON path) |
| Create issue | `linear create "Title" -d "body" --parent ENG-1 --label bug` |
| Update issue | `linear update ENG-123 --state QA --assignee me` |
| Clear parent | `linear update ENG-123 --clear-parent` |
| Clear all labels | `linear update ENG-123 --clear-labels` |
| Remove selected labels | `linear update ENG-123 --remove-label workflow:done` |
| Attach a label, creating it if missing | `linear update ENG-123 --label new-label --create-missing-labels` |
| Create comment | `linear comment create ENG-123 "ack"` |
| Upsert workpad comment | `linear comment upsert ENG-123 --marker "## Workpad" --body-file workpad.md --json` |
| List comments | `linear comment list ENG-123 --json --limit 50` |
| Filter comments by prefix | `linear comment list ENG-123 --json --filter-prefix "## Review"` |
| Filter by author | `linear comment list ENG-123 --author reviewer --json` |
| Comments since timestamp | `linear comment list ENG-123 --since 2026-05-24T10:00:00Z --json` |
| Exclude self in poll | `linear comment list ENG-123 --exclude-user <uuid> --json` |
| Get one comment | `linear comment get <uuid> --json` |
| Edit comment in place | `linear comment edit <uuid> --body-file workpad.md` |
| Edit from stdin | `cat body.md \| linear comment edit <uuid> --body-file -` |
| Delete comment | `linear comment delete <uuid> --yes` |
| List issues by label | `linear issues list --label workflow:active --json` |
| List issues paginated | `linear issues list --label workflow:active --json --cursor "..."` |
| List a frozen update window | `linear issues list --updated-since <RFC3339> --updated-before <RFC3339> --limit 10 --json` |
| Print viewer identity | `linear me --json` |
| Favorite an issue | `linear favorite add ENG-123` |
| Unfavorite an issue | `linear favorite remove ENG-123` |
| List your favorites | `linear favorite list --json` |
| Mark an issue as blocking another | `linear relate ENG-288 --blocks ENG-286` |
| Mark an issue as blocked by another | `linear relate ENG-286 --blocked-by ENG-288` (equivalent to the line above) |
| Mark issues as related | `linear relate ENG-288 --related ENG-300` |
| Mark an issue as a duplicate | `linear relate ENG-288 --duplicate-of ENG-290` |
| List an issue's relations | `linear relations ENG-288 --json` |
| Remove a relation | `linear relate ENG-288 --remove <relation-id>` (find the id via `linear relations`) |
| Create issue in a specific team | `linear create "Title" --team ENG` (overrides the profile's team_id; a `--state` name resolves against this team) |
| Set a point estimate | `linear create "Title" --estimate 5` / `linear update ENG-123 --estimate 3` (accepts values outside `{1,3,5,8}` with a warning) |
| Move an issue to another team | `linear update ENG-123 --team ENG` |
| List teams | `linear teams list --json` |
| List projects (optionally by team) | `linear projects list --team ENG --json` |
| List labels (optionally by team) | `linear labels list --team ENG --json` |
| List users (active only / all) | `linear users list --json` / `linear users list --all --json` |
| Create a project (epic) | `linear project create "Q3 Search Revamp" --team ENG --lead me` |

For canonical detail run `linear <cmd> --help` (do not duplicate it here).

## Profiles & Workspace Guard

Config lives at `~/.config/linear/config.yaml`:

```yaml
default_profile: personal
profiles:
  personal:
    api_key: ${LINEAR_API_KEY_PERSONAL}
    team_id: <uuid>
    project_id: <id>
    workspace_key: example-workspace
    agent_marker: linear-agent-... # generated by init; keep private
    stakeholders:
      reviewer: <user-uuid>
  work:
    api_key: lin_api_xxx
    team_id: <uuid>
    workspace_key: <work-org-key>
```

Resolution order: `--profile` flag > `LINEAR_PROFILE` env > `default_profile` field > sole profile (when only one is defined) > legacy `linear:` block.

**Workspace guard**: every mutation (`create`, `update`, `comment create/edit/delete`, `favorite add/remove`, `relate`) calls Linear once to confirm the api_key's organization matches the profile's `workspace_key`. On mismatch the request is aborted with `WORKSPACE_MISMATCH` before any write. Read commands (`get`, `comment list`, `comment get`, `favorite list`, `relations`) skip the guard.

Setup a profile interactively:

```bash
linear init --profile-name work
linear init --profile-name personal --api-key lin_api_xxx
LINEAR_API_KEY=lin_api_xxx linear init --non-interactive   # CI
```

`init` generates one unique `agent_marker` per profile. `profile show` reports
whether it is configured but never prints the value.

## Agent provenance

Use the CLI normally. Do not add a manual bot signature.

- Codex, Claude, and Pi calls are detected from harness environment markers
  and Linux process ancestry. Automated wrappers can use `LINEAR_CALLER=agent`.
- Agent comment create, edit, and upsert calls append an invisible HMAC stamp.
- `comment list --json` and `comment get --json` return
  `agentAuthored: true` only for a valid stamp on the current body, then hide
  the stamp from command output.
- Human edits invalidate the stamp, including edits under the same Linear user.

Use `LINEAR_CALLER=human` for an intentional human command inside a coding
harness. Never set it in an agent workflow. Use `LINEAR_CALLER=agent` only for
an automated wrapper the detector cannot identify.

## High-Signal Workflows

### Upsert a workpad comment (preferred over list+edit)

```bash
# First call creates; subsequent calls edit the same comment in place.
linear comment upsert DEMO-15 \
  --marker "## Review Workpad" \
  --body-file workpad.md --json
# => {"id":"<uuid>","created":true|false}
```

The marker is auto-prepended to `--body` / `--body-file` content when missing,
so the next upsert matches by prefix and edits instead of duplicating.

### Find the workpad comment by prefix → edit in place (manual flow)

```bash
COMMENT_ID=$(linear comment list DEMO-15 --json --filter-prefix "## Review Workpad" \
  | jq -r '.[0].id')
[ -n "$COMMENT_ID" ] && [ "$COMMENT_ID" != "null" ] || { echo "no workpad"; exit 1; }
linear comment edit "$COMMENT_ID" --body-file workpad.md
```

### Poll for new human comments

```bash
linear comment list DEMO-15 --json \
  --since 2026-05-24T10:00:00Z |
  jq '[.[] | select(.agentAuthored != true)]'
```

`--exclude-user` remains useful when the agent has a separate Linear account.
It cannot separate agent and human writes made through the same account.

### List actionable issues by label (cursor-paginated)

```bash
CURSOR=""
while :; do
  PAGE=$(linear issues list --label workflow:active --json ${CURSOR:+--cursor "$CURSOR"})
  echo "$PAGE" | jq -r '.issues[].identifier'
  CURSOR=$(echo "$PAGE" | jq -r '.cursor // empty')
  [ -z "$CURSOR" ] && break
done
```

For a durable incremental poll, freeze both timestamp bounds on the first page
and reuse them unchanged with every returned cursor. `--updated-since` is
exclusive, `--updated-before` is inclusive, and the CLI pins `orderBy:
updatedAt`. Do not advance a time watermark until the envelope returns a null
cursor; doing so can skip issues that share the last page's timestamp.

### Round-trip a comment body through a transform

```bash
linear comment get <uuid> --json \
  | jq -r .body \
  | sed 's/old/new/' \
  | linear comment edit <uuid> --body-file -
```

### Create an epic (project) with tickets under it

```bash
# 1. Resolve the team key/name once with `teams list` if unsure.
linear teams list --json

# 2. Create the project ('epic') scoped to that team.
PROJECT_ID=$(linear project create "Q3 Search Revamp" --team ENG --lead me --json | jq -r .id)

# 3. Create tickets in the project, with an estimate.
linear create "Migrate ingestion" --team ENG --project "$PROJECT_ID" --estimate 5 --json
linear create "Backfill index" --team ENG --project "$PROJECT_ID" --estimate 3 --json
```

`--team` on `create`/`update` always overrides the profile's default team,
and any `--state` name passed alongside it (e.g. `Triage`) resolves against
that team, not the profile's team. `--estimate` accepts the common
`{1,3,5,8}` scale; other positive integers are accepted with a stderr
warning rather than rejected, since teams can configure their own scale.

### Find your last comment by author → edit

```bash
COMMENT_ID=$(linear comment list ENG-123 --author reviewer --json \
  | jq -r 'sort_by(.createdAt) | reverse | .[0].id')
linear comment edit "$COMMENT_ID" --body "follow-up"
```

### Bulk-delete throwaway test comments

```bash
linear comment list ENG-123 --json --filter-prefix "TEST:" \
  | jq -r '.[].id' \
  | while read id; do linear comment delete "$id" --yes; done
```

### Capture comment ID at creation time

```bash
ID=$(linear --profile personal --error-json comment create DEMO-15 "TEST" --json | jq -r .id)
linear --profile personal --error-json comment edit "$ID" --body "TEST edited"
```

### Create issue → assign → set state → comment

```bash
ID=$(linear create "Bug: login fails" -d "repro..." --parent ENG-1 --label bug --json \
  | jq -r .identifier)
linear update "$ID" --assignee reviewer --state "In Progress"
linear comment create "$ID" "started"
```

### Cross-workspace read (without changing default)

```bash
linear --profile work get DEMO-14 -s
LINEAR_PROFILE=work linear comment list DEMO-14 --json
```

## Error Handling

Use `--error-json` on every agent invocation. Errors go to **stderr** as a stable envelope; stdout stays clean for jq.

```json
{
  "status": "error",
  "code": "ISSUE_NOT_FOUND",
  "message": "issue DEMO-99999 not found in workspace \"example-workspace\" (profile \"personal\").\n...",
  "details": {"identifier": "DEMO-99999", "profile": "personal", "workspace_key": "example-workspace"}
}
```

Exit code is non-zero (e.g. `3` for not-found). Branch on `code`, not `message`.

| Code | Meaning | Agent action |
|------|---------|--------------|
| `WORKSPACE_MISMATCH` | profile's `workspace_key` ≠ api_key's org | **STOP** — fix profile config; never retry, never override |
| `UNAUTHORIZED` / auth failures | api_key invalid or revoked | **STOP** — prompt user to re-init profile |
| `ISSUE_NOT_FOUND` | identifier doesn't exist in this workspace | STOP — likely wrong `--profile` |
| `RATE_LIMITED` | Linear API throttling | RETRY with backoff |
| `VALIDATION_ERROR` (exit 8) | bad input — see triggers below | **STOP** — fix the invocation; never retry as-is |
| `CONFIG_INVALID` (exit 5) | bad / missing config (e.g. no `default_profile` and multiple profiles) | **STOP** — fix `~/.config/linear/config.yaml`. |
| `INTERNAL` (exit 1) | unexpected error wrapped by the CLI | RETRY once, then escalate. |
| network / 5xx | transient | RETRY (bounded) |

`VALIDATION_ERROR` triggers:
- Invalid `--limit` (must be `>= 1`; `0` and negatives rejected)
- Invalid comment-id UUID format on `comment get/edit/delete`
- Empty stdin via `--body-file -`
- `--body-file <path>` doesn't exist
- Both `--body` and `--body-file` passed
- Neither `--body` nor `--body-file` passed when one is required

Capture both streams:

```bash
out=$(linear --error-json --profile work comment edit "$id" --body-file - 2> err.json) || {
  code=$(jq -r .code < err.json)
  case "$code" in
    WORKSPACE_MISMATCH|UNAUTHORIZED|ISSUE_NOT_FOUND) echo "STOP: $code"; exit 1 ;;
    RATE_LIMITED) sleep 5; retry ;;
    *) echo "unknown: $(cat err.json)"; exit 1 ;;
  esac
}
```

## DO / DON'T

**DO**
- Pass `--profile <name>` explicitly inside any orchestrator run; don't rely on the user's shell `default_profile`.
- Use `--error-json` for every agent-driven invocation and parse the envelope.
- Let the CLI add and remove provenance. Do not write a manual signature.
- Use `--body-file -` (stdin) for multi-line comment bodies — avoids shell-quoting bugs and temp files.
- Use `comment list --filter-prefix` + `comment edit` to update workpad comments in place (no duplicate posts).
- Use `--field <path>` on `get` when you only need one value — cheaper than piping through jq.
- Use `--dry-run` on `create` / `update` to preview the resolved request before mutating.
- Capture new comment IDs at creation time with `comment create ... --json` instead of re-listing.
- Validate user-provided comment IDs are UUIDs before invoking the CLI — the CLI catches them, but pre-checking saves a process spawn.

**DON'T**
- **Don't `curl https://api.linear.app/graphql` directly** — leaks `LINEAR_API_KEY` in process listings, bypasses the workspace guard, and skips the structured error envelope.
- **Don't omit `--profile` in an orchestrated run** — the active profile depends on the caller's environment and can silently flip to `personal`.
- **Don't set `LINEAR_CALLER=human` in an agent run**; it disables provenance and makes the write look like human input to pollers.
- **Don't override `WORKSPACE_MISMATCH`** — it means the api_key and `workspace_key` disagree; the only correct fix is re-running `linear init` for that profile.
- Don't paste comment bodies inline if they contain backticks, `$`, or newlines — use `--body-file` / `-f`.
- Don't `comment create` to "update" an existing workpad — find it via `--filter-prefix` and `comment edit` instead.
- Don't pipe empty content to `--body-file -` expecting the body to clear; the CLI refuses. Clearing a comment body is not supported; edit the body to a single space or marker instead.

## Agent Notes

- `comment list` filters (`--filter-prefix`, `--author`) run **client-side** after fetching `--limit` (default 50). Bump `--limit` if older comments may match.
- `comment edit` requires exactly one of `--body` or `--body-file`. `--body-file -` reads stdin.
- **Empty stdin on `--body-file -` is rejected** with `VALIDATION_ERROR` to prevent accidentally clearing a comment when an upstream pipeline produced nothing. Clearing a comment body is not supported (`--body ""` also errors); edit the body to a single space or marker instead.
- **Comment IDs are Linear UUIDs** (e.g., `11111111-1111-4111-8111-111111111111`). Don't try to address comments by index, position, or human label. `comment get/edit/delete` pre-validate the UUID format and fail fast with `VALIDATION_ERROR` (hint: use `comment list <issue> --json` to find IDs) rather than wasting a network call ending in `COMMENT_NOT_FOUND`.
- `comment delete` prompts unless `--yes` is passed. Always use `--yes` in scripts.
- `update` only changes fields you pass; state is never auto-applied — pass `--state` explicitly.
- `--assignee reviewer` resolves via the profile's `stakeholders` map first, then by name/email/UUID. `--assignee me` resolves to the api_key owner.
- `linear get` saves to `logs/linear_<ID>.json` by default. Use `-s` for summary-to-stdout, `--json` for raw JSON, `-o <path>` for custom path.
- `linear get` rejects combining `--summary` / `--json` / `--field` / `--output` — pick exactly one. (Enforced at `cmd/get.go:60-77`.)
- `--field` accepts arbitrary dotted JSON paths into the issue payload (e.g. `id`, `state.name`, `assignee.email`, `parent.identifier`) — not just `parent.identifier`.
- The legacy positional form `linear comment DEMO-15 "msg"` still works but new scripts should use `linear comment create DEMO-15 "msg"`.
- `comment upsert --marker M --body B` auto-prepends `M + "\n\n"` to `B` when `B` doesn't already start with `M`. This is what makes the next `upsert` find the same comment by prefix; do not double-include the marker in your body content.
- `comment list --since` is server-side (Linear's `comments(filter: {createdAt: {gt: ...}})`); `--exclude-user` is client-side. Both go through `ListCommentsFiltered` rather than `ListComments`.
- `issues list` **does** apply the active profile's configured team by default (same as every other command) unless `--all-teams` or `--team <key>` is passed — it is not an unfiltered, defaults-free query. Use `--cursor` from the previous page's `cursor` field for pagination (null means last page).
- `issues list --state-not <name>` (repeatable) excludes workflow states server-side via `nin`; mutually exclusive with `--state`. `--team <key>` (repeatable) filters by team key and overrides the profile's team; it is mutually exclusive with `--all-teams`. `--created-before` / `--created-after` filter by `createdAt` (RFC3339 or bare `YYYY-MM-DD`, treated as UTC midnight); `--created-before` is exclusive, `--created-after` is inclusive. Each `IssueSummary` also now carries `createdAt` and `team {id key name}`, enabling analytical reports, e.g.:

  ```bash
  linear issues list --label bug --state-not Done --state-not DEV --state-not UAT \
    --state-not Cancelled --state-not Duplicate --created-before 2026-01-01 \
    --all-teams --json | jq '.issues | group_by(.team.key) | map({team: .[0].team.key, count: length})'
  ```
- `linear me` is cached per CLI invocation (one round-trip max). Use `--json` and jq to extract `id` when feeding `--exclude-user`.
- Active profile and stakeholders are echoed at the bottom of every `--help` — handy for confirming you're in the right workspace before mutating.
- `favorite add`/`favorite remove` are viewer-scoped (no `--user` flag) and idempotent: `add` on an already-favorited issue and `remove` on a non-favorited issue both exit 0 with `changed: false` in `--json`. Both look up the viewer's existing favorites first, so a retry after a partial failure is always safe. `favorite list` returns every favorite type the viewer has (not just issues); non-issue entries (e.g. `predefinedView`) have no `identifier`/`issueId`.
