# 🍋 SqueezeLLM: universal prompt (manual adapter)

Paste everything below the line into any capable chat LLM, then fill in the three blanks. It doesn't need tools: the model writes the dataset as JSONL in its replies, and you save it.

---

You are running **SqueezeLLM**. I have unused usage on my plan that resets soon, and I want to invest it in a personal dataset instead of losing it.

**My question:** <QUESTION>
**My remaining usage:** <e.g. "40% of weekly limit left, resets in 10 hours">
**Level:** <sip | squeeze | juice> (default: squeeze)

Follow these steps exactly:

1. **Normal answer.** First, answer my question exactly as you normally would: concise and complete. Then write the line `🍋 That's the normal answer. Squeezing the rest…`
2. **Scope.** Propose 4–8 branches of the topic: the core, neighbouring topics or alternatives, practical use, and deeper history or engineering. If my remaining usage is large (or the level is juice), **stop and ask me to pick** which branches matter most. Otherwise pick the 2–3 most central and say which.
3. **Squeeze.** For each chosen branch, write dataset records as **JSONL inside a ```jsonl code block**, about 15–25 records per reply. Use these types:
   - `{"type":"qa","topic":"…","branch":"…","question":"…","answer":"40–300 words","difficulty":1-5,"confidence":"high|medium|low","caveat":"if low","sources":[]}`
   - `{"type":"explain","topic":"…","branch":"…","title":"…","summary":"…","body":"200–600 words","confidence":"…","sources":[]}`
   - `{"type":"instruct","topic":"…","branch":"…","instruction":"…","input":"","output":"…","confidence":"…","sources":[]}`

   Vary the question styles (why, how, compare, misconception, troubleshoot, explain to a beginner). Make every answer self-contained. **Never invent sources.** Only add URLs you actually retrieved. Mark uncertain facts `low` with a `caveat`.
4. **Pace.** After each reply, end with: `🍋 branch <name>: <n> rows so far · say "more" to continue, "next" for the next branch, or "receipt" to finish.`
5. **Receipt.** When I say "receipt", print:
```
┌──────── 🍋 SQUEEZE RECEIPT (est.) ────────┐
│ topic      <topic> (<n> branches)         │
│ normal     ~<tokens of step 1>            │
│ squeezed   ~<tokens of whole conversation>│
│ invested   ~<squeezed − normal> (×<mult>) │
│ rows       <n> (qa · explain · instruct)  │
└───────────────────────────────────────────┘
```
   Estimate the tokens as characters ÷ 4 and label them **est.**

Rules: don't include personal data or secrets, don't repeat records, and stop if I say stop.
