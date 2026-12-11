# Review B — Pair B (Paul, Nathanael) recomputes the tipping point of Pair C

**Reviewers:** Paul, Nathanael. **Reviewed file:** `td3/analysis.md`, section 1.
**Commit before review:** `<hash_before_review>` · **commit after review:** `<hash_after_review>`

## What was recomputed

- The two totals written from the formula: day model alone = x + 2/20 × E; day quorum = x + (0.007957 + 0.004181)/20 + 0
- Quorum extra per question: `0.0006069` USD (arrondi à `0.000607` USD per question, soit `(0.007957 + 0.004181) / 20 = 0.012138 / 20`)
- E* = extra / (2/20) = `0.006069` USD (arrondi à `0.0061` USD ; value in `td3/analysis.md`: 0.0061 USD)
- Modified case: E* = (0.004181/20 + 6/20 × 2) / (2/20) = `(0.00020905 + 0.6) / 0.1 = 6.00209` USD (arrondi à `6.00` USD ; value written: 6.00 USD)
- Which side applies for E = 200 USD: le côté du quorum (`5. day quorum 2-of-3`) s'applique dans les deux cas, car `200 USD` est très supérieur à `E* = 0.0061 USD` (cas initial) et à `E* = 6.00 USD` (cas modifié après retrait de `gpt-oss-120b`).

## Findings

- **Calculs confirmés sur les deux cas :** le recalcul manuel à partir de `td3/configuration-table.csv`, `td3/modified-case-table.csv` et `td3/figures.json` confirme les points de bascule `0.0061 USD` (valeur exacte avant arrondi : `0.006069 USD`) dans le cas initial et `6.00 USD` (valeur exacte avant arrondi : `6.00209 USD`) dans le cas modifié.
- **Simplification du coût `x` du modèle du jour validée :** le coût inconnu `x` par appel de `inclusionai/ling-3.0-flash-sante:free` (données en *replay* du `2026-09-25`, sans prix payant daté) apparaît des deux côtés de l'égalité et s'annule algébriquement dans la comparaison entre la configuration 3 (modèle du jour seul, `w = 2`, `a = 0`) et la configuration 5 (quorum 2-of-3 du jour, `w = 0` initialement puis `a = 6` après retrait de `120b`).
- **Point de vigilance rédactionnel noté :** `td3/analysis.md` affiche les valeurs arrondies (`0.0061 USD` et `6.00 USD`), tandis que `td3/figures.json` conserve la précision à 6 décimales (`0.006069` et `6.00209`). L'arrondi reste cohérent pour la lecture, mais la différence entre valeur arrondie et valeur brute doit être gardée en tête lors de l'oral.

## Fixes

- Complété les valeurs recomputées et les conclusions pour `E = 200 USD` dans `td3/review-B.md` (à associer aux `<hash_before_review>` et `<hash_after_review>` du commit Git lors de la validation).
- Vérifié la cohérence entre `td3/analysis.md` (section 1), `td3/decision.md`, `td3/modified-case.md` et `td3/figures.json` (`tipping_point.first` et `tipping_point.modified`).