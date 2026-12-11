# Analysis (Pair C: Clement, Loïs)

Formulas first, then the figures of Pair A (`td3/configuration-table.csv`) and Pair B (`td3/decision.md`).
Rebuilt by `python3 td3/compute_configurations.py` (`td3/figures.json`, keys `tipping_point` and `wilson_wrong_rate_95`).

## 1. Tipping point

**Formula.** total(config) = c / 20 + (w / 20) × E + (a / 20) × A, where c = cost of the calls, w = wrong, a = no answer.
The tipping point is the value of one moving number that makes two totals equal.

**The two configurations:** 3, the day model alone (w = 2, a = 0) and 5, the day quorum 2-of-3 (w = 0, a = 0).
**The moving number:** E, the cost of an error.

The day model has no price, but its 20 calls appear on both sides with the same cost x (per question), so x cancels.
The quorum adds the priced calls of gpt-oss-120b and gpt-oss-20b: 0.012138 USD / 20 = 0.000607 USD per question.

x + (2 / 20) × E = x + 0.000607 + 0 → **E\* = 0.000607 / 0.1 = 0.0061 USD**

- E below 0.0061 USD per error: the day model alone is cheaper.
- E above 0.0061 USD per error: the day quorum is cheaper.
- Our E = 200 USD is far above E\*, so the quorum is the right side, and stays so for any use case where an error costs more than a cent (even the internal dashboard of lecture 3, E = 2 USD).

Same computation after the withdrawal of gpt-oss-120b (`td3/modified-case.md`): the quorum keeps 0 wrong but has 6 of 20 no answer, so
x + (2 / 20) × E = x + 0.000209 + (6 / 20) × 2 → **E\* = 0.600209 / 0.1 = 6.00 USD**.
Below 6 USD per error the day model alone becomes cheaper; above, the quorum. Our E = 200 USD keeps the quorum.

## 2. Uncertainty: 95 % Wilson interval (z = 1.96, n = 20)

p = w / n, centre = (p + z²/(2n)) / (1 + z²/n), half = z × √(p(1 − p)/n + z²/(4n²)) / (1 + z²/n), interval = centre ± half.

| Configuration | Wrong | Observed | 95 % interval of the wrong-answer rate |
|---|---|---|---|
| 5. day quorum 2-of-3 | 0 of 20 | 0 % | 0 % to 16.1 % |
| 4. TD 2 quorum 2-of-3 | 0 of 20 | 0 % | 0 % to 16.1 % |
| 2. gpt-oss-120b alone | 2 of 20 | 10 % | 2.8 % to 30.1 % |
| 3. day model alone | 2 of 20 | 10 % | 2.8 % to 30.1 % |
| 1. gpt-oss-20b alone | 3 of 20 | 15 % | 5.2 % to 36.0 % |

Detail for 0 of 20: centre = (0 + 3.8416/40) / (1 + 3.8416/20) = 0.09604 / 1.19208 = 0.0806; half = 1.96 × √(3.8416/1600) / 1.19208 = 0.0806; upper bound 0.1611.
Quick check with the rule of three: 3 / 20 = 15 %, the same order.

**Decision re-read at the upper bound.** If the quorum's real error rate were 16.1 %, its error part would be 0.161 × 200 = 32.2 USD per question, more than the 20.0 USD observed for gpt-oss-120b alone. The intervals of the quorum (0 to 16.1 %) and of the single models (2.8 to 30.1 %) overlap, so 20 questions do not prove that the quorum is better. At the upper bound of both, the quorum (32.2 USD) stays below the single models (0.301 × 200 = 60.2 USD). The decision holds on these observations but needs more questions to be established; it is not a guaranteed bound.

## 3. Limits

1. **Not independent:** the 20 questions share one database and a few families; C08, C16 and C18 hit the same age convention, so one cause produces several errors.
2. **Not representative:** the questions were written for the exercise, not drawn from real customer traffic, and there are 20 of them.
3. **The reference exists only on this bench:** in production a new question has no reference value; the quorum gives agreement, not truth (C18: north-mini and dots agree on 39580, the reference is 62480).
4. **Replayed lines:** the day model's 20 lines are a replay of a pilot run (2026-09-25), not calls of the day; its real behaviour today may differ.
5. **One run per cell, temperature 0:** no measure of variance between runs.
6. **No general error rate and no guaranteed bound from a quorum:** 0 wrong of 20 is compatible with 16.1 % wrong.
7. **Costs incomplete:** north-mini, dots and the day model have no dated paid price, so every line using them is N/A with a known subtotal; Groq real spend is N/A without dated Free-plan evidence.
8. **The routing rule line counts its first call only:** the checks it requires for a customer figure are not costed; the simulator `atelier-routage.py` assumes availability flags, it does not measure them.
