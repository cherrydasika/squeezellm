# Token Meter & Squeeze Receipt

## Accounting rules
For each assistant message in the transcript, `usage` has `input_tokens`, `output_tokens`, `cache_creation_input_tokens` and `cache_read_input_tokens`.

- **processed** = input + output + cache_creation + cache_read (the honest "big number")
- **output** = output_tokens (what was actually generated, which is what becomes data)
- Display **processed** as the headline. Show **output** in the receipt's detail line.

Per run:
- `normal` = processed tokens of the phase-1 turn
- `squeezed` = processed tokens of the whole run (normal + all squeeze turns + subagents)
- `invested` = squeezed − normal
- `multiplier` = squeezed / normal (e.g. ×8.7)
- `rows` = valid records written
- `tokens_per_row` = invested / rows

## Status line (always visible)

Idle:
```
🍋 week 62% · resets Fri 09:00 · ~380k est. left · window opens in 2d
```
During a run:
```
🍋 squeezing "cars" ▕██████████░░░░░░▏ 61% of budget
   normal 1.2k │ squeezed 48.3k │ invested 47.1k → 212 rows · ×40
```
Window open, not running:
```
🍋 SQUEEZE WINDOW OPEN · week resets in 9h · ~140k est. unused · /squeeze
```
Rules: one or two lines max. Use ANSI colour only if `NO_COLOR` is unset. The lemon count shows the level (🍋/🍋🍋/🍋🍋🍋). If the user already has a status line, wrap it: print theirs first, then ours (setup stores their original command).

## Receipt (end of run, printed in chat)

```
┌──────────────── 🍋 SQUEEZE RECEIPT ────────────────┐
│ topic        cars (3 branches)                     │
│ questions    3                                     │
│                                                    │
│ normal      ▕██░░░░░░░░░░░░░░░░░░▏   1.2k tokens   │
│ squeezed    ▕████████████████████▏  10.4k tokens   │
│ invested    ▕██████████████████░░▏   9.2k  (×8.7)  │
│                                                    │
│ rows         148  (qa 92 · explain 31 · instruct 25)│
│ week used    58% → 61%   reserve kept 10%          │
│ saved to     ./squeeze-data/cars/                  │
└────────────────────────────────────────────────────┘
  3 questions · normally 1.2k tokens · squeezed 10.4k · 9.2k invested in data
```

## `/squeeze-stats --html`
A single self-contained HTML page: a lifetime bar chart of normal vs invested per topic, the total rows, and "tokens rescued before reset". There's no external JS. Output goes to `./squeeze-data/receipt.html`.
