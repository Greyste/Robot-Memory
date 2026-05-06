# Workflows — comment Claude doit aborder une tâche

Adapter le workflow à la nature de la tâche est probablement le levier #1 de productivité avec Claude Code (Boris Cherny). Arrête de tout traiter pareil.

## 1. Explore → Plan → Confirm → Code → Commit

**Quand** : feature complexe, refactor multi-fichiers, intégration nouveau module.

**Étapes** :
1. **Explore** — Claude lit la base, comprend l'archi, repère les fichiers concernés.
2. **Plan** — propose un plan en 5-10 étapes dans `tasks/todo.md` ou en réponse.
3. **Confirm** — j'approuve / corrige avant qu'il code.
4. **Code** — exécution étape par étape, cocher au fur et à mesure.
5. **Commit** — conventional commit, PR, CI watch.

**Trigger** : le mot "plan" dans le prompt déclenche souvent ce mode. Sinon : "explore d'abord, propose un plan, attends ma validation avant de coder."

**Slash command associée** : `/plan`.

## 2. TDD — Write Tests → Commit → Code → Iterate → Commit

**Quand** : logique critique, algo de scoring, parsing complexe, parité Python ↔ SQL (cf. L056 Phield).

**Étapes** :
1. Décrire le comportement attendu (cas nominal + edge cases).
2. Claude écrit les tests, commit `test:`.
3. Claude implémente jusqu'à ce que tests passent.
4. Refactor si besoin, commit final.

**Pourquoi ça marche** : Claude est étonnamment bon en TDD parce que les tests lui donnent un signal de vérification clair (cf. §3 du ROBOT.md "Always give Claude a way to verify").

**Slash command associée** : `/tdd`.

## 3. Code → Screenshot → Iterate (UI)

**Quand** : UI, design system, alignement visuel, dark mode, responsive.

**Outils** : Puppeteer / Playwright pour screenshot, ou simulateur iOS / DevTools mobile.

**Étapes** :
1. Donner une cible visuelle (mockup, autre site, ou description précise).
2. Claude code une première version.
3. Screenshot → comparer → itérer.
4. Boucle jusqu'à match.

**Anti-patterns observés** :
- Hover dark "violent" → calibrer sur ΔL\* contre le fond, pas sur un token aliasé (L062 Phield).
- Tester en light + dark + responsive narrow window AVANT de merger (L030 Phield).

**Conseil** : sub-agent dédié si audit transverse (audit dark mode complet 5 min vs 1 h manuel).

## 4. Incantations courtes

**Quand** : opérations répétitives bien définies.

**Comment** : entraîner Claude (via ROBOT.md) à reconnaître mes raccourcis perso. Voir §11 ROBOT.md "Vocabulaire".

Ex : `commit, push, pr` → `/ship` (= conventional commit + push -u + ouvre PR draft).

**Slash commands** : `/ship`, `/savepoint`, `/bilan`, `/lesson`.

## 5. Mode autonome long ("tu continues")

**Quand** : session productive avec backlog clair, je laisse Claude enchaîner.

**Comportement attendu** :
- Prendre la prochaine tâche dans `tasks/todo.md`.
- Plan + code + push + ouvre PR.
- Watch CI via Monitor 1 min ou events `subscribe_pr_activity`.
- Merge auto quand vert (squash).
- Enchaîner avec la PR suivante.
- Bilan toutes les 5-10 PRs (ou à la demande).

**Garde-fous** :
- ROI décroissant : Claude doit dire quand les PRs restantes deviennent risquées (composants UI brittle, tests I/O lourds, etc.).
- Savepoint à mi-session pour ne rien perdre.
- Si une PR rouge en CI → fix d'abord, ne pas empiler de nouvelles PRs par-dessus.

**Slash command associée** : `/autonomous`.

**Réf historique** : session Calisthenia 05/05 — 14 PRs mergées #78-#91 en autonomie. Frontend Vitest 9 → 120 (+111), backend pytest +191. Pattern reproductible.

## 6. Savepoint

**Quand** : fin de session productive (3+ PRs ou 1 grosse feature livrée), ou à la demande.

**Étapes** :
1. Met à jour `tasks/todo.md` (cocher fini, ajouter restes).
2. Met à jour `tasks/lessons.md` si lessons nouvelles non documentées.
3. Commit `chore(savepoint): <résumé session>` sur une branche dédiée (`chore/savepoint-YYYY-MM-DD`).
4. Push + PR draft.
5. Bilan court : PRs landed, tests ajoutés, restes / risques.

**Slash command associée** : `/savepoint`.

## 7. Codebase Q&A — l'entrée recommandée par Boris Cherny

**Quand** : début sur un nouveau repo, ou besoin de comprendre un coin de code obscur.

**Exemples de questions** :
- "Pourquoi `recoverFromException` prend autant d'arguments ? Regarde l'historique git."
- "Qu'est-ce que j'ai shippé la semaine dernière ?"
- "Dans quelle version on a release l'API X ?"
- "Quels sont les flux d'auth dans ce repo ?"

Anthropic utilise ce pattern pour onboarder : passé de plusieurs semaines à 2-3 jours.

## Tableau récap

| Tâche | Workflow | Slash |
|---|---|---|
| Feature complexe | Explore → Plan → Confirm → Code | `/plan` |
| Logique critique | TDD | `/tdd` |
| UI / design | Code → Screenshot → Iterate | (manuel) |
| Op répétitive | Incantation | `/ship`, `/savepoint`, `/bilan` |
| Backlog à dérouler | Autonome long | `/autonomous` |
| Fin de session | Savepoint + bilan | `/savepoint` puis `/bilan` |
| Onboarding repo | Codebase Q&A | (manuel) |

## Choix par défaut

Si je ne précise rien et que la tâche fait > 3 étapes : **passer en plan mode automatiquement** (cf. ROBOT.md §3). Si la tâche fait < 3 étapes : exécution directe.
