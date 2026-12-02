# SqueezeLLM: Product Spec (source of truth)

## 1. One-liner
Turn unused Claude plan headroom into a personal dataset, and show how much "extra" was invested compared with normal usage.

## 2. Users & jobs
- **Curious learner:** "I have quota left and it resets tomorrow. Make me a deep knowledge pack on X."
- **Builder:** "Capture what I've been working on (repos, decisions, bugs) as a dataset before my plan renews."
- **Show-off:** "Show me the receipt: 3 questions, 1k normal, 10k squeezed."

## 3. Modes

### 3.1 Topic mode: `/squeeze <question>`
1. **Normal answer.** Answer the question as Claude normally would, concise and complete. No tools.
2. **Budget check.** Read state (see §5). Compute `budget_tokens` from the level and the reserve.
3. **Scope.** If the budget is large (D5), propose 4–8 branches and ask the user to multi-select. Otherwise pick the 2–3 most central branches automatically.
4. **Plan.** Build a topic tree: branch → 3–8 sub-questions each. Allocate the budget per branch, weighted by user priority.
5. **Squeeze.** Dispatch `squeeze-explorer` subagents (max 4 in parallel). Each one returns records in the schema.
6. **Curate.** The `squeeze-curator` subagent dedupes, checks consistency, and flags uncertain facts.
7. **Write.** Append shards to `./squeeze-data/<slug>/`, then update `manifest.json`.
8. **Receipt.** Print the Squeeze Receipt (see TOKEN_METER.md).
9. **Continue?** If the budget remains and the window is open: "You still have ~X est. tokens. Go deeper on [branch]?"

### 3.2 Work mode: `/squeeze --work [path]`
Sources (read-only, local, the user's own):
- the current repo: README, CLAUDE.md, docs, `git log` (last 90 days), and the structure of key modules
- recent Claude Code transcripts for **this project only** (`~/.claude/projects/<project>/*.jsonl`), last 14 days
Output: decision records, "how X works in my codebase" Q&A, gotchas and fixes, a glossary of internal terms.
Ask first: "Include session transcripts? (y/N)". Default is repo-only.

### 3.3 Levels
`--level sip|squeeze|juice` (default `squeeze`): 10% / 40% / 100% of headroom above the reserve.

## 4. Commands
| Command | Spec |
|---|---|
| `/squeeze` | Loads the skill. Args: question, `--work`, `--level`, `--out <dir>`, `--dry-run` (plan + estimate only, no squeeze). |
| `/squeeze-setup` | Interactive: renewal date, reserve % (default 10), default level, output dir, enable status line, confirms Extra Usage is OFF or sets a hard stop. Writes `~/.squeezellm/config.json`. |
| `/squeeze-stats` | Lifetime and per-topic receipt from the ledger. Optional `--html` for a shareable receipt page. |
| `/squeeze-stop` | Sets a stop flag. Explorers finish their current record, then the curator finalises. |

## 5. State & files (all local)
```
~/.squeezellm/
  config.json        # renewal_date, reserve_pct, default_level, out_dir, extra_usage_ack
  limits.json        # latest rate_limits snapshot, written by the status line {five_hour, seven_day, captured_at}
  calibration.json   # samples of (tokens_delta, weekly_pct_delta) → tokens_per_pct estimate
  ledger.jsonl       # one line per turn: session, phase(normal|squeeze|other), tokens, topic, ts
  run.json           # current run: topic, phase, budget, spent, rows, stop_flag
./squeeze-data/<slug>/
  manifest.json
  qa.jsonl  explain.jsonl  instruct.jsonl  decisions.jsonl (work mode)
```

## 6. Guardrails (must-have)
- G1 **Reserve:** never squeeze below `reserve_pct` of the weekly limit, or within 10% of the 5h limit. Pause and offer to resume after the 5h reset.
- G2 **Money:** if the user hasn't confirmed Extra Usage is off (`extra_usage_ack`), treat 95% weekly as a hard stop.
- G3 **Consent:** never auto-run. Outside the window, confirm explicitly.
- G4 **Privacy:** scrub secrets (keys, tokens, `.env` values, emails, private URLs) before writing. Work mode never reads `.env*`, `*.pem`, `id_*`, or credentials files.
- G5 **Truthfulness:** every record has `confidence` and, if a web search was used, `sources`. Explorers must not invent citations.
- G6 **Idempotent writes:** append-only shards. The manifest has hashes, so a re-run on the same topic skips duplicates.
- G7 **Fail soft:** missing `rate_limits` → fall back to a manual or fixed budget, and label everything as estimated.

## 7. Success criteria
- `/squeeze what is a car` with ~200k est. headroom → asks the branch question, writes ≥100 valid rows, prints a receipt with normal < 2k and invested > 20k.
- `--dry-run` spends < 3k tokens.
- `/squeeze-stop` ends within one explorer record.
- Every JSONL line validates against the schema.
- No network calls except Claude's own tools (optional WebSearch inside explorers).

## 8. Out of scope (v1)
Uploading datasets anywhere, fine-tuning, multi-account, claude.ai web (Claude Code only).
