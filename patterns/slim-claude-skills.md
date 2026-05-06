# Pattern — Slim CLAUDE.md + skills lazy-loaded

**Inspiration** : Phield, mesure -65 % de tokens d'amorce de session après refonte.

## Le problème

Un mega `CLAUDE.md` à 800 lignes (architecture détaillée, schémas DB, méthodologie domaine, historique sprints) :
- bouffe les tokens à chaque nouvelle conversation, même celles qui n'ont rien à voir avec la moitié du contenu ;
- devient difficile à maintenir (qui se rappelle qui a édité quoi ?) ;
- fait que Claude survole au lieu de lire.

## La solution

```
<projet>/
├── CLAUDE.md                 # 1 ligne : @ROBOT.md
├── ROBOT.md                  # ≤ 200 lignes — l'essentiel pour démarrer
├── ROBOT.local.md            # gitignored — notes locales
└── .claude/
    ├── skills/               # doc volumineuse, lazy-loadée
    │   ├── <projet>-structure.md
    │   ├── <projet>-db.md
    │   ├── <projet>-sprints.md
    │   ├── backend-python.md
    │   ├── frontend-react.md
    │   ├── design-system.md
    │   ├── deployment.md
    │   ├── data-sources.md
    │   └── auth-architecture.md
    ├── agents/               # sub-agents domaine
    │   └── <agent-name>.md
    └── commands/             # slash commands projet
        └── lesson.md
```

## Ce qui va dans `ROBOT.md` (chargé à chaque session)

- Identité projet (1-3 lignes)
- Stack (tableau)
- Variables d'env (sans secret)
- Commandes courantes (dev, test, build, lint)
- Stratégie git locale
- **Liste des skills disponibles** + 1 ligne expliquant quand les charger
- Conventions spécifiques projet (ex : floor 11px, max 3 zones gold, pas de flicage)
- Pièges connus à NE PAS reproduire (refs vers lessons)
- État actuel (sprint, branche, métriques)

## Ce qui va dans un skill (chargé à la demande)

- Schéma DB complet (35 tables, 21 RPCs, etc.)
- Arborescence détaillée d'un dossier
- Historique de 30 sprints
- Méthodologie domaine (1500 lignes de markdown)
- Process de migration / déploiement détaillé

## Comment savoir si un contenu doit migrer

Test : "Est-ce que je l'utilise dans 80 % de mes sessions ?"
- Oui → `ROBOT.md`.
- Non → skill.

Et la partie la plus stable / référentielle (table list, RPC list, design tokens) → toujours skill.

## Tooling

Pour vérifier la taille du `ROBOT.md` :

```bash
wc -l ROBOT.md   # cible : ≤ 200
```

Si > 200, identifier 1-2 sections candidates à extraire en skill.
