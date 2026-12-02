---
description: Stop the current SqueezeLLM run cleanly and finalise what was written.
allowed-tools: Bash
---

Run `${CLAUDE_PLUGIN_ROOT}/core/bin/squeeze-run stop`. It sets `stop_flag: true` in `~/.squeezellm/run.json`.
Tell the user: explorers will finish their current record, then the curator runs and the receipt prints. If no run is active, say so in one line.
