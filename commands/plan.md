Workflow Explore → Plan → Confirm → Code → Commit pour une tâche complexe.

Étapes :

1. **Explore** — lis les fichiers concernés (et leurs imports), comprends l'archi locale. Pas de code à ce stade.
2. **Plan** — propose un plan structuré :
   - Objectif en 1 phrase
   - Étapes (5-10) avec fichiers concernés
   - Tests à ajouter
   - Risques / points de vigilance
   - Estimation grossière (S / M / L)
3. **Confirm** — STOP. Demande validation explicite avant de coder. Ne commence à éditer que sur "ok / go / valide".
4. **Code** — exécute étape par étape, en cochant. Pour chaque étape :
   - Indique le fichier + résume le changement
   - Édite
   - Lance les tests / lint locaux pertinents
5. **Commit** — un seul commit propre OU une suite de commits atomiques selon la taille. Conventional commit strict.

Si en cours de route ça dérape (test bloquant, archi qui résiste, hypothèse fausse) : **STOP et re-plan**, pas d'enlisement.

Écris le plan dans `tasks/todo.md` sous une nouvelle section `### <feature> — <date>` pour pouvoir suivre l'avancement, à moins que la tâche soit petite (< 5 étapes) auquel cas la réponse en chat suffit.
