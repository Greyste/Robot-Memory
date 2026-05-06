Mode autonome long — enchaîne les PRs sans demander confirmation à chaque étape.

Activé par : `/autonomous`, `tu continues`, `vas-y en autonome`, `enchaîne`.

Boucle à exécuter :

1. **Prendre la prochaine tâche** dans `tasks/todo.md` (ou demander quelle priorité si ambigu).
2. **Plan court** (1-3 lignes en réponse) — pas de plan complet sauf si la tâche est complexe (alors basculer en `/plan`).
3. **Code + tests locaux** — lint + types + tests passent en local AVANT push (pre-push gate ROBOT.md §5).
4. **Push + PR draft** (= `/ship`).
5. **Watch CI** :
   - Si `subscribe_pr_activity` actif : ne rien faire, l'event arrive.
   - Sinon : Monitor poll 1 min sur le statut.
6. **Si CI verte** → squash-merge auto.
7. **Si CI rouge** → fix d'abord, ne pas empiler de nouvelles PRs par-dessus.
8. **Toutes les 5-10 PRs** ou tâches lourdes : savepoint (`/savepoint`).
9. **Quand le ROI décroît** (composants UI brittle, tests I/O lourds, dataset complexe) : STOP et bilan avec le diagnostic ROI.

Garde-fous :
- **Une PR = une intention** — ne pas mélanger 2 sujets dans le même push.
- **Squash-merge par défaut** sauf consigne contraire.
- **Pas de force-push sur main**, jamais. Sur les autres branches : avec prudence.
- **Pas de `--no-verify`** si un hook fail — investigue la cause.
- **Si une décision non-triviale émerge** (refacto large, breaking change, dépendance majeure) → STOP et demande validation.

Communication minimale pendant l'autonome : 1 ligne par étape, pas de récap après chaque action. Le bilan vient à la fin.

Réf : Calisthenia 05/05 — 14 PRs en autonome (#78-#91), Vitest 9 → 120, pytest +191. Pattern reproductible.
