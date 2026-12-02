# Adapters: running SqueezeLLM on any LLM tool

SqueezeLLM is split into a **host-agnostic core** and thin **adapters**, one per tool.

```
core/                      ← same for every tool
  src/   state, budget maths, schema, scrub, receipt, formatting
  bin/   squeeze-run · squeeze-budget · squeeze-write
adapters/
  claude-code/             ← v0.1, full featured (live meter, measured tokens)
  manual/                  ← works in ANY chat LLM: paste a prompt, enter your % by hand
  <your-tool>/             ← contributions welcome
```

## What the core does (never host-specific)
- Budget maths, the squeeze window, the reserve, the 5h guard and the money guard
- The ledger, calibration, run lifecycle, receipt and stats
- Dataset validation, secret scrubbing, dedupe and the manifest

## What an adapter must provide
Every adapter answers three questions. Each one has a **live** option and a **fallback**.

| # | Contract | Live (best) | Fallback (always works) |
|---|---|---|---|
| A1 | **Usage signal**: % of the limit used + reset time | Read from the tool (e.g. Claude Code status-line `rate_limits`) → `squeeze-run limits …` | The user types their % and reset from the tool's usage page → `squeeze-run limits --manual …` |
| A2 | **Token source**: tokens per turn, tagged by phase | Parse the tool's logs/usage fields → `squeeze-run ingest …` | Estimate from text (chars ÷ 4) → `squeeze-run ingest --estimated …` |
| A3 | **Invocation**: how the user starts a squeeze, and how the model follows the method | Native command/skill/extension that loads the squeeze prompts | Paste `adapters/manual/SQUEEZE_PROMPT.md` into any chat |

Optional:
- **A4 Meter surface:** a status line, panel or title bar. Without one, the receipt is printed in chat.
- **A5 Parallelism:** subagents, if the tool has them. Without them, the model explores branches one after another.

### Core CLI the adapters call
```
squeeze-run limits  --five-hour-pct N --five-hour-resets EPOCH --weekly-pct N --weekly-resets EPOCH [--manual]
squeeze-run ingest  --session ID --processed N --output N [--input N --cache-creation N --cache-read N] [--sidechain] [--estimated]
squeeze-run start | phase | finish | stop | stats | config | doctor
squeeze-budget --level … | --check
squeeze-write  --run … --topic … --in … --out …
```
`ingest` tags the phase from the active run automatically. Anything marked `--manual`/`--estimated` makes the receipt and meter show **est.**

## Adapter fidelity levels
| Level | A1 | A2 | A4 | Example |
|---|---|---|---|---|
| 🍋🍋🍋 Full | live | live | live meter | Claude Code |
| 🍋🍋 Partial | manual | live | receipt only | a CLI that logs usage but doesn't expose limits |
| 🍋 Manual | manual | estimated | receipt only | any chat app |

## Writing a new adapter (checklist)
1. Create `adapters/<tool>/README.md` stating the fidelity level and which contracts are live.
2. Implement A1/A2 by calling the core CLI (or importing `core/src` if it's Node).
3. Wrap the squeeze method in the tool's native command format. Reuse the wording of `adapters/claude-code/skills/squeeze/SKILL.md`, replacing tool names (Task, AskUserQuestion) with the tool's equivalents or plain-text fallbacks.
4. Add fixtures + tests under `tests/adapters/<tool>/`.
5. **Do not** use undocumented or authenticated endpoints, or scrape session cookies. If a tool doesn't expose usage, use the manual fallback.

## Pay-per-token warning (applies to all adapters)
Squeezing only "saves" anything on **subscription plans with resetting limits**. On pay-per-token API billing, every squeezed token costs money. Adapters must detect API-key or pay-per-use mode where possible and default to `--dry-run`, showing the estimated cost before doing anything.
