Read CLAUDE.md, docs/SPEC.md §5 and docs/ARCHITECTURE.md first.

Build `core/src/state.js`, the only module that touches `~/.squeezellm/`.

Functions (all sync, atomic writes via temp file + rename, create dirs as needed):
- `readConfig()` / `writeConfig(patch)`. Fields: `renewal_date` (ISO or null), `plan`, `reserve_pct` (default 10), `default_level` (default "squeeze"), `out_dir` (default "./squeeze-data"), `extra_usage_ack` (bool), `statusline_wrapped_cmd` (string|null), `tokens_per_pct_default` (by plan).
- `readLimits()` / `writeLimits(rate_limits)`. Store `{five_hour, seven_day, captured_at}`. Treat it as stale after 15 min.
- `readRun()` / `writeRun(patch)` / `clearRun()`. Fields: `run_id`, `topic`, `slug`, `phase` (normal|squeeze|done), `level`, `budget_tokens`, `started_at`, `stop_flag`, `questions`, `session_id`.
- `appendLedger(entry)` and `readLedger({run_id?, since?})`. Entry fields: `ts`, `session_id`, `run_id|null`, `phase` (normal|squeeze|other), `processed`, `output`, `input`, `cache_creation`, `cache_read`, `is_sidechain`.
- `addCalibrationSample({tokens, pct})` and `tokensPerPct()`. Returns the median of the last 20 samples with pct ≥ 0.5, or `config.tokens_per_pct_default` if there are fewer than 3 samples. Also return `{value, samples, source: "measured"|"default"}`.

Plan defaults for `tokens_per_pct_default` should be clearly-labelled **placeholders**, kept in one exported constant with a comment saying "rough guesses; calibration replaces these". Don't claim they're official.

Tests: use a temp `SQUEEZELLM_HOME`. Cover the round-trips, the stale limits check, the calibration median, and the fallback.
Commit: `feat(state): local state helpers`.
