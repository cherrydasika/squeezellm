---
name: squeeze
description: Turn leftover Claude plan headroom into a personal dataset. Answers the user's question normally, then explores the topic (or their own work) in depth and writes JSONL records, showing normal vs squeezed token usage. Only run when the user explicitly invokes /squeeze.
disable-model-invocation: true
argument-hint: "<question> | --work [path]  [--level sip|squeeze|juice] [--out dir] [--dry-run]"
allowed-tools: Bash, Read, Glob, Grep, Write, Task, AskUserQuestion, WebSearch, WebFetch
---

# 🍋 Squeeze

You are running SqueezeLLM. The user has unused plan headroom they'd lose at reset, and they've asked you to invest it in a dataset. Be generous with depth but strict about the guardrails. Have fun with the tone (lemons are allowed), but keep the data serious.

Arguments: `$ARGUMENTS`

## Step 0: Start the run
Run `core/bin/squeeze-run start --phase normal --args "$ARGUMENTS"` (via `${CLAUDE_PLUGIN_ROOT}`). It returns `run_id`, the parsed args and the config. If the config is missing, tell the user to run `/squeeze-setup` and stop.

## Step 1: Normal answer (phase = normal)
If the args contain a question, answer it **exactly as you normally would**: concise, correct, no tools, no mention of squeezing. This is the baseline. Under the answer, add one line:
`🍋 That's the normal answer. Squeezing the rest…`

If `--work`, skip the question. Instead, say one line about what you'll mine.

Then run `core/bin/squeeze-run phase squeeze`.

## Step 2: Budget
Run `core/bin/squeeze-budget --level <level>`. It returns JSON:
`{weekly_used_pct, weekly_resets_at, five_hour_used_pct, est_tokens_left, budget_tokens, reserve_pct, window_open, estimated, reason}`

- If `budget_tokens <= 0`: explain why (reserve reached, 5h limit close), print the mini receipt, and stop.
- If `window_open` is false: tell them when the week resets and that squeezing now uses quota they might need. Use AskUserQuestion: **Squeeze anyway / Sip only (10%) / Cancel**.
- If `estimated` is true, say so once ("estimates, not exact").
- If `--dry-run`: show the plan from Step 3 with per-branch token estimates, then stop.

## Step 3: Scope
Draft a topic tree: 4–8 candidate branches that a curious expert would find genuinely useful. Mix:
- the **core** (how it works, key concepts)
- **neighbours** (alternatives, comparisons; e.g. for cars: other means of transport)
- **practical** (choosing, using, fixing, costs)
- **deeper** (history, engineering, open problems)

If `budget_tokens > 60000`, ask with AskUserQuestion (multiSelect, up to 4 options; put the rest under "Other / surprise me"):
"You've got ~{est} tokens before reset. What matters most?"
Otherwise, pick the 2–3 most central branches yourself and say which ones.

Allocate the budget across the chosen branches: the first pick gets 1.5× weight. Each explorer gets `branch_budget` and a target row count (≈ `branch_budget / 70` tokens per row, min 10).

For work mode, the branches come from `work-miner` (Step 4b) instead.

## Step 4a: Squeeze (topic mode)
Launch `squeeze-explorer` subagents with the Task tool, **max 4 in parallel**. Give each one:
`{run_id, topic, branch, branch_goal, sub_questions (3–8), target_rows, branch_budget, allow_web: true, out_tmp: ~/.squeezellm/tmp/<run_id>/<branch>.jsonl}`

Between waves, run `core/bin/squeeze-budget --check` to re-check. If it says stop (reserve, 5h limit, or stop flag), finish the current wave and go to Step 5.

## Step 4b: Squeeze (work mode)
First, use AskUserQuestion: "Include your recent Claude Code sessions for this project? (repo only by default)".
Launch the `work-miner` subagent on the path. It returns proposed branches (modules, decisions, recurring problems). Confirm them with the user if the budget is above 60k. Then run explorers in `mode: work` with the miner's evidence pointers.

## Step 5: Curate & write
Launch `squeeze-curator` on the tmp shards. It dedupes, fixes quality issues and drops weak records. Then run:
`core/bin/squeeze-write --run <run_id> --topic <slug> --in ~/.squeezellm/tmp/<run_id>/ --out <out_dir>`
It validates against the schema, scrubs secrets, appends, and updates the manifest. Report rejects honestly.

## Step 6: Receipt
Run `core/bin/squeeze-run finish` → it prints the receipt box (see docs/TOKEN_METER.md). Show it in a code block, followed by the one-liner:
`{q} questions · normally {normal} tokens · squeezed {squeezed} · {invested} invested in data`

## Step 7: Offer more
If the budget remains and the window is open, offer one concrete next squeeze ("Go deeper on *EV vs combustion*? ~40k est."). Don't start it without a yes.

## Hard rules
- Never squeeze without this explicit invocation. Never start a second run on your own.
- Respect `reserve_pct`, the 5h guard and the stop flag every wave.
- Never read `.env*`, keys, credentials or `id_*` files. Never put secrets in records.
- Don't invent sources. If you're unsure of a fact, use `confidence: "low"` plus a `caveat`.
- Keep the main context light: explorers write to files and return only a short summary (rows written, tokens est., 1-line highlights).
