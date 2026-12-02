# Manual adapter: SqueezeLLM in any chat LLM

**Fidelity:** 🍋 Manual. The usage signal is typed by you, tokens are estimated, and there's no live meter.

1. Check your remaining usage on your provider's usage page.
2. Open `SQUEEZE_PROMPT.md`, copy everything below the line, fill in the blanks, and paste it into the chat.
3. Copy each ```jsonl block into a file, e.g. `squeeze-data/<topic>/raw.jsonl`.
4. Optional, but recommended. Validate, scrub and dedupe with the core writer:
   ```
   core/bin/squeeze-write --run manual-<date> --topic <slug> --in squeeze-data/<topic>/ --out squeeze-data/
   ```
   It splits the records into `qa.jsonl` / `explain.jsonl` / `instruct.jsonl`, drops anything secret-looking, and builds the manifest.

⚠️ This only makes sense on a **subscription with resetting limits**. On pay-per-token APIs, squeezing costs real money.
