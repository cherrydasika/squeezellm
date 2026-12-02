# Build prompts

Paste these into Claude Code **one at a time, in order**, from the repo root. Each one is self-contained and ends with tests and a commit.

| # | Prompt | Produces |
|---|---|---|
| 01 | scaffold | plugin manifest, marketplace entry, package.json, folder layout, shared `core/src/` |
| 02 | state-lib | config/run/ledger/limits/calibration read-write helpers |
| 03 | statusline | `adapters/claude-code/bin/squeeze-statusline`: caches limits, renders the meter |
| 04 | ledger-hook | `adapters/claude-code/bin/squeeze-ledger`: Stop hook, measures tokens per turn |
| 05 | budget | `core/bin/squeeze-budget`: headroom estimate, window logic, guards |
| 06 | writer | `core/bin/squeeze-write`: schema validation, secret scrub, manifest |
| 07 | run-cli | `core/bin/squeeze-run`: start/phase/finish/stop/stats/limits/ingest/config/doctor, receipt; Claude Code settings install |
| 08 | tests-demo-release | fixtures, end-to-end test, demo, README polish, v0.1.0 tag |
| 09 | manual-adapter | universal adapter for any chat LLM + contributor template |

Tip: start each prompt with "Read CLAUDE.md and docs/SPEC.md first."
