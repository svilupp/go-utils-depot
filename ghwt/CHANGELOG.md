# Changelog

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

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
