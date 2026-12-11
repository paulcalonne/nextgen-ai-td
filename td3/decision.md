# Decision (Pair B: Paul, Nathanael)

All figures are read in `td3/configuration-table.csv` and `td3/figures.json` (command in `td3/README.md`).
Frequencies are observations on these 20 questions, one run per cell: they are not error rates.

## Use case

**A revenue figure shown to a customer** (for example a figure on a customer's account page).

- **Cost of an error: E = 200 USD.** A wrong figure is published outside the company, has to be corrected and explained to the customer, and damages trust. Origin: the order of magnitude given in lecture 3 for a figure shown to a customer, adopted by the group.
- **Cost of an abstention: A = 2 USD.** When the system abstains, nothing wrong is shown; an analyst answers with the reference SQL. Origin: lecture 3 example value (a few minutes of a person's time).
- A customer figure needs a quorum or a deterministic check (assignment, step 2).

## Outcomes of the six configurations

| Configuration | Attempts | Right | Wrong | No answer | API-equivalent, USD excl. tax | Real spend |
|---|---|---|---|---|---|---|
| 1. gpt-oss-20b alone | 23 | 16 of 20 | 3 of 20 (C09, C11, C17) | 1 of 20 (C20, HTTP 429 twice) | 0.004181 (complete) | N/A (Groq) |
| 2. gpt-oss-120b alone | 20 | 18 of 20 | 2 of 20 (C15, C16) | 0 of 20 | 0.007957 (complete) | N/A (Groq) |
| 3. day model alone (ling-3.0-flash-sante) | 20 | 18 of 20 | 2 of 20 (C18, C19) | 0 of 20 | N/A (no price, coverage 0/20) | 0 (OpenRouter :free, replay) |
| 4. TD 2 quorum 2-of-3 (120b, north-mini, qwen) | 64 | 13 of 20 | 0 of 20 | 7 of 20 | N/A, known subtotal 0.033911 (coverage 40/60) | N/A |
| 5. day quorum 2-of-3 (120b, 20b, day model) | 63 | 20 of 20 | 0 of 20 | 0 of 20 | N/A, known subtotal 0.012138 (coverage 39/59) | N/A |
| 6. TD 2 routing rule (north-mini on F1/F3, 120b on F2, F2b, combined) | 20 | 18 of 20 | 2 of 20 (C15, C16) | 0 of 20 | N/A, known subtotal 0.004875 (coverage 10/20) | N/A |

Quorum outcomes come from `vote_k_sur_n` (k = 2, n = 3); the vote never reads the reference, the comparison is done after (`td3/vote-decisions.csv`).
A member with no value (HTTP 429, rejected SQL) stays in n and does not vote.

## Total cost per question

Formula (lecture 3): **total = calls / 20 + (wrong / 20) × E + (no answer / 20) × A**, with E = 200 and A = 2.

| Configuration | Calls per question | Errors part | Abstentions part | Total per question |
|---|---|---|---|---|
| 1. gpt-oss-20b alone | 0.000209 | 3/20 × 200 = 30.00 | 1/20 × 2 = 0.10 | **30.100209** |
| 2. gpt-oss-120b alone | 0.000398 | 2/20 × 200 = 20.00 | 0 | **20.000398** |
| 3. day model alone | N/A | 2/20 × 200 = 20.00 | 0 | **N/A** (errors + abstentions = 20.00) |
| 4. TD 2 quorum 2-of-3 | N/A (known 0.001696) | 0 | 7/20 × 2 = 0.70 | **N/A** (known part 0.701696) |
| 5. day quorum 2-of-3 | N/A (known 0.000607) | 0 | 0 | **N/A** (known part 0.000607) |
| 6. TD 2 routing rule | N/A (known 0.000244) | 2/20 × 200 = 20.00 | 0 | **N/A** (known part 20.000244) |

## Recommendation

**Configuration 5, the day quorum 2-of-3 (gpt-oss-120b, gpt-oss-20b, ling-3.0-flash-sante), k = 2.**

- It is the only configuration with 0 wrong and 0 no answer of 20 here. With E = 200 USD, errors dominate: one wrong answer in 20 costs 10 USD per question, while the priced calls cost less than 0.001 USD per question.
- Its total is N/A because the day model has no dated paid price. The missing part does not change the choice: the next configuration (4) costs at least 0.701696 USD per question, so configuration 5 stays cheaper as long as the day model costs less than 0.70 USD per question. For scale only (an assumption, not a price): its 12958 input and 2527 output tokens at the most expensive kit price (qwen, 0.80 / 4.00) would give 0.001024 USD per question.
- **Check before delivery:** the vote itself (two members must return the same value) plus a format check (one integer in cents, no empty result read as 0). On an abstention, nothing is shown to the customer: the question goes to the reference SQL written by a person (cost A).
- Why not gpt-oss-120b alone, the strongest single model: it is wrong on C15 and C16 (2 of 20), i.e. 20 USD per question for this use case.
- Why not the TD 2 routing rule as costed here: line 6 counts the first call only, and its first call is wrong on C15 and C16. Its customer checks (quorum, reference SQL) are written in the rule but not costed in line 6.

The tipping point and the uncertainty of this decision are in `td3/analysis.md`.
