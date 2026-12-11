# TD 3 — Quantifying and deciding (DIA6-G5)

Session of Friday 11/12/2026. Everything below is rebuilt from stored traces: no network call, no API key.

## Rebuild the table (from the repository root, fresh clone)

```bash
python3 td3/compute_configurations.py
```

It reads `traces-TD1.csv` (real, TD 1), `td3/traces-day-model.csv` (replay, day model) and `td3/day-prices.csv`,
uses `vote_k_sur_n` from `skeleton-multi-llm-en.py` for the quorums and `choose()` from `atelier-routage.py`
for the routing rule, then writes:

| File | Content |
|---|---|
| `td3/configuration-table.csv` | the six configurations on the data of the day (step 1) |
| `td3/modified-case-table.csv` | the same six lines with `openai/gpt-oss-120b` withdrawn (step 5) |
| `td3/vote-decisions.csv` | the vote decision per question, with and without the day model, before and after the withdrawal |
| `td3/figures.json` | total cost per question, tipping points, Wilson intervals |

## Files of the day (copied as received at 13:30, not edited)

`td3/day-prices.csv`, `td3/traces-day-model.csv`, `td3/traces-day-model.jsonl`, `td3/modified-case-en.md`.
The day model is `inclusionai/ling-3.0-flash-sante:free` (OpenRouter). Its 20 lines are `nature = replay`
(pilot run of 2026-09-25): they keep the counters of that run and are not consumption of the day.

## Our documents

| File | Pair | Content |
|---|---|---|
| `td3/decision.md` | B | use case, cost of an error and of an abstention, total cost per question, recommendation |
| `td3/analysis.md` | C | tipping point, 95 % Wilson interval, limits |
| `td3/modified-case.md` | A, B, C | gpt-oss-120b withdrawn: new table, new decision, differences |
| `td3/slide3-sources.md` | all | one line per figure of slide 3 with its evidence |
| `td3/slides.md` (+ exported PDF) | B | the three slides |
| `td3/review-A.md`, `review-B.md`, `review-C.md` | cross | cross-reviews |
| `reports/td3.md` | all | session report |

## Prices used (dated, sourced)

From `td3/day-prices.csv`, USD excluding tax per million tokens:

| Model | Route | Input | Output | Price date | Source | Status |
|---|---|---|---|---|---|---|
| openai/gpt-oss-120b | Groq Developer | 0.33 | 0.71 | 2026-12-02 | console.groq.com/docs/models | updated (kit: 0.15 / 0.60, 2026-10-05) |
| openai/gpt-oss-20b | Groq Developer | 0.17 | 0.36 | 2026-12-02 | console.groq.com/docs/models | updated (kit: 0.075 / 0.30, 2026-10-05) |
| qwen/qwen3.8-27b | Groq Developer | 0.80 | 4.00 | 2026-12-02 | console.groq.com/docs/models | unchanged |
| cohere/north-mini-code:free | none documented | N/A | N/A | 2026-10-14 | kit, methode-cout-en.md, step 2 | not documented |
| dots-studio/dots-3-note-preview:free | none documented | N/A | N/A | 2026-10-14 | kit, methode-cout-en.md, step 2 | not documented |
| inclusionai/ling-3.0-flash-sante:free | none: no endpoint serves it | N/A | N/A | 2026-12-02 | openrouter.ai endpoints API | not documented |

## One call computed by hand

`traces-TD1.csv`, row `groq:openai/gpt-oss-120b:C01` (2026-10-21 13:05:32): `tokens_prompt = 713`,
`tokens_completion = 98` (the 10 reasoning tokens are already inside the 98, so they are not added again).

cost = (713 × 0.33 + 98 × 0.71) / 1,000,000 = (235.29 + 69.58) / 1,000,000 = **0.00030487 USD excl. tax**

The script gives the same value for this row; the 20 rows of gpt-oss-120b sum to
(14314 × 0.33 + 4554 × 0.71) / 1,000,000 = 0.007957 USD, line 2 of the table.

## Counting rules applied

- Every attempt is counted, retries and every quorum member included (`attempts`).
- A refused call (HTTP 429 in TD 1, HTTP 404 in the modified case) has no token counter: it is in `access_failures`, costs 0, its HTTP status is the proof, and it is not in `known_usage_attempts`.
- `costed_attempts` = known-usage attempts of a model with a dated paid price. Coverage = `costed_attempts / known_usage_attempts`.
- If coverage is below 100 %, the API-equivalent total is N/A and `known_subtotal_usd_ex_tax` is only a subtotal.
- Real spend is a separate column: N/A for Groq (no dated Free-plan evidence in the repository), 0 for OpenRouter `:free` (`cost_native = 0`). The two columns are never added.
- Per question = total / 20. On every line, correct + incorrect + abstentions = 20.
