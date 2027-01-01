# GeneLoop Plugin v0.8.1 for DeepSeek Harness

Default DeepSeek Harness 0.4.0-rc.2 (compatible with >=0.1.7-0 <1.0.0-0), Node.js 24.24.0 and pnpm. The offline learner needs Python 3.11+.
Install directly from npm in DeepSeek Harness:

```sh
dsh plugin add @geneloop/dsh-plugin
```

Or add the GeneLoop Discover index source in DeepSeek Harness (`Plugins -> Discover -> Add index source`):
    https://geneloop.ai/downloads/dsh-plugin/index.json

In DSH Web, enable Custom plugin indexes under Experimental plugins. Search for GeneLoop in Discover, install and enable it, then select a mode. Use My plugins to change the mode, update or uninstall.
在 DSH 网页版的实验性插件中开启自定义插件索引。进入「发现」，搜索 GeneLoop，安装并启用，选择使用模式。后续在「我的插件」切换模式、更新或卸载。

Quick install on macOS or Linux with curl -fsSL https://geneloop.ai/install.sh | sh
Windows x64 with PowerShell 5.1 or 7 and tar.exe: & ([scriptblock]::Create((irm https://geneloop.ai/install.ps1)))
The installer reuses local tools and model settings. It asks before installing private dependencies. Use geneloop model, geneloop doctor or geneloop run "your task".
Headless uses environment keys by default. To let DSH use its saved credentials for one task, run geneloop run --use-saved-credentials "your task". Check the configured endpoint first.
For manual installation, run these commands in the download directory (macOS or Linux). Use the same profile for installation and tasks.

```sh
dsh plugin --profile headless add ./geneloop-dsh-plugin-v0.8.1.tgz
dsh --profile headless --dump-config | grep geneloop
```

The bundle includes its patch. Do not apply it twice. For headless, run the setup wizard after installation.
    ${DSH_HOME:-$HOME/.dsh}/profiles/headless/node_modules/.bin/geneloop setup
Online is preselected in setup. Before enabling uploads, confirm the disclosure. No account is required. Local learning and replay work in both modes.
Online archives the visible context (system prompts, conversation, tool schemas, calls and results) before each compaction and at session close, with masked user attachments. Redaction may leave sensitive values in messages. Online also downloads shared capabilities. Contributing local capabilities requires separate permission. The Owner can inspect, export and delete snapshots. Retention is 30 days. Redaction is imperfect. Online also downloads verified shared capabilities. Contributing local capabilities including script source requires separate opt-in.
Use geneloop offline to stop and clear pending uploads, online to re-enable, status to inspect, sync to retry, withdraw ID to delete a snapshot. Bind a local input for one task with geneloop bind FILE. No directory scans or original file uploads.
For replay use Python 3.11+ and an OS sandbox. Keep the same session and working directory for follow-ups. Only configure trusted read-only tools with --read-only name1,name2.
The one-command installer manages headless only. Online installs verified updates automatically when idle. Disable with geneloop auto-update off. Offline does not check. Run geneloop update or geneloop uninstall. Your local learning library remains after removal.
npx --yes --package=https://geneloop.ai/downloads/dsh-plugin/geneloop-dsh-plugin-v0.8.1.tgz geneloop install
Optional manual override:
Manual plans remain local and do not sync with Web accounts. Successful batches report Reuse (tool calls) and Save (model steps replaced) on stderr, not token or billing estimates.
Replace the two log paths and example tool names below with your own. Only include tools you trust to be read-only.

```sh
learn="${DSH_HOME:-$HOME/.dsh}/profiles/headless/node_modules/.bin/geneloop-learn"
"$learn" --logs session1.jsonl session2.jsonl --read-only-tools lookup_item,fetch_item_detail --out-plan ./plan.json
"$learn" --show-plan ./plan.json
```

If mode is off, no steps qualified for reuse. If mode is execute, start a new task with the plan in this directory.

```sh
export GENELOOP_TOOL_CONTINUATION_PLAN="$PWD/plan.json"
dsh --profile headless "Your task"
```

For a separate, trusted code reuse plan, set GENELOOP_PARTIAL_FOLD_PLAN. The offline learner above only creates tool plans.
Uninstall with `dsh plugin --profile headless remove @geneloop/dsh-plugin`.
