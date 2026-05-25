# cast-dash

[![CI](https://github.com/ek33450505/cast-dash/actions/workflows/ci.yml/badge.svg)](https://github.com/ek33450505/cast-dash/actions/workflows/ci.yml)
![version](https://img.shields.io/badge/version-0.2.0-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-lightgrey)
![python](https://img.shields.io/badge/python-3.9%2B-yellow)

htop for Claude Code. A live terminal dashboard that shows active agents, costs, recent runs, and system health — all from `cast.db`. No browser, no web server, no configuration. Launch it and see what Claude Code is doing right now.

## Screenshot

```
+-- CAST Dashboard -----------------------------------------------+
|  Active Agents (5s poll)       |  Today's Stats                  |
|  ----------------------------  |  ----------------------------   |
|  [DataTable: agent/status/     |  Runs: 12  Cost: $0.43          |
|   model/elapsed]               |  Tokens: 180K  Errors: 1        |
|                                |  [Sparkline: hourly cost]       |
|--------------------------------|---------------------------------|
|  Recent Runs (last 20)         |  System Health                  |
|  ----------------------------  |  ----------------------------   |
|  [DataTable: agent/status/     |  Agents: 30  Hooks: 14          |
|   cost/duration/ago]           |  Skills: 8   Plans: 54          |
|                                |  DB: 18 runs, 5 sessions        |
+--------------------------------+---------------------------------+
  q:quit  r:refresh  Tab:focus             cast.db: OK  5s refresh
```

## Install

### Homebrew

```bash
brew tap ek33450505/cast-dash
brew install cast-dash
cast-dash setup
```

### Manual

```bash
git clone https://github.com/ek33450505/cast-dash.git
cd cast-dash
bash install.sh
```

## Usage

```bash
# Launch with default cast.db path (~/.claude/cast.db)
cast-dash

# Custom database path
cast-dash --db /path/to/cast.db

# Set up Python venv and install textual
cast-dash setup

# Print version
cast-dash --version
```

## Panels

### Active Agents

DataTable showing currently running agents with model, status, and elapsed time. Polls cast.db every 5 seconds. Agents appear when `SubagentStart` fires and clear when `SubagentStop` completes.

### Today's Stats

Aggregate numbers for the current day: total runs, cumulative cost (calculated from token counts and `model-pricing.json`), total tokens processed, and error count. Includes an hourly cost sparkline showing spend distribution across the day.

### Recent Runs

Last 20 agent runs with agent name, status, cost, duration, and time ago. Color-coded by status: green for DONE, yellow for DONE_WITH_CONCERNS, red for BLOCKED, blue (bold) for currently running.

### System Health

File counts for key CAST directories: agents (`~/.claude/agents/`), hooks (`~/.claude/scripts/`), skills (`~/.claude/skills/`), plans (`~/.claude/plans/`). Also shows cast.db row counts for runs and sessions.

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `q` | Quit |
| `r` | Force refresh (bypass 5s timer) |
| `Tab` | Cycle focus between panels |

## Status Colors

| Color | Status |
|---|---|
| Green | DONE |
| Yellow | DONE_WITH_CONCERNS |
| Red | BLOCKED |
| Blue (bold) | Running |

## Data Source

cast-dash reads `~/.claude/cast.db` (SQLite, read-only, WAL-safe). The database is populated by any CAST component that writes observability data — cast-hooks, cast-observe, or the full CAST framework. If cast.db does not exist or is empty, panels display placeholder data.

Override the database path with `--db`:

```bash
cast-dash --db ~/backups/cast.db
```

## Requirements

- Python 3.9+
- [textual](https://github.com/Textualize/textual) (auto-installed by `cast-dash setup` or `install.sh`)
- `cast.db` — from cast-hooks, cast-observe, or the full CAST install

## Part of CAST

cast-dash visualizes data from [CAST](https://github.com/ek33450505/claude-agent-team)'s cast.db observability layer. If you don't run CAST, the dashboard won't have data to display. If you do run CAST, you can install this TUI dashboard standalone via Homebrew and monitor all your Claude Code activity from the terminal.

## CAST Ecosystem

> Auto-synced from [claude-agent-team/docs/ecosystem.md](https://github.com/ek33450505/claude-agent-team/blob/main/docs/ecosystem.md). Run `~/Projects/personal/claude-agent-team/scripts/sync-ecosystem-readme.sh` to refresh.

<!-- ECOSYSTEM_START -->
| Repo | Description | Latest | Install |
|---|---|---|---|
| [cast-hooks](https://github.com/ek33450505/cast-hooks) | 13 auditable hook scripts — observability, safety guards, quality gates. SessionStart, PreToolUse, PostToolUse, PostCompact. | ![](https://img.shields.io/github/v/release/ek33450505/cast-hooks?style=flat-square) | `brew tap ek33450505/cast-hooks && brew install cast-hooks` |
| [cast-agents](https://github.com/ek33450505/cast-agents) | 23 specialist agents — commit, debug, review, plan, test, research, and more. Agent definitions with YAML frontmatter. v7-synced. | ![](https://img.shields.io/github/v/release/ek33450505/cast-agents?style=flat-square) | `brew tap ek33450505/cast-agents && brew install cast-agents` |
| [cast-memory](https://github.com/ek33450505/cast-memory) | Persistent agent memory with FTS5 search, relevance scoring, shared pool, semantic embeddings. Per-agent knowledge accumulation. | ![](https://img.shields.io/github/v/release/ek33450505/cast-memory?style=flat-square) | `brew tap ek33450505/cast-memory && brew install cast-memory` |
| [cast-routines](https://github.com/ek33450505/cast-routines) | Scheduled autonomous Claude Code routines via YAML + cron. Daily briefings, inbox triage, release celebration, weekly cost reports. | ![](https://img.shields.io/github/v/release/ek33450505/cast-routines?style=flat-square) | `brew tap ek33450505/cast-routines && brew install cast-routines` |
| [cast-parallel](https://github.com/ek33450505/cast-parallel) | Parallel agent execution across worktree sessions. Agent Dispatch Manifest (ADM) support. | ![](https://img.shields.io/github/v/release/ek33450505/cast-parallel?style=flat-square) | `brew tap ek33450505/cast-parallel && brew install cast-parallel` |
| [cast-observe](https://github.com/ek33450505/cast-observe) | Session-level observability — cost tracking, agent run history, token spend, event sourcing. Feeds cast.db. | ![](https://img.shields.io/github/v/release/ek33450505/cast-observe?style=flat-square) | `brew tap ek33450505/cast-observe && brew install cast-observe` |
| [cast-security](https://github.com/ek33450505/cast-security) | Security hooks and audit trails. PII redaction, parry-guard integration, compliance logging. | ![](https://img.shields.io/github/v/release/ek33450505/cast-security?style=flat-square) | `brew tap ek33450505/cast-security && brew install cast-security` |
| [cast-doctor](https://github.com/ek33450505/cast-doctor) | Read-only health check for any Claude Code install. Validates hooks, MCP servers, agent frontmatter, cast.db schema, stale memories. | ![](https://img.shields.io/github/v/release/ek33450505/cast-doctor?style=flat-square) | `brew tap ek33450505/cast-doctor && brew install cast-doctor` |
| [cast-time](https://github.com/ek33450505/cast-time) | Gives Claude Code a clock — injects local time, timezone, and a semantic time-of-day bucket at every SessionStart. | ![](https://img.shields.io/github/v/release/ek33450505/cast-time?style=flat-square) | `brew tap ek33450505/cast-time && brew install cast-time` |
| [cast-dash](https://github.com/ek33450505/cast-dash) | Terminal UI dashboard for live swarm monitoring. 4-panel real-time display (Textual framework). | ![](https://img.shields.io/github/v/release/ek33450505/cast-dash?style=flat-square) | `brew tap ek33450505/cast-dash && brew install cast-dash` |
| [cast-claudes_journal](https://github.com/ek33450505/cast-claudes_journal) | Session continuity — Claude's Journal auto-injects prior-day context via SessionStart hook. Obsidian vault sync. | ![](https://img.shields.io/github/v/release/ek33450505/cast-claudes_journal?style=flat-square) | `brew tap ek33450505/homebrew-claudes-journal && brew install claudes-journal` |
| [cast-website](https://github.com/ek33450505/cast-website) | castframework.dev — marketing site and docs portal for the CAST ecosystem. | ![](https://img.shields.io/github/v/release/ek33450505/cast-website?style=flat-square) | — |
| [cast-desktop](https://github.com/ek33450505/cast-desktop) | Tauri 2 native app — embedded PTY terminal, command palette, 11 dashboard views, Constellation 3D graph. NEW. | ![](https://img.shields.io/github/v/release/ek33450505/cast-desktop?style=flat-square) | `brew tap ek33450505/homebrew-cast-desktop && brew install cast-desktop` |
<!-- ECOSYSTEM_END -->

For a native desktop GUI alternative, see cast-desktop (Tauri 2 app).

## License

MIT — see [LICENSE](LICENSE)
