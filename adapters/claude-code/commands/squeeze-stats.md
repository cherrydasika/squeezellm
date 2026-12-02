---
description: Show the SqueezeLLM receipt — normal vs squeezed vs invested tokens, rows written, per topic and lifetime.
argument-hint: "[topic] [--html]"
allowed-tools: Bash, Read
---

Run `${CLAUDE_PLUGIN_ROOT}/core/bin/squeeze-run stats $ARGUMENTS`.

Show the receipt it prints inside a code block, exactly as printed. Then add **one** sentence of commentary (for example the best multiplier, or the topic with the most rows). Keep it playful but short.

If `--html` was passed, tell the user the path of the generated receipt page.
If the ledger is empty, say "No squeezes yet. Your lemons are still whole 🍋" and suggest `/squeeze <question>`.
