# GeneLoop Plugin for DeepSeek Harness (`@geneloop/dsh-plugin`)

Official release repository for `@geneloop/dsh-plugin` (`v0.7.3`), a DeepSeek Harness (DSH) plugin bundle providing local 0-LLM learning and replay:

- **`geneloop-partial-fold`**: Local session and script folding for verified reusable steps.
- **`geneloop-tool-continuation`**: Zero-schema read-only tool continuation that prefetches certified follow-up tool calls without extra model round-trips.
- **`geneloop` & `geneloop-learn` CLIs**: Setup wizard, status/mode management, and offline tool-plan learner from DSH session logs.

> Compatible with DeepSeek Harness `>=0.1.7-0 <1.0.0-0` (verified on `0.4.0-rc.2`), Node.js `^24.22.3 || >=26.13.1`, pnpm, and Python 3.11+ (for offline learning).

## Install

### 1. Install from npm (DSH CLI)

```sh
dsh plugin add @geneloop/dsh-plugin
```

*(Note: pnpm skips npm versions published within the last 24 hours unless pinned. Right after a new release, pass the exact version: `dsh plugin add @geneloop/dsh-plugin@0.7.3`.)*

### 2. Install via DSH Discover Index

In DeepSeek Harness (`Plugins -> Experimental plugins -> Custom plugin indexes`, then `Plugins -> Discover -> Add index source`), add:

```text
https://geneloop.ai/downloads/dsh-plugin/index.json
```

### 3. One-Line Installer (macOS / Linux / Windows)

macOS / Linux:

```sh
curl -fsSL https://geneloop.ai/install.sh | sh
```

Windows x64 (PowerShell 5.1 / 7 with `tar.exe`):

```powershell
& ([scriptblock]::Create((irm https://geneloop.ai/install.ps1)))
```

### 4. Manual Tarball Install (GitHub Release)

Download `geneloop-dsh-plugin-v0.7.3.tgz` from [Releases](https://github.com/jingyio/geneloop-dsh-plugin/releases) and run:

```sh
dsh plugin --profile headless add ./geneloop-dsh-plugin-v0.7.3.tgz
dsh --profile headless --dump-config | grep geneloop
```

## Setup & Modes

Both **Online** and **Offline** modes learn and reuse steps locally on your device—no sign-in is required.

```sh
gl="${DSH_HOME:-$HOME/.dsh}/profiles/headless/node_modules/.bin/geneloop"
"$gl" setup
"$gl" status
```

- `geneloop offline` — stop uploads and clear pending snapshots while keeping local learning and replay.
- `geneloop online` — re-enable lightly redacted session snapshot archival (requires explicit confirmation in setup; 30-day retention).
- `geneloop withdraw <ID>` — delete an uploaded snapshot.
- `geneloop update` / `geneloop uninstall` — upgrade or remove while keeping your local library.

Full documentation and privacy details: https://geneloop.ai/plugin.html

## Distribution & License

This repository hosts the public package metadata, bundle patch, release tarballs, and issue tracker for `@geneloop/dsh-plugin`.

Proprietary software — free to install and use with DeepSeek Harness. See [LICENSE](./LICENSE) for full terms.
