# ghwt

Create Git worktrees for a pull request or a new branch from a fetched base.
List worktrees, copy selected local files, and preview cleanup.

## Install

```sh
mkdir -p ~/.local/bin
eget svilupp/go-utils-depot --tag 'ghwt/' --to ~/.local/bin
ghwt --version
```

Put the install directory on `PATH`. The Windows archive contains `ghwt.exe`.
Git is required. Authenticate the GitHub CLI to check whether pull requests
have merged.

Run `ghwt self update` to install the latest release over the running binary. It requires `eget` on `PATH`. Add `--json` for a machine-readable result.

## Create a worktree

Run these commands from a clone with an `origin/main` branch.

```sh
ghwt repo add example "$PWD" --url github.com/owner/repo
ghwt new example --branch trial --no-copy
ghwt ls example
```

For a pull request, use `ghwt new 'example#42' --no-copy`. Add `--dry-run`
to preview the checkout. Use `--base` or `--remote` when the repository uses
a different base or remote.

## Copying and cleanup

- `ghwt new` defaults to the `env` copy profile. Use `--no-copy` to skip all
  local copies, including the configured `[copy].always` patterns.
- Copy discovery skips nested clones, worktrees, and submodules inside the source. Name a nested checkout in `--copy-scope` or a copy pattern to include it deliberately.
- Eligible new branches and pull requests use copy-on-write for tracked
  files on macOS APFS. The template stays on the worktree volume. Use
  `--no-cow` for a regular Git checkout.
- `ghwt ls` and `ghwt clean` report UNIQUE (space that removal frees) and
  FULL (space with shared blocks counted) sizes.
- Preview worktrees with no recent file or Git HEAD changes using
  `ghwt clean --inactive-for 6h`. This includes branches without a pull request.
  Review the candidates before adding `--yes` to remove them.
- Use `ghwt rm --dry-run "$WORKTREE"` with a path from `ghwt ls` before
  removing it. `ghwt clean --merged` previews bulk cleanup, including branch
  worktrees whose GitHub PR merged. Add `--yes` to remove the selected
  worktrees. Removal also deletes ghwt-created branches that are merged or
  pushed; branches with local-only commits are kept unless `--force`.

The registry lives at `~/.config/ghwt/config.toml`. Use `--json` for scripts.
See the [usage skill](docs/using-ghwt-cli/SKILL.md) and [changelog](CHANGELOG.md).
