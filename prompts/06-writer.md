Read CLAUDE.md and docs/DATASET_SCHEMA.md first.

Build `core/bin/squeeze-write --run <id> --topic <slug> --in <tmpdir> --out <dir>` and `core/src/schema.js` and `core/src/scrub.js`.

1. `core/src/schema.js`: a hand-written validator (no deps) per record type, following DATASET_SCHEMA.md. Fill in `id` (sha1 of type + normalized question/title, first 16 hex), `created_at` and `run_id` if missing. Enforce the length bounds and the rule that `low` confidence needs a `caveat`.
2. `core/src/scrub.js`: detect and **reject** records (don't partially redact them) containing likely secrets: AWS keys (`AKIA…`), `sk-`-style keys, GitHub tokens (`ghp_`, `github_pat_`), JWTs, private key blocks, `password=`/`secret=` assignments with values, long high-entropy strings (≥32 chars, entropy threshold), emails other than example.com, and IPs in private ranges. Return `{ok, reason}`.
3. Route records by type to `qa.jsonl`, `explain.jsonl`, `instruct.jsonl` and `decisions.jsonl` in `<out>/<slug>/`. Use append-only writes. Skip ids already in `manifest.json`.
4. Update `manifest.json` atomically (counts, branches, ids, the run entry with normal/squeezed/rows taken from run.json aggregates).
5. Print a summary JSON: `{written, skipped_dupes, rejected: {schema, secret}, files}`. Exit 0 even if some records were rejected; exit 1 only on IO failure.
6. Delete the tmp dir on success.

Tests: valid/invalid fixtures for each type, every scrub pattern (with **fake** tokens built at runtime by string concatenation, so no secret-looking literals sit in the repo), the dedupe across two runs, and the manifest counts.
Commit: `feat(writer): validated, scrubbed dataset writes`.
