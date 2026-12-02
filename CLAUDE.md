# CLAUDE.md: building SqueezeLLM

You are building SqueezeLLM, a Claude Code plugin. **Read `docs/SPEC.md` first; it is the source of truth.** Then read DECISIONS, ADAPTERS, ARCHITECTURE, TOKEN_METER and DATASET_SCHEMA.

## Layout rule
`core/` must never import from or mention a specific tool. Anything Claude Code-specific lives in `adapters/claude-code/`. Adapters talk to the core through `core/src` imports (Node adapters) or the `squeeze-run limits|ingest` CLI (everything else).

## Ground rules
- **Public repo.** Never commit secrets, tokens, personal paths, or real user data. Test fixtures are synthetic.
- **Zero runtime dependencies.** Scripts are Node ≥18 ESM using only built-ins (`fs`, `path`, `os`, `crypto`, `readline`, `node:test`). Each `*/bin/*` file has a shebang and is executable.
- **The prompts in `adapters/claude-code/{skills,agents,commands}` and `adapters/manual/` are already written.** Don't rewrite them. Only touch them if a build step needs a path or flag changed, and say why in the commit.
- **No undocumented or authenticated endpoints.** Quota comes only from status-line `rate_limits`, transcript `usage`, and user input.
- Every script must handle missing or partial input gracefully (absent `rate_limits`, empty ledger, first run) and never crash the status line. If something fails, print a minimal fallback line.
- Shared state lives in `~/.squeezellm/` (override with the `SQUEEZELLM_HOME` env var for tests). Writes are atomic (temp file + rename).
- The status line must render in < 50 ms: no network, no full transcript scans (keep an incremental offset).

## Build order
Work through `prompts/01-*.md` → `prompts/09-*.md` in order. After each prompt: run the tests, then commit with a conventional message (`feat(meter): …`).

## Definition of done
All the success criteria in SPEC §7 pass, `npm test` is green, and `examples/demo-session.md` can be reproduced with the fixture transcripts.
