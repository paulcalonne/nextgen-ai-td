# TD 3 — Three slides (DIA6-G5)

Text version of the three slides; the presented deck is exported as `td3/slides.pdf`. Every figure is in `td3/configuration-table.csv`, `td3/vote-decisions.csv` or `td3/figures.json`.

## Slide 1 — The models compared

| Model (route) | Right | Wrong | No answer | Paid route price (USD / M tokens, in / out) |
|---|---|---|---|---|
| gpt-oss-120b (Groq) | 18 | 2 (C15, C16) | 0 | 0.33 / 0.71, 2026-12-02 |
| ling-3.0-flash-sante, day model (OpenRouter :free, replay) | 18 | 2 (C18, C19) | 0 | none: no endpoint, 2026-12-02 |
| gpt-oss-20b (Groq) | 16 | 3 (C09, C11, C17) | 1 (C20, HTTP 429) | 0.17 / 0.36, 2026-12-02 |
| dots-3-note-preview (OpenRouter :free) | 12 | 8 | 0 | none documented, 2026-10-14 |
| qwen3.8-27b (Groq) | 11 | 6 | 3 (SQL rejected or invalid) | 0.80 / 4.00, 2026-12-02 |
| north-mini-code (OpenRouter :free) | 10 | 10 | 0 | none documented, 2026-10-14 |

Causes of failure: the age convention (year gap instead of completed age: C08, C16, C18), SQL rejected or invalid (qwen), rate limit (gpt-oss-20b C20). The day model fails on C18 and C19, again on the age condition. Sources: `traces-TD1.csv`, `td3/traces-day-model.csv`, `td3/day-prices.csv`.

## Slide 2 — The quorum and the wrong consensus

| Vote (k = 2 of 3) | Right | Wrong | Abstentions |
|---|---|---|---|
| Without the day model: TD 2 panel (120b, north-mini, qwen) | 13 | 0 | 7 (C08, C10, C15–C19) |
| With the day model: 120b, 20b, ling | 20 | 0 | 0 |

- The day model is right where the TD 1 models shared a wrong value (C08, C15, C16): its errors (C18 25290, C19 0) are not shared with another member.
- Wrong consensus (real, TD 1): C18, north-mini and dots both return 39580, reference 62480. A 2-of-3 panel containing both would accept it.
- What detects it: the reference SQL on `data/boutique.sqlite`; the delta 22900 = customers C004 (11940) + C022 (10960), whose birthday was not yet reached (`evidence/delta-c18.sql`).

## Slide 3 — Recommended configuration: a figure shown to a customer

- Cost of an error E = 200 USD; cost of an abstention A = 2 USD.
- Configuration: day quorum 2-of-3 (gpt-oss-120b, gpt-oss-20b, ling-3.0-flash-sante), k = 2. Check: the vote + format check; on abstention, reference SQL by a person.
- Cost per question, two columns: API-equivalent N/A, known part 0.000607 USD (coverage 39/59) | real spend N/A (Groq, no dated plan evidence).
- Total per question: quorum ≥ 0.000607 USD against 20.000398 USD for gpt-oss-120b alone (2 wrong of 20).
- Tipping point: E* = 0.0061 USD per error. Interval: 0 wrong of 20 → real rate up to 16.1 % (Wilson, 95 %).
- After the withdrawal of gpt-oss-120b: same choice, 14 / 0 / 6 of 20, ≥ 0.600209 USD per question (+0.599602).
- Not covered: 20 non-independent questions, one run, replayed day-model lines, no paid price for three models, no guaranteed bound from a quorum.
