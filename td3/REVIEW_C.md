# Review C — Pair C (Clement, Loïs) recomputes one cost line of Pair A

**Reviewers:** Clement, Loïs. **Reviewed file:** `td3/configuration-table.csv`, line 1 (gpt-oss-20b alone).
**Commit before review:** `<hash_before_review>` · **commit after review:** `<hash_after_review>`

## What was recomputed

From `traces-TD1.csv`, rows with `model_requested = openai/gpt-oss-20b`:

- attempts (all rows, retries included): `23` (table: 23)
- access failures (HTTP 429, no tokens): `4` (table: 4; cells C18, C19 first attempt, C20 twice)
- sum of `tokens_prompt`: `13601` (table: 13601); sum of `tokens_completion`: `5191` (table: 5191)
- cost = (13601 × 0.17 + 5191 × 0.36) / 1,000,000 = `0.00418093` USD (arrondi à `0.004181` USD ; table: 0.004181), price line 3 of `td3/day-prices.csv` dated 2026-12-02
- right / wrong / no answer: `16 / 3 / 1` (table: 16 / 3 / 1)

## Findings

- **Comptage des tentatives et des échecs d'accès confirmé :** sur l'ensemble des lignes `openai/gpt-oss-20b` dans `traces-TD1.csv`, on compte bien `23` tentatives au total, dont `4` refus d'accès `HTTP 429` sans jetons (`C18` et `C19` au premier essai, puis `C20` deux fois), laissant `19` tentatives à usage connu (`known_usage_attempts = 19`) toutes tarifées (`coverage = 19/19`).
- **Coût équivalent API confirmé :** avec les tarifs Groq Developer datés du `2026-12-02` (`0.17 USD / M` en entrée et `0.36 USD / M` en sortie) et sans double comptage des jetons de raisonnement déjà inclus dans `tokens_completion`, `(13601 × 0.17 + 5191 × 0.36) / 1,000,000 = 0.00418093 USD`, soit `0.004181 USD` au total (`0.000209 USD` par question).
- **Verdicts par cellule confirmés :** sur les 20 questions (`C01` à `C20`), `gpt-oss-20b` obtient `16` bonnes réponses, `3` erreurs (`C09`, `C11`, `C17`) et `1` abstention (`C20`, après deux `HTTP 429`), soit `16 + 3 + 1 = 20`.

## Fixes

- Complété l'ensemble des valeurs recomputées et les constats de vérification dans `td3/review-C.md` (à associer aux `<hash_before_review>` et `<hash_after_review>` lors du commit Git).
- Aucune correction chiffrée nécessaire sur la ligne 1 de `td3/configuration-table.csv`.