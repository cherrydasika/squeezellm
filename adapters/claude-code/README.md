# Claude Code adapter

**Fidelity:** 🍋🍋🍋 Full

| Contract | How |
|---|---|
| A1 usage signal | Status-line JSON `rate_limits.five_hour` / `rate_limits.seven_day` (Pro/Max; may be absent → manual fallback) |
| A2 token source | Stop hook reads `usage` from the session transcript at `transcript_path` |
| A3 invocation | Plugin: `/squeeze` skill (user-invoked only) + `/squeeze-setup`, `/squeeze-stats`, `/squeeze-stop` |
| A4 meter | Status line (wraps any existing status line) |
| A5 parallelism | Subagents: `squeeze-explorer`, `squeeze-curator`, `work-miner` |

```
adapters/claude-code/
  skills/squeeze/SKILL.md     ← orchestrator prompt (written)
  agents/*.md                 ← subagent prompts (written)
  commands/*.md               ← slash commands (written)
  bin/squeeze-statusline      ← built by prompts/03
  bin/squeeze-ledger          ← built by prompts/04
  src/settings.js             ← ~/.claude/settings.json install/uninstall (prompts/07)
```
The plugin manifest lives at the repo root in `.claude-plugin/`, so the plugin can reach `core/`.
