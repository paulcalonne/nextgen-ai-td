# Modified case of the day: gpt-oss-120b withdrawn

Fact (`td3/modified-case-en.md`): this morning the provider withdrew `openai/gpt-oss-120b`. Every call is refused before any answer: HTTP 404, no value, no token counter. No other route serves this exact model. Prices and other models unchanged.

Applied with no network call, from the same traces (`python3 td3/compute_configurations.py`):
each gpt-oss-120b attempt becomes a refused call (in `attempts` and `access_failures`, not in `known_usage_attempts`, 0 tokens, cost 0, proof = HTTP 404).
The first table `td3/configuration-table.csv` is kept as it was at the 15:30 commit.

## 1. The new table (`td3/modified-case-table.csv`, same columns)

| Configuration | Attempts | Access failures | Known usage | Costed | API-equivalent, USD | Real spend | Right | Wrong | No answer |
|---|---|---|---|---|---|---|---|---|---|
| 1. gpt-oss-20b alone | 23 | 4 | 19 | 19 | 0.004181 | N/A | 16 | 3 | 1 |
| 2. gpt-oss-120b alone | 20 | 20 | 0 | 0 | 0.000000 (20 refused calls) | 0 | 0 | 0 | 20 |
| 3. day model alone | 20 | 0 | 20 | 0 | N/A (subtotal 0.000000) | 0 | 18 | 2 | 0 |
| 4. TD 2 quorum 2-of-3 | 64 | 24 | 40 | 20 | N/A (subtotal 0.025954, coverage 20/40) | N/A | 8 | 0 | 12 |
| 5. day quorum 2-of-3 | 63 | 24 | 39 | 19 | N/A (subtotal 0.004181, coverage 19/39) | N/A | 14 | 0 | 6 |
| 6. TD 2 routing rule | 20 | 10 | 10 | 0 | N/A (subtotal 0.000000, coverage 0/10) | 0 | 10 | 0 | 10 |

Each line: right + wrong + no answer = 20.

## 2. The new decision

Same use case (figure shown to a customer), E = 200 USD, A = 2 USD.

| Configuration | Calls per question | Errors part | Abstentions part | Total per question |
|---|---|---|---|---|
| 1. gpt-oss-20b alone | 0.000209 | 30.00 | 0.10 | **30.100209** |
| 2. gpt-oss-120b alone | 0 | 0 | 20/20 × 2 = 2.00 | **2.000000** |
| 3. day model alone | N/A | 20.00 | 0 | **N/A** (errors + abstentions = 20.00) |
| 4. TD 2 quorum 2-of-3 | N/A (known 0.001298) | 0 | 12/20 × 2 = 1.20 | **N/A** (known part 1.201298) |
| 5. day quorum 2-of-3 | N/A (known 0.000209) | 0 | 6/20 × 2 = 0.60 | **N/A** (known part 0.600209) |
| 6. TD 2 routing rule | N/A (known 0) | 0 | 10/20 × 2 = 1.00 | **N/A** (known part 1.000000) |

**Recommendation: still configuration 5, the day quorum 2-of-3, n = 3, k = 2.** gpt-oss-120b stays in n and does not vote, so a value is delivered only when gpt-oss-20b and the day model return the same value (14 of 20). It stays the cheapest known total (0.600209 USD per question plus the day model's unpriced calls, which are also in lines 3 and 4's comparisons). It remains below configuration 6 (1.00) as long as the day model costs less than 0.40 USD per question.
**Check:** the vote (two identical values) plus a format check; the 6 questions with no answer (C09, C11, C17, C18, C19, C20) go to the reference SQL written by a person. No figure reaches the customer without the vote or the SQL check.

## 3. The difference, line by line

| Line | What changes | Why |
|---|---|---|
| 1. gpt-oss-20b alone | nothing | never calls gpt-oss-120b |
| 2. gpt-oss-120b alone | 20 access failures, 0 tokens, cost 0.007957 → 0; right 18 → 0, wrong 2 → 0, no answer 0 → 20 | every call refused (HTTP 404) |
| 3. day model alone | nothing | never calls gpt-oss-120b |
| 4. TD 2 quorum | access failures 4 → 24, known usage 60 → 40, costed 40 → 20, subtotal 0.033911 → 0.025954; right 13 → 8, no answer 7 → 12 | north-mini and qwen must now agree; C01, C02, C06, C09, C11 lose their consensus |
| 5. day quorum | access failures 4 → 24, known usage 59 → 39, costed 39 → 19, subtotal 0.012138 → 0.004181; right 20 → 14, no answer 0 → 6 | 20b and the day model disagree on C09, C11, C17, C18, C19; 20b has no value on C20 |
| 6. routing rule | 10 refused calls, cost 0.004875 → 0; right 18 → 10, wrong 2 → 0, no answer 0 → 10 | F2, F2b and combined questions were sent to gpt-oss-120b; the rule's fallback (wait for a refill, then the paid route of the same model, then abstain) finds no route: `choose()` returns abstain. F1 and F3 stay on north-mini (10 of 10 right). The refused call is counted; there is no next model to count. |

**Does the recommendation change?** No: configuration 5 stays recommended, but it now abstains on 6 of 20 questions.

**Cost of the withdrawal for our use case:** new total of the recommendation − first total = (0.000209 + 0 + 0.600000) − (0.000607 + 0 + 0) = **0.599602 USD per question** (the day model's unpriced calls are in both totals and cancel). For 48,000 requests a year (methode-cout step 5) that is about 28,781 USD, a computation under the assumption that the 20 questions represent the workload, not a measured figure.

Tipping point after the withdrawal: E\* = 6.00 USD (see `td3/analysis.md`).
