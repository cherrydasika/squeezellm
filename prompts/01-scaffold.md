Read CLAUDE.md and docs/ first, especially docs/ADAPTERS.md.

Scaffold the SqueezeLLM plugin.

1. Create `.claude-plugin/plugin.json` for a plugin named `squeezellm`, version `0.1.0`, MIT, with a description from the README one-liner. The plugin root is the **repo root** (so the plugin can reach `core/`). Point it at the existing `adapters/claude-code/skills`, `adapters/claude-code/agents` and `adapters/claude-code/commands` folders. Register the **Stop hook** to run `${CLAUDE_PLUGIN_ROOT}/adapters/claude-code/bin/squeeze-ledger`. Check the current Claude Code plugin docs for the exact manifest and hooks format. Don't guess field names. If the docs say component folders can't be remapped, use the closest documented option (e.g. symlinks are NOT acceptable; prefer manifest path fields) and update the paths in README/ARCHITECTURE/ADAPTERS.
2. Create `.claude-plugin/marketplace.json` so `/plugin marketplace add <user>/squeezellm` works.
3. `package.json`: `"type":"module"`, `engines.node >=18`, `"test":"node --test tests/"`, and no dependencies.
4. Create `core/bin/`, `core/src/`, `adapters/claude-code/bin/` and `adapters/claude-code/src/`. `.gitignore` already exists (a Python template plus a SqueezeLLM block). Check it doesn't ignore any of our folders (it ignores `lib/`, which is why we use `core/src/`).
5. `core/src/paths.js`: resolve `SQUEEZELLM_HOME` (default `~/.squeezellm`), plugin root, and tmp dir per run.
6. `core/src/fmt.js`: `fmtTokens(n)` → `980`, `1.2k`, `48.3k`, `1.4M`; `bar(fraction, width)` using `█░` and `▕▏`; `relTime(epoch)` → `9h`, `Fri 09:00`; colour helpers that respect `NO_COLOR`.
7. Add LICENSE (MIT, holder "SqueezeLLM contributors").

Tests: `tests/fmt.test.js` covering fmtTokens edges (0, 999, 1000, 1049, 1_250_000) and bar widths.
Commit: `chore: scaffold plugin`.
