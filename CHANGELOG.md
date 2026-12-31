# Changelog

All notable changes to this repository are documented in this file.

## [Unreleased]

## [0.48.0] - 2026-12-31

### Changed

- Local package version now tracks release tags (0.47.8 for v0.47.8 in package.json and dsh.plugin.json); release workflow validates and stamps npm plugin versions.

## [0.47.8] - 2026-12-29

### Changed

- Regression-tested on DSH 0.4.0-rc.2 macOS desktop on 2026-12-29 and added the rc.2 row to the README DSH compatibility table.

## [0.47.7] - 2026-12-29

### Changed

- README screenshot section converted from HTML details/table markup to a Markdown table.

## [0.47.6] - 2026-12-28

## [0.47.5] - 2026-12-27

## [0.47.4] - 2026-12-27

### Changed

- Updated README.md compatibility and verification claims to personal testing only: DSH 0.4.0-rc.1 macOS desktop and 0.3.0-rc.5 Linux web; removed the upstream 0.4.0-alpha.2 verification claim and labeled upstream compatibility details separately.
- Updated LICENSE copyright holder and package.json author to Kinsman4249/Ethan Antonio while preserving upstream attribution.

## [0.47.3] - 2026-12-27

### Changed

- Added a `## Pinning for cybersecurity` note to README.md explaining that upstream npm package dsh-ide-git@0.45.3 is pinned for cybersecurity reasons and the automated tooling chain checks downloaded upstream code to prevent upstream attacks.
- Genericized README install directions with direct GitHub and local-clone options using `<profile>` and `<path-to-repo>` placeholders.

## [0.47.2] - 2026-12-27

### Changed

- Added upstream attribution link to README.md naming KannaKuron/dsh-ide-git and npm package dsh-ide-git@0.45.3.

## [0.47.1] - 2026-12-27

### Added

- Added a `## DSH compatibility` table to README.md mapping tested DSH versions to release/branch and verification notes.

## [0.47.0] - 2026-12-27

### Added

- Added template scaffolding: `.github/workflows/release.yml` (bundles `.tar.gz` and `.zip` release assets), `lint-ascii.yml`, issue templates, PR template, `.gitattributes`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `SECURITY.md`.

## [0.46.1] - 2026-12-27

### Changed

- Added a "Changes in this fork" section to README.md highlighting the package rename, English-only rewrite, icon wiring, local fork changes, and release history.

## [0.46.0] - 2026-12-27

### Added

- Wired the existing icon.svg into package.json exports and icon metadata.

### Changed

- Renamed the package to `@Kinsman4249/dsh-ide-git`; updated the bundle row, client module id, host export, tests, package metadata, and README install commands.
- Rewrote README.md in English-only direct voice and removed README_EN.md.
- Updated AGENTS.md, UPSTREAM.md, and dsh.plugin.json metadata for the rename.

## [0.45.4] - 2026-12-27

### Changed

- Reapplied the local deleted-repo guard, cached deleted-row filter, manual
  path guard, and all-repos scrollbar patch to 0.45.3; `patches/local.patch`
  anchors now match 0.45.3.
- Imported upstream v0.45.3 tests and reapplied the local deleted-repo test
  adaptations; 209 tests pass on DSH 0.4.0-rc.1 and the live `repos` route
  returns 200.
- Promoted the refreshed 0.45.3 history to default `main`; legacy branch
  `linux-0.3` keeps 0.42.1 for Linux web on DSH 0.3.0-rc.4/rc.5.

## v0.45.3 - 2026-12-27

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

## v0.42.1 - 2026-12-25

### Added

- Created the pinned copy of npm package `dsh-ide-git@0.42.1`; baseline tag
  `upstream/0.42.1`.
- Applied the deleted-repo guard, cached deleted-row filter, manual path guard,
  and all-repos scrollbar patch in `patches/local.patch`.
- Imported upstream v0.42.1 tests for local verification.
