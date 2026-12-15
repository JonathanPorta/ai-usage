# ai-usage

**Which AI coding tool has room for your next run?** Check quotas and reset
times from the macOS menu bar, compare daily token counts, and track work
and personal Claude accounts separately.

[Screenshot tour](docs/SCREENSHOTS.md) · [Try with sample data](docs/SCREENSHOTS.md#try-it-with-sample-data) · [Install](#install) · [Menu bar app](#macos-menu-bar-app)

<p align="center">
  <a href="docs/SCREENSHOTS.md#menu-bar-overview"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/design/app/references/popover-overview-success-at-limit-dark.png">
    <img width="32%" src="docs/design/app/references/popover-overview-success-at-limit-light.png" alt="Codex has reached its weekly limit. Grok Build has used 18% of its credits and Claude Code has used 65% of its weekly allowance.">
  </picture></a>
  <a href="docs/SCREENSHOTS.md#daily-tokens"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/design/app/references/theme-detail-provider-tokens-dark.png">
    <img width="32%" src="docs/design/app/references/theme-detail-provider-tokens-light.png" alt="Claude Code shows 20% of the five-hour limit used, 65% of the weekly limit used, and seven days of input and output tokens.">
  </picture></a>
  <a href="docs/SCREENSHOTS.md#quota-resets"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/design/app/references/theme-detail-provider-dark.png">
    <img width="32%" src="docs/design/app/references/theme-detail-provider-light.png" alt="The Claude work account has used 12% of its weekly limit. The quota chart shows five resets in 24 hours.">
  </picture></a>
</p>

*In this example, Codex has hit its weekly limit with three days to go.
Claude Code has used 65% of its weekly allowance and Claude (work) just 12%.*

`ai-usage` is a zero-inference usage collector for AI coding tools on macOS. It
records token activity, quota snapshots, and known costs in
`~/.ai-usage/usage.csv`, without submitting prompts or creating model turns.

It installs as a per-user `launchd` service, polls once an hour by default, and
reloads its JSON config between polls.

## What it collects

| Provider | Source | Provider process started? | Capacity / cost caveats |
| --- | --- | --- | --- |
| OpenAI Codex | `account/usage/read` and `account/rateLimits/read` through `codex app-server` | Yes, only when `codex` exists | Quota is a weighted percentage, not an unused-token count. Subscription price is configured manually. |
| Claude Code | Read-only `~/.claude/stats-cache.json` and `~/.claude/projects/**/*.jsonl` transcripts; plan limits from the `cachedUsageUtilization` entry Claude Code keeps in `~/.claude.json` (what its `/usage` shows) | Only when that cached reading is older than `usage_cache_max_age_seconds` (15 min), and only when `claude` exists: one `claude -p /usage` run, locked down (below) | The stats cache and the usage cache are undocumented local formats. Claude Code reuses a reading under an hour old instead of fetching, so a run within that hour keeps it, dated by its fetch; a run that does not refresh an older cache is reported stale, never current. Turn plan limits off with `"subscription_usage": false`. Transcript events are append-only (`source=claude-session-log`) and do not rewrite other providers' rows. |
| Antigravity CLI | Official status-line callback | No polling command | The callback writes sanitized token deltas and quota snapshots as Antigravity runs. Raw conversation IDs are hashed; email, paths, prompts, and transcripts are not retained. |
| Grok Build | Local session JSONL and fresh local billing log; billing-only `x.ai/billing` fallback | Only for a stale/missing billing snapshot, and only when `grok` and its auth cache exist | The fallback fetches billing metadata and never samples a model. Consumer credit percentages and cent values are not the recurring SuperGrok price. |
| Gemini CLI | Existing local OpenTelemetry file | No | Automatic telemetry setup is **off by default** because raw Gemini telemetry includes account identifiers. See [Optional Gemini telemetry](#optional-gemini-telemetry). |

### What the Claude `/usage` run does

When Claude Code's cached limits are stale, the collector runs one command,
measured on Claude Code 2.1.302:

```
claude --safe-mode --restricted --setting-sources "" --strict-mcp-config --tools "" \
  --no-session-persistence --permission-mode dontAsk --permission-prompts none \
  --max-budget-usd 0.01 --print /usage --output-format json
```

It runs in a new empty temporary directory, with no stdin, with
`DISABLE_TELEMETRY`, `DISABLE_ERROR_REPORTING`, `DISABLE_AUTOUPDATER` and
`DISABLE_BUG_COMMAND` set, and with every inherited `ANTHROPIC_*` and
`CLAUDE_CODE_*` variable removed. `/usage` makes no model request (cost 0).

- **Network:** only `api.anthropic.com`, for Claude Code's account bootstrap and the usage endpoint. Without the telemetry switches it also contacts Datadog's log intake; with them it does not.
- **Writes:** only the `cachedUsageUtilization` entry in `~/.claude.json` (the rest of the file is byte-identical), plus Claude Code's transient process lock. No transcript is saved.
- **Reads (unavoidable):** the signed-in subscription login (Keychain) and Claude Code's own configuration, plugin list and settings files; two built-in Claude Code plugins still load, with project memory off in the empty directory. Your hooks, MCP servers, skills, CLAUDE.md files and installed plugins do not load.
- **Not used, and why:** `--bare` and `CLAUDE_CODE_SIMPLE` never read the subscription login, so `/usage` has nothing to show; `--disable-slash-commands` disables `/usage` itself; `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` treats the usage fetch as non-essential and silently replays the old cache.

The collector itself only reads `~/.claude.json`; it never writes it.

Missing or disabled providers are skipped. `doctor` performs filesystem-only
discovery and never executes a provider binary.

## Requirements

- macOS
- Python 3.9 or newer
- Any supported provider CLIs you actually use; none are required

There are no third-party Python dependencies.

## Install

```bash
git clone https://github.com/JonathanPorta/ai-usage.git
cd ai-usage
python3 ai_usage_service.py install
```

The installer:

1. discovers installed providers without executing them;
2. copies itself to `~/.ai-usage/collector.py` and its provider plugins to
   `~/.ai-usage/ai_usage_plugins/` (see [docs/PLUGINS.md](docs/PLUGINS.md)),
   and writes `~/.ai-usage/ai-usage-collector`, the launcher the LaunchAgent
   runs (it only execs the recorded interpreter, so Login Items shows
   "ai-usage-collector" rather than the interpreter's name);
3. creates `~/.ai-usage/config.json`, `usage.csv`, `collector.log`, and internal
   state/cache files;
4. attaches the Antigravity status-line callback only when `agy` exists and no
   custom `statusLine` is already configured; and
5. records exactly which files and provider fields it owns; and
6. loads `~/Library/LaunchAgents/codes.porta.ai-usage.plist` only after every
   filesystem mutation is ready to roll back.

It does not require `sudo`. If an older collector used `~/.ai-usage` as a file,
move that file explicitly before installing; the installer fails before making
changes instead of guessing ownership. An incompatible existing CSV is moved
aside transactionally rather than appended to with the wrong schema. A failed
`launchctl` transition restores prior files and settings or reports the exact
recovery-artifact directory if the prior service cannot be restarted.

To write the files without starting `launchd`:

```bash
python3 ai_usage_service.py install --no-start
```

## Everyday commands

```bash
# Confirm which providers and local sources exist; executes no provider commands
~/.ai-usage/collector.py doctor

# Collect one snapshot now
~/.ai-usage/collector.py once

# Check the LaunchAgent
~/.ai-usage/collector.py status
launchctl print "gui/$(id -u)/codes.porta.ai-usage"

# Follow the rotating service log
tail -f ~/.ai-usage/collector.log

# Inspect the CSV
column -s, -t < ~/.ai-usage/usage.csv | less -S
```

## Configuration

Edit `~/.ai-usage/config.json`. The service reloads it between polls, so changing
the interval, output paths, provider enablement, or monthly prices does not
require a service restart.

```json
{
  "poll_interval_seconds": 3600,
  "poll_on_start": true,
  "paths": {
    "usage_csv": "~/.ai-usage/usage.csv",
    "log_file": "~/.ai-usage/collector.log",
    "state_file": "~/.ai-usage/state.json",
    "cache_dir": "~/.ai-usage/cache"
  },
  "providers": {
    "codex": {
      "enabled": true,
      "monthly_subscription_usd": 20
    },
    "claude": {
      "enabled": true,
      "monthly_subscription_usd": 100
    },
    "antigravity": {
      "enabled": true,
      "monthly_subscription_usd": null
    },
    "grok": {
      "enabled": true,
      "monthly_subscription_usd": null
    },
    "gemini_cli": {
      "enabled": true,
      "configure_telemetry": false,
      "monthly_subscription_usd": null
    }
  }
}
```

The installed config contains all advanced source paths, timeouts, and local
scan budgets. Set a provider's `executable` to an absolute path if normal `PATH`
discovery finds the wrong installation.

The four configured paths and their derived lock/journal paths must resolve to
distinct filesystem objects. Collisions—including symlink aliases—fail during
config loading before logs, CSV, or state are mutated.

`poll_paused: true` pauses scheduled checks (collector 2.2.0 or newer). The
daemon keeps running, `once` still works, and clearing it schedules the next
check one interval later. The menu app changes these settings with
`collector.py configure --set KEY=JSON`, which writes atomically and preserves
everything else. `collector.py stop` / `start` disable or re-enable the
LaunchAgent; a stopped collector stays stopped across login.

A second Claude Code login (one you run with `CLAUDE_CONFIG_DIR`) can be added
as its own provider with collector 2.3.0 or newer:
`collector.py instance add --plugin claude --id claude-work --label "Claude (work)" --config-dir ~/.claude-work`,
or Settings › "Add Claude account…" in the menu app. Each account keeps its own
usage, plan limits and history; see `docs/PLUGINS.md`, "Added accounts".

`monthly_subscription_usd` is intentionally manual: consumer billing metadata
generally does not expose the price on your receipt. It is recorded once per
calendar month, and again only if you change the configured value.

## Optional Gemini telemetry

Gemini CLI has no documented machine-readable consumer quota endpoint. The
collector can parse its official `gemini_cli.api_response` telemetry events, but
Gemini's raw telemetry includes `session.id`, `installation.id`, and
`user.email`, even when prompt logging is disabled. For that reason, automatic
setup is opt-in.

To enable it:

1. set `providers.gemini_cli.configure_telemetry` to `true`;
2. rerun `~/.ai-usage/collector.py install`; and
3. inspect `~/.gemini/settings.json`.

The installer only creates a telemetry block when none exists, uses local file
output, sets `logPrompts` and traces to `false`, and preserves any existing
telemetry configuration. The CSV stores only model names and documented token
counts, but the raw telemetry file remains sensitive and is protected by the
private `~/.ai-usage` directory.

## CSV semantics

The CSV is long-form. `transaction_id` and `transaction_index` bind every row
to the durable state transition that consumed its source event. If the process
stops after CSV fsync but before state replacement, the next run completes the
pending transaction without duplicating rows. Important columns include `provider`, `category`,
`metric`, `record_kind`, `scope`, `period_start`, `period_end`, `value`, `unit`,
`resets_at`, `source`, and `status`.

Use `record_kind` when aggregating:

- `delta` and `event_total`: sum within the desired time range.
- `period_total`: take the latest row for each provider/metric/scope/period,
  then sum distinct periods. A later row can revise an earlier daily or weekly
  total.
- `snapshot`: do not sum; plot or take the latest observation.
- `monthly_rate`: take the latest value for the month; do not sum snapshots.
- `interval_total`: an operational count for one collector interval.

For used-versus-unused capacity plots, use quota rows whose metric is
`used_percent` or `remaining_percent`. Not every provider exposes consumer
capacity. A percentage-based allowance cannot honestly be converted into
unused tokens or wasted dollars without a provider-supplied absolute
denominator.

## Why polling does not consume model usage

- Codex receives only initialization plus the two account metadata methods; no
  thread or turn method is sent.
- Claude Code, Gemini CLI, Antigravity, and Grok token history are local file or
  callback reads.
- Grok's fallback calls only the first-party `x.ai/billing` ACP extension, with
  filesystem and terminal capabilities disabled.
- Provider binaries are checked for existence and executability before any
  subprocess is started.

Relevant primary documentation:

- [Codex app-server](https://developers.openai.com/codex/app-server/)
- [Antigravity status-line payloads](https://antigravity.google/docs/cli/statusline)
- [Gemini CLI telemetry](https://geminicli.com/docs/cli/telemetry/)
- [Grok Build CLI](https://docs.x.ai/build/overview) and the first-party
  [`x.ai/billing` implementation](https://github.com/xai-org/grok-build/blob/main/crates/codegen/xai-grok-shell/src/extensions/billing.rs)

## Uninstall

```bash
~/.ai-usage/collector.py uninstall
```

This first verifies a successful `launchctl bootout`, then removes only files
and provider fields recorded in `install-ownership.json` and still matching
their installed values. Preexisting identical settings are explicitly unowned
and remain untouched. Config, CSV data, logs, and raw caches are preserved. If
ownership or provider settings cannot be inspected safely, uninstall fails
closed before deleting dependent files.

## macOS menu-bar app

`macos/` contains a native SwiftUI menu-bar app (macOS 14 or later) over this
collector. It shows today's usage, 7-day charts, every quota window with its
own freshness, provider details and a History window. It reads data through
the read-only reporting command (`ai_usage_report.py`, schema
`ai-usage/report/v1`, see [docs/CLI.md](docs/CLI.md)). **Collect now** runs the
installed collector's existing `once` command. Quitting the app never stops
the collector.

```bash
make app-build          # macos/build/AI Usage.app (ad-hoc signed, local use)
make app-run            # launch against the installed collector
make app-run-sandbox    # launch against an isolated synthetic sandbox
make app-install        # copy the build to ~/Applications/AI Usage.app and relaunch it
make report             # print the JSON report for ~/.ai-usage (read-only)
```

`make app-install` copies the built bundle to `~/Applications/AI Usage.app` (override with
`APP_INSTALL_DEST`), keeps one `.previous` copy for rollback, and stops only a running copy at that
destination. It stages and verifies the new copy before touching the installed one, and refuses to
launch while another copy is running unless that copy is named with `APP_INSTALL_PREVIOUS=<bundle path>`.
Only a copy installed in `/Applications` or `~/Applications` manages "Open at login"; development and
test copies never touch it.

Design and specs:

- [DESIGN.md](DESIGN.md) and [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md);
- the accepted handoff in [docs/design/app/](docs/design/app/);
- [docs/APP.md](docs/APP.md).

## Tests

```bash
make help
make test        # collector and reporting tests
make check
make app-test    # Swift tests, including an isolated sandbox end-to-end run
make spec-check ARGS=--strict && make design-check ARGS=--strict
```

The fixture suite uses fake provider binaries and asserts that only the Codex
account methods and Grok billing method are sent. It also exercises crash
recovery, rotation tails, path aliases, concurrent collection, process-tree
timeouts, install ownership, and every `launchctl` rollback stage. It does not
contact any AI provider.

CI runs portable checks on Linux. Native Swift tests and the app build run only
on ProofGlass (`ai-usage-macos@1`). If routing cannot delegate that lane, the gate
fails with the cause; it does not start a GitHub-hosted Mac. The ProofGlass check
(`proofglass / pr-gate` on a PR, `proofglass / overall` on main) supplies the native
verdict. Restoring capacity or fixing admission permits a new full workflow run.

