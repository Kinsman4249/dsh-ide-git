# Upstream

- Package: `dsh-ide-git`
- Pinned version: `0.43.0` (macOS `desktop` branch `macos-desktop`)
- Upstream source: https://github.com/KannaKuron/dsh-ide-git
- Baseline tag: `upstream/0.43.0`
- Pristine tarball: `dsh-ide-git-0.43.0.tgz`
- npm shasum: `64ce6a294e7df6dfd0e0ff7a706aabee74e6885c`
- npm integrity:
  `sha512-z+sZfd76HXb1z[...]n1r0xIY5/pY+Q==`
- Local changes: deleted-repo guard, cached deleted rows, manual path guard,
  all-repos scrollbar; upstream tests imported from tag `v0.42.1` and adapted
  to the local deleted-repo behavior.

Profile divergence: the Linux `web` profile uses 0.42.1; the macOS `desktop`
profile docs use 0.43.0. The Linux baseline is `main` with tag
`upstream/0.42.1`; the macOS baseline is `macos-desktop` with tag
`upstream/0.43.0`. Refresh only when a DSH update causes an incompatibility.

Refresh procedure:

1. Download the new package with `npm pack dsh-ide-git@<version>`.
2. Extract it and replace package files while keeping `AGENTS.md`,
   `UPSTREAM.md`, `patches/`, `scripts/`, and `tests/`.
3. Commit the new baseline and tag it `upstream/<version>`.
4. Reapply `patches/local.patch` (the anchors match 0.42.1 and 0.43.0).
5. Run `pnpm install` and `pnpm test`.
6. Update compatibility fields and `UPSTREAM.md`, then commit/push.

Retain upstream `LICENSE` and attribution.
