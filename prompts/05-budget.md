Read CLAUDE.md, docs/SPEC.md §3.3 and §6, and docs/DECISIONS.md D2, D3 and D5 first.

Build `core/bin/squeeze-budget`. The skill calls it and it prints JSON.

`squeeze-budget --level sip|squeeze|juice`:
```
{weekly_used_pct, weekly_resets_at, five_hour_used_pct, five_hour_resets_at,
 tokens_per_pct, calibration_source, est_tokens_left, budget_tokens,
 reserve_pct, hard_stop_pct, window_open, window_reason, ask_scope, estimated, reason}
```
Logic:
- `hard_stop_pct` = `100 − reserve_pct`, and `min(…, 95)` if `!extra_usage_ack`.
- `est_tokens_left` = max(0, hard_stop_pct − weekly_used) × tokens_per_pct.
- Level fraction: sip 0.10, squeeze 0.40, juice 1.0. `budget_tokens` = floor(est_tokens_left × fraction).
- 5h guard: if `five_hour_used_pct ≥ 90`, set `budget_tokens = 0` with a `reason` that includes the reset time.
- `window_open`: weekly reset within 24h, or `renewal_date` within 3 days. `window_reason` says which.
- `ask_scope` = budget_tokens > 60000.
- If limits are missing or stale: `estimated: true`. Use the `--manual-pct` arg if given, else a fixed budget by level (25k/100k/250k), with `reason: "no live limits; fixed budget"`.

`squeeze-budget --check` (between waves): prints `{continue: bool, reason, spent, budget}`. It stops if spent ≥ budget, the stop flag is set, weekly ≥ hard_stop_pct, or 5h ≥ 90.

Tests: a table-driven set of 12+ cases covering the window edges, missing limits, the reserve, the extra-usage cap, and the 5h guard.
Commit: `feat(budget): headroom estimate and guards`.
