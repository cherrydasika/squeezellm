Read CLAUDE.md, docs/ADAPTERS.md and adapters/manual/ first.

Harden the manual adapter so SqueezeLLM works with any LLM.

1. `squeeze-write` must accept a raw mixed-type JSONL file (as pasted from chat), and also a markdown/text file containing ```jsonl fences, extracting the records from the fences. Tolerate trailing commas and stray prose lines: skip them and count them as `rejected.parse`.
2. Add `squeeze-run limits --manual` and `squeeze-run ingest --estimated --chars N` (tokens = ceil(chars/4)) so a manual session can still produce a receipt with `/squeeze-stats` (labelled est.).
3. Add `squeeze-run manual-receipt --file <transcript.txt>`. It's given a saved chat transcript, finds the text before the `🍋 That's the normal answer` line (= normal) and the full text (= squeezed), and prints the receipt with est. numbers.
4. Add an `adapters/_template/` folder with README stub + checklist from ADAPTERS.md for contributors.
5. Tests: fenced-markdown extraction, mixed junk lines, the manual receipt from a fixture transcript, and estimated labelling.
6. Update README "Works with" section: Claude Code (full), any chat LLM (manual), and "add your tool" linking to docs/ADAPTERS.md.

Commit: `feat(manual): universal adapter for any LLM`.
