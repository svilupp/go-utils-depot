---
name: using-ghwt-cli
description: Use ghwt to create, inspect, or clean up Git worktrees for pull requests and branches. Covers copy profiles, dry runs, and JSON output.
---

# Use ghwt

```sh
mkdir -p ~/.local/bin
eget svilupp/go-utils-depot --tag 'ghwt/' --to ~/.local/bin
ghwt doctor
```

Put the install directory on `PATH`.

Run `ghwt self update` to install the latest release over the running binary. It requires `eget` on `PATH`. Add `--json` for a machine-readable result.

## Create and inspect

Check `ghwt repo ls --json` for a registered clone. Register one with
`ghwt repo add NAME PATH --url github.com/owner/repo`, or pass `--repo PATH`
directly to `new`.

```sh
ghwt new 'example#42' --no-copy --dry-run --json
ghwt new example --branch trial --no-copy --json
ghwt ls example --json
```

`new` fetches from the selected Git remote. With `--json`, stdout contains
the result and stderr carries progress. Use the returned `path`.
Exit codes `5` and `7` mean the worktree exists or cleanup was refused,
respectively. Read `ghwt COMMAND --help` for the other codes and flags.

The default `env` profile can copy local environment files. Use `--no-copy`
when they are unnecessary. `--copy none` still applies `[copy].always`.
Use `--copy-scope PATH` to limit a requested copy. If copying fails after
checkout, inspect the retained worktree before retrying.

Copy discovery skips nested clones, worktrees, and submodules inside the source. Name a nested checkout in `--copy-scope` or a copy pattern to include it deliberately.

## Remove

Preview with `ghwt rm --dry-run "$WORKTREE"` or `ghwt clean --merged --json`.
`clean --merged` also matches branch worktrees against merged GitHub PRs.
Use `ghwt clean --inactive-for 1d --json` to preview managed worktrees with
no file or Git HEAD changes for a day, including branches without a PR.
An unreadable worktree does not qualify as inactive.
Bulk cleanup requires `--yes`. JSON reports `unique_bytes` (what removal
frees), `full_bytes`, `freed_bytes` for `clean`, and each deleted or kept
branch with a reason. Removal deletes ghwt-created branches only when they
are merged or contained in a remote-tracking ref or merged PR. Inspect dirty files and detached commits
before considering `--force`. Keep JSON results private when they contain
local paths or repository names.
