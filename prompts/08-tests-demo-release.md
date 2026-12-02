Read CLAUDE.md and docs/SPEC.md §7 first.

Finish and ship v0.1.0.

1. **End-to-end test** (`tests/e2e.test.js`) on a temp HOME:
   status line with rate_limits (weekly 58%, resets in 10h) → `start` → ledger hook on the fixture "normal" transcript → `phase squeeze` → ledger on the fixture squeeze transcript with sidechains → `budget --check` → write fixture shards → `finish`.
   Assert: the receipt numbers, manifest counts, the calibration sample added, and that the status line shows the running state mid-way and the idle state after.
2. **Guard tests:** the reserve hit stops the run, the 5h ≥ 90 gives a zero budget, a missing rate_limits gives the fixed budget with `estimated: true`, and the stop flag halts `--check`.
3. **Prompt lint** (`tests/prompts.test.js`): every `core/bin/` subcommand and flag referenced in `adapters/**/*.md` exists in the CLI help, the skill frontmatter has `disable-model-invocation: true`, and the agent names match the files.
4. **Secret check:** a test that greps the repo (excluding .git, prompts/ and docs/, which only describe the pattern prefixes) for secret patterns using core/src/scrub and fails if anything matches.
5. Update `examples/demo-session.md` with real output from the e2e fixtures.
6. README: add a status line screenshot placeholder section and a short "How the numbers are measured" section linking to TOKEN_METER.md. Make sure the install steps match the actual plugin manifest.
7. Add a GitHub Actions workflow running `npm test` on Node 18/20/22 (ubuntu + macos). No secrets needed.
8. Run the full suite again after prompt 09 if it's already done. Write a CHANGELOG entry, bump to 0.1.0, and commit `release: v0.1.0`. Don't push or tag unless I ask.
