# Changelog

All notable changes to cast-dash are documented here.

## [0.3.0] — 2026-06-15

### Changed
- `scripts/cast_db.py`: WAL hardening — `PRAGMA busy_timeout=5000`, `journal_mode=WAL`, `synchronous=NORMAL` on every connection (non-fatal on failure); `managed_agent_invocations` and `eval_runs` added to `ALLOWED_TABLES`; timezone-aware `datetime.now(timezone.utc)` replaces deprecated `utcnow()`; new `ensure_schema_columns()` idempotent column-migration helper; new `ensure_tool_call_failures_table()` provisioner
- `scripts/cast-dash.py`: ISO-8601 T/Z strip in today's-stats queries (`replace(replace(started_at,'T',' '),'Z','')`) for cross-version SQLite `date()` compatibility

## [v0.2.1] — 2026-06-05

### Fixed
- `scripts/cast_db.py`: backport security/correctness from flagship — added `ALLOWED_TABLES` allowlist, `_allowed_db_prefixes()` path-traversal guard, `_validate_identifier()` SQL injection protection, bool return values from `db_write`/`db_execute`, `ensure_hook_failures_table()`, and `log_hook_failure()` helper
- `README.md`: corrected stale "Agents: 30" stat to 23; removed false "Constellation 3D graph" claim from ecosystem table cast-desktop entry
- `CONTRIBUTING.md`: corrected `agent_runs` column names (`agent_name`→`agent`, `cost`→`cost_usd`, `duration`→`duration_ms`); replaced phantom `hook_health` table with real `hook_failures` table; updated data-layer description to reference internal `CastDB` class
- `SECURITY.md`: added 0.2.x to supported versions table; clarified that `cast_db.py` is not purely read-only (enforces ALLOWED_TABLES allowlist for extension author writes)

## [0.2.0] — 2026-05-11 — Polish + Ecosystem Cross-Linking

### Added
- Ecosystem cross-link table in README pointing to all CAST Homebrew packages
- CI status badge (GitHub Actions workflow)
- GitHub community files: issue templates, PR template, contributing guide, code of conduct
- Agent count updated from 17 to 30 in README

### Changed
- README polish: ecosystem section with full package table, cross-links to cast-agents, cast-hooks, cast-observe, cast-security, cast-memory, cast-parallel
- Version badge updated from 0.1.0 to 0.2.0

### Notes
- This entry retroactively documents what shipped in v0.2.0. Future releases will have entries committed at release time.

## [0.1.0] — 2026-04-03

### Added

- Textual-based 4-panel TUI dashboard for Claude Code observability
- Active Agents panel with live status, model, and elapsed time
- Today's Stats panel with run count, cost, token usage, error count, and hourly cost sparkline
- Recent Runs panel showing last 20 agent runs with status, cost, duration, and time ago
- System Health panel with agent, hook, skill, and plan file counts plus DB row counts
- 5-second auto-refresh with manual refresh (`r` key)
- Color-coded status indicators (green=DONE, yellow=CONCERNS, red=BLOCKED, blue=running)
- Keyboard navigation (`q`=quit, `r`=refresh, `Tab`=cycle focus)
- `cast-dash` CLI wrapper with `--db`, `setup`, `--version` subcommands
- Automatic Python venv setup with textual dependency
- Homebrew formula for macOS/Linux install (`brew tap ek33450505/cast-dash`)
- BATS test suite
