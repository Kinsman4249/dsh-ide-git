# Changelog

All notable changes to this repository are documented in this file.

## [Unreleased]

## v0.45.3 — 2026-12-27

### Changed

- Refreshed the macOS `desktop` branch from npm package `dsh-ide-git@0.45.3`;
  baseline tag `upstream/0.45.3`.
- Upstream 0.45.3 migrates the immersive conversation seat to DSH 0.4's
  conversation-scroll-marks rules (`data-immersive` and plugin CSS instead of
  the removed `data-conversation-composer-overlay`).
- Reapplied the local deleted-repo guard, cached deleted-row filter, manual
  path guard, and all-repos scrollbar; `patches/local.patch` anchors now match
  0.45.3.
- Imported upstream v0.45.3 tests and reapplied the local deleted-repo test
  adaptations.
- Verified on DSH 0.4.0-rc.1: 209 tests pass; the live `repos` route returns
  HTTP 200 on a throwaway Host.

## [0.43.0] - 2026-12-25

### Added

- macOS `desktop` branch `macos-desktop` with pristine npm package
  `dsh-ide-git@0.43.0`; baseline tag `upstream/0.43.0`.
- Applied the same local patch (anchors match 0.42.1 and 0.43.0).

## v0.42.1 — 2026-12-25

### Added

- Created the pinned copy of npm package `dsh-ide-git@0.42.1`; baseline tag
  `upstream/0.42.1`.
- Applied the deleted-repo guard, cached deleted-row filter, manual path guard,
  and all-repos scrollbar patch in `patches/local.patch`.
- Imported upstream v0.42.1 tests for local verification.
