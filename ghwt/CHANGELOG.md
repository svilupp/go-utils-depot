# Changelog

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.0] - 2026-12-26

### Added

- `ghwt clean --inactive-for <duration>` selects managed worktrees with no recent filesystem or Git HEAD activity, including branches without a PR. Use `6h` or `1d` to preview candidates and add `--yes` to remove eligible worktrees.

## [0.4.2] - 2026-12-10

### Added

- New `self update` command installs the latest ghwt release from `svilupp/go-utils-depot` over the running binary, using `eget`. The new binary is checked with `--version` before and after the swap; on any failure the current binary is kept or restored, and the error says whether it changed. Prints a one-line summary, or with `--json` a result object (`status`: `updated`, `up_to_date`, or `newer_than_release`); failures exit 1.

## [0.4.1] - 2026-12-09

### Fixed

- Copy discovery skips nested checkouts inside the source: linked worktrees (plain `git worktree add`, Claude Code `.claude/worktrees/agent-*`, Codex), nested clones, and submodules. It previously searched them, so large agent worktrees could exhaust the 500 ms discovery budget and leave `copy_status=incomplete`. Their `.env` files could also be copied into the new worktree. A warning reports skipped checkouts. To search one, name it in `--copy-scope` or a copy pattern. A source that is itself a linked worktree is still searched.

## [0.4.0] - 2026-12-08

### Added

- `ls` and `clean` report UNIQUE (disk space only this worktree holds; what removal frees) and FULL (space with shared blocks counted). JSON adds `full_bytes` and `unique_bytes`; `size_bytes` keeps its meaning. `ls` prints a shared-space footer; `clean` reports `freed_bytes`.
- `ls` and `clean` discover worktrees whose clone is not registered.
- `clean --merged` matches branch worktrees against merged GitHub PRs (one `gh` listing per repo).
- `rm` and `clean` JSON report deleted and kept branches with a reason.

### Changed

- PR worktrees, including `--detach`, use copy-on-write.
- Concurrent creations wait up to 3 min for the template lock instead of falling back to a regular checkout.
- When the base moves, the template is cloned and only changed paths are rewritten, so worktrees from different commits keep sharing blocks.
- Removal deletes ghwt-created branches when Git considers them merged, a remote-tracking ref contains the tip, or a merged PR contains it. Branches with local-only commits are kept unless `--force`.

### Fixed

- Untracked `.DS_Store` no longer marks a worktree dirty. When Git unregisters a worktree but leaves files behind (Finder litter, read-only dirs), ghwt finishes the delete.

## [0.3.0] - 2026-11-28

### Added

- First depot release for macOS, Linux, and Windows.
- Create worktrees from GitHub pull requests or new branches. List, inspect,
  and remove managed worktrees with stable JSON output for scripts.
- Use a shared copy-on-write template for tracked files in eligible macOS APFS
  branch checkouts. Pass `--no-cow` to use Git's regular checkout.
- Copy local environment files or dependencies with profiles, path filters,
  and bounded scans. `--no-copy` skips these copies, including `[copy].always`.
- Preview bulk cleanup and protect dirty worktrees or detached commits.
