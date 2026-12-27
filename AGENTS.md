# AGENTS.md

dsh-ide-git is a pinned copy of upstream npm package dsh-ide-git@0.45.3 (current main/macos-desktop); the local package name is `@Kinsman4249/dsh-ide-git`.
Upstream source repo: https://github.com/KannaKuron/dsh-ide-git.
Baseline tag: upstream/0.45.3.

Commands:
  pnpm install
  pnpm test
  node --check src/index.js

Install into DSH:
  dsh plugin --profile <profile> add ~/github/dsh-ide-git
  or plugin_manager install_bundle with the absolute repo path.

Do not auto-update from npm. Refresh only when a DSH update causes an incompatibility:
  scripts/refresh-npm.sh <new-version>
  reapply patches/local.patch
  pnpm install
  pnpm test
  update compatibility fields
  commit and tag the new baseline

Supply chain:
- Pin exact versions; keep pnpm-lock.yaml.
- Review install/build scripts and all third-party code for malicious code
  before the first run.
- Check the code for malware every time a new version is downloaded from npm,
  git, or any other source, before running it.
- Never run an automatic latest update.

Boundaries:
- Keep AGENTS.md, UPSTREAM.md, patches/, scripts/ repo-owned.
- Keep LICENSE and upstream attribution.
- Local changes: deleted-repo guard, cached deleted rows, manual path guard,
  and all-repos scrollbar. Tests are imported from upstream v0.45.3 for local
  verification and adapted to the local deleted-repo behavior.
- Upstream 0.45.3 migrates the immersive conversation seat to DSH 0.4's
  conversation-scroll-marks rules (`data-immersive` and plugin CSS instead of
  the removed `data-conversation-composer-overlay`).
- Legacy branch `linux-0.3` holds 0.42.1 for Linux web on DSH
  0.3.0-rc.4/rc.5; current `main` and `macos-desktop` target 0.45.3 for DSH
  0.4.0-rc.1.
