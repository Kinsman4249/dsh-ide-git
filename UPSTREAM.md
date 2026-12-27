# Upstream

- Package: `dsh-ide-git`
- Pinned version: `0.45.3` (macOS `desktop` branch `macos-desktop`)
- Upstream source: https://github.com/KannaKuron/dsh-ide-git
- Baseline tag: `upstream/0.45.3`
- Pristine tarball: `dsh-ide-git-0.45.3.tgz`
- npm shasum: `05dc20007da5bfcfab964874af761843e9136660`
- npm integrity:
  `sha512-mGfqilr9v4MOPJthv8TpqX9b5Mv7lwrnPJ7CjFjhxbBbuXkHogeM9/Xgm2vgj+cEhzotR8C2enIPvjH1z+AyiA==`
- Local changes: deleted-repo guard, cached deleted rows, manual path guard,
  all-repos scrollbar; upstream tests imported from tag `v0.42.1` and adapted
  to the local deleted-repo behavior.

Profile divergence: the Linux `web` profile uses 0.42.1; the macOS `desktop`
profile uses 0.45.3. The Linux baseline is `main` with tag
`upstream/0.42.1`; the macOS baseline is `macos-desktop` with tag
`upstream/0.45.3`. Refresh only when a DSH update causes an incompatibility.
Branch `linux-0.3` mirrors the Linux `main` pin `0.42.1` for automation.

Refresh procedure:

1. Download the new package with `npm pack dsh-ide-git@<version>`.
2. Extract it and replace package files while keeping `AGENTS.md`,
   `UPSTREAM.md`, `patches/`, `scripts/`, and `tests/`.
3. Commit the new baseline and tag it `upstream/<version>`.
4. Reapply `patches/local.patch` (the anchors match 0.42.1 and 0.45.3).
5. Run `pnpm install` and `pnpm test`.
6. Update compatibility fields and `UPSTREAM.md`, then commit/push.

Retain upstream `LICENSE` and attribution.
