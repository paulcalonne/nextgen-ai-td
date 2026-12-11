# Review A — Pair A (Alexandre, Tom) recomputes one decision of Pair B

**Reviewers:** Alexandre, Tom. **Reviewed file:** `td3/decision.md`.
**Commit before review:** `<hash_before_review>` · **commit after review:** `<hash_after_review>`

## What was recomputed

The total cost per question of configuration 2 (gpt-oss-120b alone), by hand from the traces and the prices, without the script:

- calls: (14314 × 0.33 + 4554 × 0.71) / 1,000,000 = `0.00795696` USD (arrondi à `0.007957` USD), / 20 = `0.000397848` USD (arrondi à `0.000398` USD) per question
- wrong answers counted in `traces-TD1.csv` (gpt-oss-120b, `verdict = incorrect`): `2` of 20 (cells: `C15, C16`)
- total = calls + wrong/20 × 200 + no answer/20 × 2 = `0.000397848 + (2/20) × 200 + (0/20) × 2 = 20.000397848` USD (arrondi à `20.000398` USD) per question
- value in `td3/decision.md`: 20.000398 USD per question

## Findings

- **Coût des appels confirmé :** sur les 20 tentatives finales de `openai/gpt-oss-120b` (route Groq Developer, prix datés du `2026-12-02` à `0.33 USD / M` en entrée et `0.71 USD / M` en sortie), le cumul donne `14314` jetons d'entrée et `4554` jetons de sortie (les jetons de raisonnement étant déjà inclus dans `tokens_completion` sur Groq et donc non comptés deux fois), soit `0.007957 USD` au total et `0.000398 USD` par question.
- **Résultats et coût total confirmés :** `gpt-oss-120b` seul obtient `18` réponses justes, `2` erreurs (`C15` et `C16`) et `0` abstention. Avec `E = 200 USD` et `A = 2 USD`, la part d'erreur vaut `(2/20) × 200 = 20.00 USD/question`, ce qui confirme exactement le total de `20.000398 USD` par question écrit dans `td3/decision.md` et `td3/figures.json`.
- **Séparation des colonnes respectée :** la dépense réelle reste bien `N/A` (absence de preuve datée du plan gratuit Groq dans le dépôt) et n'est pas mélangée avec l'équivalent API.

## Fixes

- Complété les valeurs recomputées et la vérification manuelle dans `td3/review-A.md` (à associer aux `<hash_before_review>` et `<hash_after_review>` lors du commit Git).
- Aucun écart chiffré détecté dans `td3/decision.md` sur la configuration 2.