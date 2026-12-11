# Sources of the figures of slide 3

Command for every calculated figure, from the repository root: `python3 td3/compute_configurations.py`.
Followed by a member of another pair before the commit (three links checked, see `td3/review-*.md`).

| Figure (name, value, unit) | Evidence | Inputs |
|---|---|---|
| Cost of an error E = 200 USD | `td3/decision.md`, section "Use case" | lecture 3 order of magnitude for a figure shown to a customer, adopted by the group |
| Cost of an abstention A = 2 USD | `td3/decision.md`, section "Use case" | lecture 3 example value |
| Recommended configuration: day quorum 2-of-3, k = 2 | `td3/decision.md`, "Recommendation" | `td3/configuration-table.csv` line 5 |
| Right / wrong / no answer of the quorum = 20 / 0 / 0 of 20 | `td3/configuration-table.csv` line 5, `td3/vote-decisions.csv` column `day_quorum_with_day_model` | `traces-TD1.csv` (gpt-oss-120b, gpt-oss-20b, last attempt per cell), `td3/traces-day-model.csv` (20 lines), `vote_k_sur_n` in `skeleton-multi-llm-en.py` |
| API-equivalent per question, known part = 0.000607 USD (total N/A) | `td3/configuration-table.csv` line 5, `known_subtotal_usd_ex_tax` 0.012138 / 20 | gpt-oss-120b: 14314 in, 4554 out × 0.33 / 0.71 (`td3/day-prices.csv` line 2, 2026-12-02) = 0.007957; gpt-oss-20b: 13601 in, 5191 out × 0.17 / 0.36 (line 3, 2026-12-02) = 0.004181; day model: no price (line 7) → N/A, coverage 39/59 |
| Real spend = N/A | `td3/configuration-table.csv` line 5, `actual_spend_evidence` | Groq rows of `traces-TD1.csv`: `cost_native` empty, no dated Free-plan evidence; day model `cost_native = 0` (replay) |
| Total per question: quorum ≥ 0.000607 USD vs gpt-oss-120b alone 20.000398 USD | `td3/figures.json`, `first.totals` | 120b: 0.007957 / 20 + 2/20 × 200 (wrong C15, C16 in `traces-TD1.csv`) |
| Tipping point E* = 0.0061 USD | `td3/analysis.md` section 1, `td3/figures.json` `tipping_point.first` | 0.000607 / (2/20); day model wrong on C18 (25290 vs 62480) and C19 (0 vs 1990), `td3/traces-day-model.csv` |
| 95 % interval of the quorum's wrong rate = 0 % to 16.1 % | `td3/analysis.md` section 2, `td3/figures.json` `first.wilson_wrong_rate_95` | Wilson, z = 1.96, 0 wrong of 20 |
| After withdrawal: quorum 14 / 0 / 6 of 20, total ≥ 0.600209 USD | `td3/modified-case-table.csv` line 5, `td3/figures.json` `modified.totals` | refused calls HTTP 404 per `td3/modified-case-en.md`; gpt-oss-20b 0.004181 / 20 + 6/20 × 2 |
| Cost of the withdrawal = 0.599602 USD per question | `td3/modified-case.md` section 3, `td3/figures.json` `withdrawal_cost_per_question_usd` | 0.600209 − 0.000607 |
| Not covered | `td3/analysis.md` section 3 | 20 questions, one run, replay lines, no paid price for 3 models |
