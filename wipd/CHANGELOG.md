# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Keep it brief!

## [0.1.2] - 2026-12-10

### Added

- `wipd self update` installs the latest wipd release from
  `svilupp/go-utils-depot` over the running binary, using `eget`. The new
  binary is checked with `--version` before and after the swap; on any
  failure the current binary is kept or restored, and the error says whether
  it changed. Needs no task folder. Prints a one-line summary.

## [0.1.1] - 2026-09-27

### Fixed

- Updated file cleanup and output handling to pass the current lint and race
  checks; simplified environment and temporary directory handling in tests.

## [0.1.0] - 2026-03-08

### Added
- First release: task claiming, inter-agent messaging, file-level locking
