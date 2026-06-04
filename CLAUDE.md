# cast-dash

## Install
```bash
bash install.sh
# or: cast-dash setup  (creates ~/.claude/venv/ and pip-installs textual)
```
Requires Python 3.9+. Textual is the only non-stdlib dep; installed into `~/.claude/venv/` — not a project venv.

## Run
```bash
cast-dash               # launches TUI (default subcommand)
cast-dash --db /path/to/cast.db   # override DB path at launch
```

## Test
```bash
bats tests/cast-dash.bats
```

## Non-obvious
- Reads `~/.claude/cast.db` by default. Override with `CAST_DB_PATH=/path/to/fixture.db cast-dash` — required for local testing without a live CAST install.
- `CAST_CONFIG_DIR` is set automatically by `bin/cast-dash` to point at `config/` (or the Homebrew install dir); override only if running `scripts/cast-dash.py` directly.
- The CLI wrapper (`bin/cast-dash`) resolves the Python binary from `~/.claude/venv/bin/python3` first, falling back to system `python3`. Run `cast-dash setup` if textual import fails.
- `config/model-pricing.json` is copied to `~/.claude/config/` by `install.sh` and read at runtime for cost display.
