Read CLAUDE.md, docs/TOKEN_METER.md "Accounting rules" and docs/ARCHITECTURE.md "Phase tagging" first.

Build `adapters/claude-code/bin/squeeze-ledger`, the Stop hook. Claude Code passes hook JSON on stdin, including `session_id` and `transcript_path`. Check the current hooks docs for the exact fields.

1. Read the transcript JSONL **incrementally**: keep `{transcript_path: byte_offset}` in `~/.squeezellm/offsets.json` and only parse new lines.
2. For each new assistant message with `message.usage`, sum `input_tokens`, `output_tokens`, `cache_creation_input_tokens` and `cache_read_input_tokens`. Detect sidechain/subagent messages (an `isSidechain`-style flag; verify the real field name in a real transcript, and handle subagent transcripts if they're stored separately).
3. Tag the phase from `readRun()`. If there's no active run, or the session differs, use `other`.
4. Append **one ledger entry per Stop** (the aggregate of the new messages), not per message.
5. Update the cached aggregates in `run.json` (normal, squeezed, output) so the status line stays fast.
6. Always exit 0 within 2 s. Never print to stdout (hook output can surface in the UI). Log errors to `~/.squeezellm/ledger.log`, keeping the last 200 lines.

Tests: synthetic transcript fixtures (normal turn, squeeze turn with sidechain messages, a partially written last line) and offset resume.
Commit: `feat(ledger): measure tokens per turn via Stop hook`.
