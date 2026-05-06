Capture l'avance de la session courante dans un savepoint propre.

Étapes :
1. **Sync `tasks/todo.md`** :
   - Coche tout ce qui est fini.
   - Ajoute les tâches faites mais pas listées.
   - Liste les restes du backlog avec leur état (`[ ]` / `[~]` skip volontaire avec justification).
   - Si un sprint vient de clôturer : nouvelle section `## Sprint N — <titre> (date, statut)` en haut, ne PAS purger les anciens sprints.
2. **Sync `tasks/lessons.md`** :
   - Ajoute les lessons nouvelles non encore documentées (cf. format `/lesson`).
3. **Sync `ROBOT.md` projet** section "État actuel" :
   - Branche courante, dernier commit, sprint en cours.
   - Métriques courantes (bundle, tests, lint).
4. **Crée une branche savepoint** si pas déjà sur une branche dédiée :
   `git checkout -b chore/savepoint-YYYY-MM-DD`
5. **Commit** : `chore(savepoint): <résumé 1 ligne de la session>`
6. **Push + PR draft**.
7. **Bilan court** (cf. `/bilan`).

But : la prochaine session reprend fresh sans relire l'historique. Le snapshot doit être self-contained.

Ne JAMAIS faire un savepoint sur `main` directement.
