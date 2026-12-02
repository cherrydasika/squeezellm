# Architecture

> This diagram shows the **Claude Code adapter**. The core (budget, ledger, writer, receipt) is shared by all adapters. See ADAPTERS.md.

```
 ┌──────────────────────── Claude Code (adapters/claude-code) ────────────────────────┐
 │                                                                                    │
 │  user ──/squeeze──▶ skills/squeeze/SKILL.md   (orchestrator, main context)         │
 │                       1 normal answer                                              │
 │                       2 core/bin/squeeze-budget  → headroom, window, guards        │
 │                       3 AskUserQuestion (branches)                                 │
 │                       4 Task → agents/squeeze-explorer.md  ×N (parallel ≤4)        │
 │                       5 Task → agents/squeeze-curator.md                           │
 │                       6 core/bin/squeeze-write → ./squeeze-data/<slug>/*.jsonl     │
 │                       7 core/bin/squeeze-run finish → receipt                      │
 │                                                                                    │
 │  statusLine ──stdin JSON──▶ bin/squeeze-statusline                                 │
 │                               • rate_limits → core/src/limits (A1) + calibration   │
 │                               • run.json aggregates → renders meter (A4)           │
 │                                                                                    │
 │  Stop hook ───────────────▶ bin/squeeze-ledger                                     │
 │                               • transcript usage → core/src/ledger (A2)            │
 │                               • tags phase from run.json                           │
 └────────────────────────────────────────────────────────────────────────────────────┘
                     all state: ~/.squeezellm/   ·   all data: ./squeeze-data/
```

## Components

| Component | Type | Owner prompt |
|---|---|---|
| `.claude-plugin/plugin.json`, `marketplace.json` | config | prompts/01 |
| `adapters/claude-code/bin/squeeze-statusline` | script (Node, zero deps) | prompts/03 |
| `adapters/claude-code/bin/squeeze-ledger` | script (Node, zero deps) | prompts/04 |
| `core/bin/squeeze-budget` | script: prints budget JSON for the skill | prompts/05 |
| `core/bin/squeeze-write` | script: validate + scrub + append + manifest | prompts/06 |
| `core/bin/squeeze-run` | lifecycle, receipt, stats, adapter CLI (`limits`, `ingest`) | prompts/07 |
| `adapters/manual/SQUEEZE_PROMPT.md` | prompt ✅ written (any chat LLM) | prompts/09 hardens it |
| `adapters/claude-code/skills/squeeze/SKILL.md` | prompt ✅ written | — |
| `adapters/claude-code/agents/*.md` (explorer, curator, work-miner) | prompts ✅ written | — |
| `adapters/claude-code/commands/*.md` | prompts ✅ written | — |
| `tests/` | fixtures + node:test | prompts/07 |

**Why scripts for budget and writing?** Arithmetic and schema validation should be deterministic. The skill calls `squeeze-budget` and `squeeze-write` through Bash instead of doing the math in-model.

## Phase tagging
The skill writes `run.json.phase = "normal"` before answering and `"squeeze"` after. The Stop hook reads the current phase when it logs the turn. Subagent usage shows up in the transcript (sidechain messages) and is counted as `squeeze`.

## Calibration loop
Every time the status line runs with fresh `rate_limits`, it compares the result with the previous snapshot. If weekly % rose by ≥0.5 and the ledger shows Δtokens over the same interval, it appends a sample. `tokens_per_pct` is the median of the last 20 samples. With fewer than 3 samples, it uses a conservative default per plan, asked during setup.

Caveat to show users: other clients (claude.ai, Desktop) share the limit, so samples can be noisy. The median helps.
