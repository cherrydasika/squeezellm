---
description: First-run setup for SqueezeLLM — renewal date, reserve, output folder, token meter.
allowed-tools: Bash, Read, Write, AskUserQuestion
---

Set up SqueezeLLM for this user. Be quick and friendly. Ask a maximum of 2 rounds of AskUserQuestion.

1. Run `${CLAUDE_PLUGIN_ROOT}/core/bin/squeeze-run doctor`. It reports the Node version, whether the `~/.squeezellm/` and existing status line config exist, and whether `rate_limits` has been seen yet.
2. Ask (round 1):
   - **When does your subscription renew or end?** (a date, or "I don't know / ongoing")
   - **Plan?** Pro / Max 5x / Max 20x / Team / API key. This sets the calibration default.
   - **Is Extra Usage (pay-as-you-go overflow) turned on?** Yes / No / Not sure. If Yes or Not sure, explain that SqueezeLLM will hard-stop at 95% weekly so it never triggers paid usage.
3. Ask (round 2):
   - **Reserve to keep untouched:** 5% / 10% (recommended) / 20%
   - **Default level:** sip / squeeze (recommended) / juice
   - **Turn on the token meter in your status line?** Yes (recommended) / No. If they already have a status line, say we'll wrap it and keep theirs.
4. Write `~/.squeezellm/config.json` via `core/bin/squeeze-run config --set ...`. If the meter is on, run `core/bin/squeeze-run install-statusline` (it backs up settings.json first and prints the diff) and register the Stop hook if the plugin manifest didn't already.
5. Add `squeeze-data/` to the current repo's `.gitignore` if the repo exists and it's missing (ask first).
6. Finish with a 3-line summary and: "Next: when your week is about to reset, try `/squeeze what is a car?` 🍋". Mention the meter shows real numbers after the next reply, because Claude Code only provides limits after an API response.
