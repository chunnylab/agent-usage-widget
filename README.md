# Agent Usage Widget

See your Claude, GPT/Codex, and Z.AI usage limits in one compact desktop strip. It stays above the taskbar, refreshes in the background, and shows both utilization and reset time without opening three separate dashboards.

![Agent Usage Widget showing Claude, GPT/Codex, and Z.AI limits side by side](docs/preview.png)

| Provider | What the widget reads | Local setup |
| :--- | :--- | :--- |
| Claude | Session, weekly, and model-specific limits | Signed-in Claude Code |
| GPT/Codex | Rate-limit windows from the official Codex app server | Signed-in Codex CLI |
| Z.AI | Coding Plan token quota and peak-hour status | `ZAI_API_KEY` |

Inspired by the taskbar essential-mode look of [claude-usage-widget](https://github.com/niccolo-sabato/claude-usage-widget), built on Electron with plain HTML/CSS/JS and extended for multiple providers.

## Features

The strip docks to the bottom-right, flush above the taskbar or panel, and stays on top out of the way of your work. Toggle "Dock to panel" from the tray to float and drag it anywhere. Each provider (Claude, GPT/Codex, and Z.AI) can be toggled independently from the tray and fetches in isolation, so one being down or missing a key never blanks out the others.

Next to the title, an active-model pill shows which Claude Code model you are using right now, auto-detected from your newest session transcript with no setup. When that model matches one of the shown limits, its row is tagged Active. It updates on every poll and follows model switches without a restart.

Progress bars use thin severity colors (green, amber, red) with the percentage above and countdowns in the `reset 22:10 (50min)` or `reset Thu 08:59 (4d 19h)` style. The Claude Weekly and per-model limits collapse into one stacked cell (percent only, no bars) to save horizontal space, sharing a single reset line.

During GLM's Coding Plan peak window (when quota is billed at 2x), the Z.AI cell turns amber with a live countdown badge (`peak ends in 2h 05m`) next to its label while keeping the quota-reset line untouched. Outside peak hours, the cell returns to normal and shows the next peak start in its tooltip. Claude has no active peak (its throttle was removed in May 2026), so only Z.AI is flagged.

Every poll is appended to a local daily log with how far each meter moved. Quota that climbs while no local agent has run for 15+ minutes is flagged as an idle drain (the signature of a leaked key, a forgotten background job, or a session running on another machine). Inspect the log with `npm run log`.

There is no telemetry and all keys stay local. Traffic goes only to each provider's own usage endpoint, no key ships with the repo (`.env` is gitignored), and no token or key is ever written, logged, or sent elsewhere.

## How it works

### Claude (`src/usage.js`)

Reads the OAuth access token Claude Code already stores at `~/.claude/.credentials.json` fresh on every poll. Claude Code handles token refresh, so the overlay rides along without running its own OAuth flow. It polls the same endpoint as the Claude CLI (`GET https://api.anthropic.com/api/oauth/usage` with `anthropic-beta: oauth-2025-04-20`) and shows the 5-hour session, weekly (all models), and per-model (scoped, e.g. Fable) limits.

### GPT/Codex (`src/gpt.js`)

Uses the official `codex app-server` interface and its `account/rateLimits/read` method to read ChatGPT/Codex usage windows. It reuses your local Codex login (Codex owns OAuth storage and token refresh; the widget never reads, logs, or sends the token) and displays every returned primary, secondary, or named bucket with utilization, reset countdown, and severity. Install the Codex CLI and run `codex login` once. Override the binary with `CODEX_BIN` or `codexPath` in config if needed.

### Z.AI (`src/zai.js`)

Polls `GET https://api.z.ai/api/monitor/usage/quota/limit` with `Authorization: Bearer <ZAI_API_KEY>` and shows the `TOKENS_LIMIT` row with a reset countdown.

Peak hours (`src/peak.js`): GLM's Coding Plan charges 2x quota Mon-Fri 14:00-18:00 UTC+8 (Beijing), while off-peak is 50%. In Thailand (UTC+7), that is 13:00-17:00 Mon-Fri. The window is computed against Beijing time so it stays accurate in any timezone. While active, the Z.AI cell turns amber with a countdown; Claude is not flagged because Anthropic removed its peak throttle in May 2026. Set `CU_PEAK_FORCE=peak|off` at launch to preview either state.

Key lookup order (first hit wins): `ZAI_API_KEY` env var -> `zaiApiKey` in config -> the widget's `.env` file at the project root. No path or key is bundled in the repo: copy `.env.example` to `.env` and add your key (`.env` is gitignored), or run `npm run setup`.

## Usage history and leak detection

A live percentage tells you where you are, not where your quota went. The widget appends a one-line summary of every poll (meter readings, delta since last poll, hourly rate, and local agent activity) to `logs/usage-YYYY-MM-DD.jsonl` in the same `userData` folder as the config.

```jsonc
{"t":"2026-08-07T10:22:53.338Z",
 "usage":{"claude/session":56,"claude/weekly":10,"gpt/codex:primary":51,"zai/tokens":100},
 "resets":{"claude/session":"2026-08-07T11:40:00.000Z", ...},
 "idle":{"claude":0,"gpt":1558.3,"zai":0},      // minutes since that agent last ran
 "active":"Opus", "deltaMin":3,
 "delta":{"claude/session":2}, "rate":{"claude/session":40},
 "alerts":[{"type":"idle-drain","level":"warn","metric":"claude/session","delta":2,
            "idleMin":90,"message":"claude/session +2% while no local agent ran for 90 min"}]}
```

### What gets flagged

Local activity is checked from the transcripts each CLI writes while running: `~/.claude/projects/**.jsonl` for Claude Code and `~/.codex/sessions/**.jsonl` for Codex (`src/activity.js`). Claude's meters check Claude Code transcripts, GPT's check Codex transcripts, and Z.AI's check either, since GLM is usually driven through one of them. An unknown idle time is never treated as idle, so an unused CLI cannot trigger false alarms.

| Alert | Meaning | What to do |
| :--- | :--- | :--- |
| `idle-drain` | Quota grew while no local agent ran for 15+ min | Check for another machine or service using the same key, a background job left running, or a leaked key, then rotate it |
| `burn-rate` | At the last 30 minutes' pace, the window hits 100% before reset | Check for a loop or slow down |
| `spike` | 10+ points in a single interval | Identify which run caused the jump |
| `window-reset` | The meter dropped because its window rolled over | Informational, separates resets from a lost baseline |
| `provider-error` | A provider started or stopped failing | Logged on state change only, not every poll |

Alerts are throttled per metric (a drain reports every 15 min, not every poll), while every delta is still recorded so totals stay exact. Long gaps such as closing the app overnight are recorded without blaming a single interval, and recovering from cache cannot fake a spike.

### Reading it back

```sh
npm run log                 # today
npm run log -- --days 7     # last 7 calendar days
npm run log -- --alerts     # only the warnings
npm run log -- -m claude    # only metrics matching "claude"
npm run log -- --json       # summary + hourly buckets as JSON
```

```
metric              start   now  peak   used   idle  resets
claude/session         5%   33%   99%   +124    +28  1
claude/weekly         31%   42%   42%    +11      -  0

By hour
  2026-08-07 08:00Z  claude/session +32 (28 idle)   claude/weekly +1

⚠ Alerts (4)
  08/07, 03:07 PM  idle-drain   claude/session +2% while no local agent ran for 90 min
```

`used` counts points gained across the range and survives window resets. `idle` shows how many of those points burned while no local agent was active.

From the tray, open Usage log to toggle recording, open today's log, or open the log folder. Files older than `logRetentionDays` (30) are deleted automatically. Only percentages, plan names, reset times, and provider error messages are written; tokens, keys, and prompt content are never logged.

## Install

Requires Node.js 22.12 or newer.

```sh
npm install      # first time only
npm run setup    # one-time: creates your local .env and shows which providers are ready
npm start
```

`npm run setup` copies `.env.example` to `.env` if needed and reports which providers are ready. Claude needs no key (it reuses Claude Code's OAuth token), GPT needs a locally installed and signed-in Codex CLI, and Z.AI needs `ZAI_API_KEY` in `.env` or your environment. Setup also creates a clickable launcher: an Agent Usage Widget desktop shortcut on Windows, or an app-menu entry (`~/.local/share/applications/...`) on Linux that starts without a console window.

## Run

```sh
npm start
```

To launch silently without a console window:
- On Windows, double-click `start-overlay.vbs`.
- On Linux, run `./start-overlay.sh` or open Agent Usage Widget from your app menu after `npm run setup`.

Both launchers clear `ELECTRON_RUN_AS_NODE`, which some parent shells (VS Code's remote server or Claude Code's runtime) set and which would otherwise stop Electron from starting a GUI. `npm start` clears it cross-platform through `scripts/start.js`.

## Providers

Toggle each provider from the tray's Providers submenu. Only enabled providers are polled:
- Claude: enabled by default, reads `~/.claude/.credentials.json`.
- GPT (Codex): enabled by default, uses your signed-in Codex CLI session.
- Z.AI: enabled by default, requires `ZAI_API_KEY`.

## Controls

- Click `↻` to refresh now, or `–` to collapse the strip to its title chip (click `□` to expand; the state persists across restarts).
- Right-click the tray icon for Refresh, Providers (independent toggles), Dock to panel, Click-through, Always on top (forced on while docked), Usage log (record on/off, open today's log, open folder), Opacity, Launch at login, Show / Hide, and Quit.
- Click the tray icon or press `Ctrl+Shift+U` to show or hide the overlay (works even when hidden).
- Dragging is disabled while docked so the strip stays pinned. Turn off "Dock to panel" to move it freely; the position is remembered.

## Config

Settings persist to `overlay-config.json` in Electron's `userData` folder (`%APPDATA%\agent-usage-widget` on Windows, `~/.config/agent-usage-widget` on Linux, `~/Library/Application Support/agent-usage-widget` on macOS). On first run after the rename, existing `claude-usage-widget` settings migrate automatically.

| Key | Default | Purpose |
| :--- | :--- | :--- |
| `taskbarMode` | `true` | Dock to the bottom-right |
| `opacity` | `0.95` | Window opacity (0.3-1.0) |
| `clickThrough` | `false` | Let mouse clicks pass through to windows behind |
| `alwaysOnTop` | `true` | Stay above other windows (forced on while docked) |
| `pollSeconds` | `180` | Refresh interval |
| `collapsed` | `false` | Start collapsed to the title chip |
| `claudeEnabled` | `true` | Poll the Claude provider |
| `gptEnabled` | `true` | Poll GPT/Codex rate limits through the Codex CLI |
| `zaiEnabled` | `true` | Poll the Z.AI provider |
| `codexPath` | `null` | Custom Codex executable (`null` auto-discovers PATH and NVM installs) |
| `zaiApiKey` | `null` | Explicit Z.AI key (overrides `.env`) |
| `zaiEnvPath` | `null` | Custom `.env` path (`null` uses project-root `.env`) |
| `launchOnStartup` | `false` | Start at login |
| `loggingEnabled` | `true` | Record usage history to `logs/` |
| `logRetentionDays` | `30` | Delete daily log files older than this |
| `logHeartbeatMinutes` | `15` | Log an unchanged snapshot at least this often |
| `logIdleMinutes` | `15` | No local agent transcript for this long counts as idle |
| `logSpikePoints` | `10` | Single-interval jump that gets flagged |

## Severity colors

| % utilization | Color |
| :--- | :--- |
| < 70 | green |
| 70-89 | amber |
| >= 90 | red |

## Files

| File | Purpose |
| :--- | :--- |
| `src/main.js` | Window, tray, panel/taskbar dock, provider polling, IPC |
| `src/usage.js` | Claude token read, `/api/oauth/usage` fetch, normalize |
| `src/gpt.js` | GPT/Codex app-server rate-limit fetch and normalize |
| `src/active-model.js` | Detect the active Claude Code model from the newest session transcript |
| `src/usage-log.js` | Usage history: snapshots, deltas, idle-drain and burn-rate alerts, retention |
| `src/activity.js` | Check how long since Claude Code or Codex last ran |
| `src/peak.js` | GLM Coding Plan peak-window detection (Mon-Fri 14:00-18:00 UTC+8, 2x quota) |
| `src/zai.js` | Z.AI key read, quota fetch, normalize |
| `src/config.js` | Settings persistence and defaults |
| `src/autostart.js` | Start-at-login (XDG autostart on Linux, login item elsewhere) |
| `src/preload.js` | contextBridge IPC surface (including `setSize` auto-width) |
| `src/icon.js` | Embedded tray icon |
| `src/renderer/` | Strip UI (`index.html`, `styles.css`, `renderer.js`) |
| `scripts/start.js` | Cross-platform launcher (`npm start`): clears `ELECTRON_RUN_AS_NODE` and handles Linux sandbox fallback |
| `scripts/setup.js` | `npm run setup`: creates `.env`, desktop/app-menu launcher, provider readiness check |
| `scripts/usage-log.js` | `npm run log`: read usage history totals, hourly gains, and alerts |
| `.env.example` | Template for your gitignored `.env` (set `ZAI_API_KEY`) |
