Read CLAUDE.md and docs/TOKEN_METER.md first.

Build `adapters/claude-code/bin/squeeze-statusline`. Claude Code pipes session JSON to it on stdin. Check the current status line docs for the field list. Relevant fields: `session_id`, `transcript_path`, `cost.total_cost_usd`, `context_window.*`, and (Pro/Max only, may be absent) `rate_limits.five_hour.{used_percentage,resets_at}` and `rate_limits.seven_day.{used_percentage,resets_at}`.

Behaviour:
1. Parse stdin defensively. On any error, print `🍋` plus the wrapped command's output and exit 0.
2. If `rate_limits` is present: compare it with the previous `readLimits()`. If `seven_day.used_percentage` rose by ≥0.5, compute the Δprocessed tokens from the ledger since the previous `captured_at`, then `addCalibrationSample`. Then `writeLimits`.
3. If `config.statusline_wrapped_cmd` is set, run it with the same stdin (5s timeout, `execFileSync` with a shell only if needed) and print its output first.
4. Render one of the three states from TOKEN_METER.md:
   - **running:** `readRun().phase` is normal or squeeze. Show the progress bar = spent/budget, normal, squeezed, invested, rows (count lines in tmp shards, cached), and the multiplier.
   - **window open:** weekly reset < 24h away or renewal < 3 days away, with headroom above the reserve.
   - **idle:** week %, reset time, est. left (`(100 − used − reserve) × tokensPerPct`, prefixed `~` and suffixed `est.`), and when the window opens.
   - If `rate_limits` was never seen: `🍋 meter warming up — send a message` or, for API-key users, `🍋 manual budget mode`.
5. Max 2 lines and < 50 ms. Don't scan the whole ledger each time; cache aggregates for the current run in `run.json`.

Tests: pipe fixture JSONs (with/without rate_limits, running/idle/window) and snapshot the output with `NO_COLOR=1`. Add a test that malformed JSON still exits 0.
Commit: `feat(meter): status line token meter`.
