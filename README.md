# 🍋 SqueezeLLM

> Your Claude plan's weekly limit resets whether you used it or not. SqueezeLLM puts the leftover into a dataset you keep.

SqueezeLLM works with **Claude Code** out of the box (live meter, measured tokens) and with **any chat LLM** through the manual adapter. See [Works with](#works-with). When your weekly limit is about to reset (or your subscription is about to end) and you still have headroom, you call `/squeeze`. Ask a normal question. Claude answers it as usual, then keeps going: it explores the topic (or your own recent work) in depth and writes the results into a structured, reusable dataset on your disk.

A live **token meter** shows the difference:

```
🍋 squeeze ▕████████████░░░░▏ week 74% · resets Fri 09:00
   normal 1.2k  │  squeezed 10.4k  │  invested 9.2k → 148 rows
```

> **3 questions · normally 1.2k tokens · squeezed 10.4k tokens · 9.2k tokens invested in data**

---

## Why

Pro and Max plans have a **5-hour session limit** and a **weekly limit**, and the weekly limit resets on a fixed schedule. Whatever you haven't used by then is gone. SqueezeLLM turns that unused headroom into something you keep:

- Q&A pairs and explanations on topics you care about
- A knowledge base of **your own work**: decisions, patterns and gotchas from your repos and recent sessions
- Instruction/response pairs in standard JSONL, ready for evals, RAG seeding, flashcards, or fine-tuning experiments

## How it works (30 seconds)

```
you:  /squeeze what is a car?
       │
       ├─ 1. NORMAL   → answers like it always would        (measured: ~400 tokens)
       ├─ 2. BUDGET   → reads your weekly headroom + reset time
       ├─ 3. ASK      → "Lots left. What matters most?"
       │                 [How engines work] [Other transport] [EV vs ICE] [History]
       ├─ 4. SQUEEZE  → subagents explore the chosen branches in parallel
       ├─ 5. WRITE    → dataset shards → ./squeeze-data/cars/*.jsonl
       └─ 6. RECEIPT  → normal vs squeezed vs invested, rows written, % of week used
```

## Works with

| Tool | Fidelity | How |
|---|---|---|
| Claude Code | 🍋🍋🍋 live meter, measured tokens | plugin (below) |
| Any chat LLM | 🍋 manual %, estimated tokens | paste [`adapters/manual/SQUEEZE_PROMPT.md`](adapters/manual/SQUEEZE_PROMPT.md) |
| Your tool | ? | write an adapter, see [docs/ADAPTERS.md](docs/ADAPTERS.md) |

## Install (Claude Code)

```bash
# inside Claude Code
/plugin marketplace add <your-github-user>/squeezellm
/plugin install squeezellm
/squeeze-setup
```

`/squeeze-setup` asks for your subscription renewal date and turns on the meter in your status line.

## Commands

| Command | What it does |
|---|---|
| `/squeeze <question>` | Topic mode: answer, then squeeze the topic into a dataset |
| `/squeeze --work` | Work mode: mine your current repo and recent Claude Code sessions |
| `/squeeze-setup` | First-run config: renewal date, reserve, output folder, meter |
| `/squeeze-stats` | Prints the **Squeeze Receipt**: lifetime normal vs squeezed vs invested |
| `/squeeze-stop` | Stops the current squeeze cleanly and finalises the shards |

## Squeeze levels

| Level | Budget | Feels like |
|---|---|---|
| 🍋 `sip` | ~10% of remaining headroom | A few deep-dive pages |
| 🍋🍋 `squeeze` (default) | ~40% | A solid topic pack |
| 🍋🍋🍋 `juice` | everything down to your reserve | A full knowledge base |

## Safety rails (hard rules)

- **Never spends money.** If Extra Usage / usage credits might be on, SqueezeLLM stops before your plan limit, not after.
- **Keeps a reserve.** By default it leaves 10% of your weekly limit untouched.
- **Respects the clock.** Outside the squeeze window (24h before weekly reset, or 3 days before renewal) it warns you and asks before burning anything.
- **Stays local.** Datasets go to `./squeeze-data/`, which is git-ignored by default. Secrets are scrubbed before writing.
- **No secrets in this repo.** No API keys, no tokens, no endpoints that need auth.

## Honest limitations

- Anthropic doesn't publish a "tokens left this month" number. SqueezeLLM reads the **weekly and 5-hour usage %** that Claude Code gives the status line (Pro/Max), and estimates tokens from that by calibrating against what it measures. It's an estimate, and the meter labels it as one.
- Plan limits are shared across claude.ai, Desktop and Claude Code.
- Check Anthropic's terms before using generated data to train other models. SqueezeLLM is built for personal knowledge, evals and experiments.

## Repo layout

```
squeezellm/
├── README.md                 ← you are here
├── CLAUDE.md                 ← instructions for Claude Code when building this repo
├── .claude-plugin/           ← plugin + marketplace manifest (built by prompts/01)
├── core/                     ← host-agnostic: budget, ledger, schema, scrub, receipt
│   ├── src/
│   └── bin/                  ← squeeze-run · squeeze-budget · squeeze-write
├── adapters/
│   ├── claude-code/          ← skill, subagents, commands, status line, Stop hook
│   └── manual/               ← universal prompt for any chat LLM
├── docs/
│   ├── SPEC.md               ← product spec (source of truth)
│   ├── DECISIONS.md          ← why a plugin+skill, how quota is read
│   ├── ADAPTERS.md           ← core/adapter contract, how to add a tool
│   ├── ARCHITECTURE.md       ← components & data flow
│   ├── TOKEN_METER.md        ← accounting rules + meter/receipt design
│   └── DATASET_SCHEMA.md     ← JSONL record formats
├── prompts/                  ← ordered build prompts (01–09) to paste into Claude Code
└── examples/demo-session.md
```

## License

MIT
