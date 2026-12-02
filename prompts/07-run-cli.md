Read CLAUDE.md, docs/TOKEN_METER.md, docs/ADAPTERS.md and all the files in adapters/claude-code/commands and adapters/claude-code/skills first. They call these subcommands, so match their flags exactly.

Build `core/bin/squeeze-run` with subcommands:

- `start --phase normal --args "<raw>"`: parse the args (question, `--work [path]`, `--level`, `--out`, `--dry-run`). Slugify the topic (lowercase, short noun phrase, max 40 chars), create `run_id` (timestamp + 4 hex), and write run.json. Print JSON `{run_id, slug, parsed, config}`, or `{error:"no_config"}`.
- `phase <normal|squeeze>`: update run.json.
- `finish`: compute the final aggregates from the ledger (the source of truth) and render the **receipt box** exactly as in TOKEN_METER.md (40-ish chars wide, bars scaled to squeezed = full width). Print it plus the one-liner. Mark the run done and append a run summary to `~/.squeezellm/runs.jsonl`.
- `stop`: set stop_flag. Print `stopping` or `no active run`.
- `stats [topic] [--html]`: lifetime and per-topic table from runs.jsonl. With `--html`, write a self-contained `receipt.html` into out_dir: inline CSS and an inline SVG bar chart of normal vs invested per topic, plus totals and "tokens rescued before reset". Use no external assets, and make it look good in light and dark modes.
- `limits --five-hour-pct N --five-hour-resets EPOCH --weekly-pct N --weekly-resets EPOCH [--manual]`: the **adapter contract A1** (see docs/ADAPTERS.md). Writes limits.json and adds a calibration sample like the status line does. Move that logic into `core/src/limits.js` and have the Claude Code status line import it.
- `ingest --session ID --processed N --output N [...] [--sidechain] [--estimated]`: the **adapter contract A2**. Appends a ledger entry tagged with the active run's phase. Move the shared logic into `core/src/ledger.js` and have the Claude Code Stop hook import it.
- `config --set k=v ...`: validate and write.
- `doctor`: report the Node version, state dir, config presence, whether rate_limits was ever seen, whether the status line is installed, and whether the hook is registered.
- `install-statusline` / `uninstall-statusline`: Claude Code-specific, so implement this in `adapters/claude-code/src/settings.js` and have `squeeze-run` delegate to it. It edits `~/.claude/settings.json`. Back it up first to `settings.json.squeezellm.bak`. If there's an existing `statusLine.command`, store it in `config.statusline_wrapped_cmd`, then set ours. Print a diff. Uninstall restores the original.

Tests: the receipt snapshot from a fixture ledger (normal 1200, squeezed 10400, rows 148 → ×8.7), the arg parsing, and the settings install/uninstall round-trip on a temp HOME.
Commit: `feat(cli): run lifecycle, receipt, stats, setup helpers`.
