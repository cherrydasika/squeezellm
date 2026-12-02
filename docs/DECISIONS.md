# Design Decisions

## D1. Skill, slash command, MCP server, or standalone CLI?

**Decision: a Claude Code plugin with one user-invoked skill (`squeeze`), a few slash commands, subagents, a status-line script and a Stop hook.**

| Option | Verdict | Why |
|---|---|---|
| **Skill (user-invoked)** | ✅ core | You asked for "when I call it, the token count goes up". A skill with `disable-model-invocation: true` runs **only** when you type `/squeeze`, so it never burns tokens on its own. The skill is a prompt, so behaviour can be tuned without code. |
| Auto-invoked skill | ❌ | If Claude decided to squeeze by itself, it could burn quota you needed. Consent comes first. |
| Subagents | ✅ engine | Parallel subagents are how we burn tokens *usefully*: each one explores a branch in its own context and writes shards. They also keep the main conversation context clean. |
| Status line script | ✅ meter | It's the only place Claude Code passes `rate_limits` (5h and 7d used % plus reset time) to user code, and it's always visible, which makes it the natural home for the meter. |
| Stop hook | ✅ ledger | It runs after every turn, so it can read the transcript's per-message `usage` and record exact tokens. That's how "normal vs squeezed" gets **measured**, not guessed. |
| MCP server | ❌ (v1) | Too heavy for a fun repo; it adds a process and setup steps. Maybe v2 for a dataset browser. |
| Standalone API script | ❌ | It would use API billing, not the subscription. That defeats the purpose. |

## D2. Can we get "subscription end date" and "tokens left" from an API?

**Short answer: partly. We combine what's exposed, a calibrated estimate, and one manual input.**

| Need | Source | Notes |
|---|---|---|
| Weekly limit used % + reset time | Status-line JSON: `rate_limits.seven_day.used_percentage`, `rate_limits.seven_day.resets_at` | Pro/Max only, and only after the first API response in a session. **May be absent**, so always handle missing data. |
| 5-hour session used % + reset | `rate_limits.five_hour.*` | Same caveats. Used to avoid hitting a 5h wall mid-squeeze. |
| Tokens actually used per turn | Transcript JSONL at `transcript_path` (each assistant message carries `usage`) | Exact. Read by the Stop hook. |
| Billing renewal / subscription end date | **Not exposed.** | Asked once in `/squeeze-setup`, stored locally. |
| "Tokens left" as an absolute number | **Not exposed.** Plans report %, not tokens. | **Calibrate:** record (Δ tokens, Δ weekly %) across turns, estimate *tokens per 1%*, then `remaining_tokens ≈ (100 − used% − reserve%) × tokens_per_pct`. Always labelled **est.** |

Fallback when `rate_limits` is missing (API-key users, older versions): the user enters the % shown by `/usage`, or picks a fixed budget (e.g. 50k / 200k / 500k tokens).

We do **not** use undocumented or auth-requiring endpoints. This is a public repo, with no tokens and no scraping of session cookies.

## D3. What counts as "the end of subscription"?

Two clocks. Whichever comes first opens the **squeeze window**:

1. **Weekly reset** (`seven_day.resets_at`): the real "use it or lose it". Window = last 24h.
2. **Renewal / cancellation date** (user-entered): window = last 3 days.

Outside the window, `/squeeze` still works, but it first warns: *"Your week resets in 5 days. Squeezing now may leave you short."* Then it asks to confirm.

## D4. How is "normal" measured?

Phase 1 of every squeeze answers the question **exactly as Claude normally would**, with no tools and no expansion. Then the Stop hook records that turn's tokens as `normal`. Everything after that, until the receipt, is `squeezed`. `invested = squeezed − normal`. The ratio is measured, not invented.

## D5. When to ask the user to narrow down

If the estimated budget for the chosen level is more than ~3× what a single broad pass needs (a default threshold of ~60k tokens), Claude proposes 4–8 sub-branches and lets the user multi-select. Example for "what is a car": *How cars work · Other means of transport · EV vs combustion · History · Buying & ownership · Safety engineering*. With a small budget, it skips the question and does one focused pass.

## D6. Output format

JSONL shards plus a manifest. JSONL is the common denominator for evals, RAG and fine-tuning tooling. See `DATASET_SCHEMA.md`.
