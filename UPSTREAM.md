# Upstream

- Package: `dsh-ide-git` (upstream); local package: `@Kinsman4249/dsh-ide-git`
- Pinned version: `0.45.3` (current `main`/`macos-desktop`; legacy `linux-0.3` 0.42.1)
- Upstream source: https://github.com/KannaKuron/dsh-ide-git
- Baseline tag: `upstream/0.45.3`
- Pristine tarball: `dsh-ide-git-0.45.3.tgz`
- npm shasum: `05dc20007da5bfcfab964874af761843e9136660`
- npm integrity:
  `sha512-mGfqilr9v4MOPJthv8TpqX9b5Mv7lwrnPJ7CjFjhxbBbuXkHogeM9/Xgm2vgj+cEhzotR8C2enIPvjH1z+AyiA==`
- Local changes: deleted-repo guard, cached deleted rows, manual path guard,
  all-repos scrollbar; upstream tests imported from tag `v0.45.3` and adapted
  to the local deleted-repo behavior.

Profile divergence: current `main` and `macos-desktop` carry 0.45.3 for DSH
0.4.0-rc.1. Linux `web` on DSH 0.3.0-rc.4/rc.5 uses legacy branch
`linux-0.3`, pinned 0.42.1 with baseline tag `upstream/0.42.1`; the
`macos-desktop` baseline tag is `upstream/0.45.3`. Refresh only when a DSH
update causes an incompatibility.

Refresh procedure:

1. Download the new package with `npm pack dsh-ide-git@<version>`.
2. Extract it and replace package files while keeping `AGENTS.md`,
   `UPSTREAM.md`, `patches/`, `scripts/`, and `tests/`.
3. Commit the new baseline and tag it `upstream/<version>`.
4. Reapply `patches/local.patch` (the anchors match 0.42.1 and 0.45.3).
5. Run `pnpm install` and `pnpm test`.
6. Update compatibility fields and `UPSTREAM.md`, then commit/push.

Retain upstream `LICENSE` and attribution.
