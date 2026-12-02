# Dataset Schema

All files are UTF-8 JSONL, one record per line. Common fields on every record:

| field | type | notes |
|---|---|---|
| `id` | string | `sha1(type + normalized question/title)` first 16 hex chars; used for dedupe |
| `type` | `"qa" \| "explain" \| "instruct" \| "decision"` | |
| `topic` | string | root slug, e.g. `cars` |
| `branch` | string | e.g. `how-cars-work` |
| `difficulty` | `1-5` | |
| `confidence` | `"high" \| "medium" \| "low"` | `low` must include `caveat` |
| `sources` | string[] | URLs only if actually retrieved; else `[]` |
| `created_at` | ISO 8601 | |
| `run_id` | string | links to ledger |

## `qa.jsonl`
```json
{"type":"qa","question":"Why does a car need a gearbox?","answer":"...","tags":["drivetrain"]}
```

## `explain.jsonl`: concept notes
```json
{"type":"explain","title":"Four-stroke cycle","summary":"1–2 sentences","body":"200–600 words markdown","prerequisites":["combustion"],"related":["diesel-cycle"]}
```

## `instruct.jsonl`: instruction-tuning style
```json
{"type":"instruct","instruction":"Explain regenerative braking to a 12-year-old.","input":"","output":"..."}
```

## `decisions.jsonl`: work mode only
```json
{"type":"decision","title":"Use HNSW over IVF for 2.5M vectors","context":"...","decision":"...","alternatives":["..."],"consequences":"...","evidence":["git:abc1234","file:src/index.py"]}
```

## `manifest.json`
```json
{
  "topic":"cars","created_at":"...","updated_at":"...",
  "branches":[{"slug":"how-cars-work","priority":1,"rows":64}],
  "counts":{"qa":92,"explain":31,"instruct":25},
  "ids":["…"],
  "runs":[{"run_id":"…","normal":1200,"squeezed":10400,"rows":148}]
}
```

## Quality bar (enforced by curator + `squeeze-write`)
- No duplicate `id`s. Near-duplicate questions (same answer gist) are merged.
- Answers are self-contained (no "as mentioned above").
- `qa.answer` is 40–300 words. `explain.body` is 200–600 words.
- Diversity: within a branch, ≤30% of questions start with the same word.
- Secrets scrubbed (see SPEC G4); records that fail scrubbing are dropped, not redacted halfway.
