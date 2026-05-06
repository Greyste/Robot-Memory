# Pattern — Savepoint flow

**Pourquoi** : capturer l'avance d'une session productive pour que la prochaine reprenne fresh sans relire l'historique.

## Quand savepointer

- Fin de session avec 3+ PRs landed.
- 1 grosse feature livrée même si seule.
- Avant un context switch (changement de projet, fin de soirée).
- À la demande explicite ("savepoint").

## Étapes

1. **`tasks/todo.md`** — coche fini, ajoute restes, marque `[~]` les skips volontaires avec justif.
2. **`tasks/lessons.md`** — ajoute lessons nouvelles non documentées.
3. **`ROBOT.md` projet** — section "État actuel" : branche, dernier commit, sprint, métriques (bundle, tests, lint, DB).
4. **Branche dédiée** : `git checkout -b chore/savepoint-YYYY-MM-DD` (jamais sur main).
5. **Commit** : `chore(savepoint): <résumé 1 ligne de la session>`.
6. **Push + PR draft**.
7. **Bilan court** (cf. `/bilan`).

## Contenu d'un savepoint réussi

Le snapshot doit être self-contained — un autre Claude (ou moi 2 semaines plus tard) doit pouvoir reprendre sans contexte conversationnel.

À mettre dans le commit body / PR body :
- PRs landed cette session (numéros + 1-liner)
- Tests ajoutés (frontend Vitest avant→après, backend pytest +N)
- Lessons nouvelles (numéros + titres)
- Restes / risques (ce qui a été remis à plus tard et pourquoi)
- Prochaine action recommandée

## Référence

Sessions Calisthenia 05/05 (14 PRs #78-#91) et Phield (savepoint #89) — pattern reproductible mesuré productif.
