# Pattern — Multi-Claude avec git worktrees

**Quand** : un gros refactor / une feature longue tourne sur une branche, et tu veux bosser en parallèle sur autre chose dans le même repo sans conflit.

## Setup

```bash
# Depuis le repo principal
git worktree add ../monrepo-feature-x feature-x

# Une nouvelle copie du repo dans ../monrepo-feature-x, sur la branche feature-x
cd ../monrepo-feature-x
claude   # instance Claude dédiée à cette branche
```

## Lister / nettoyer

```bash
git worktree list
git worktree remove ../monrepo-feature-x   # quand fini
git worktree prune                          # nettoie les références obsolètes
```

## Pourquoi pas juste 2 clones du repo ?

- Worktree partage le `.git` → pas besoin de re-cloner, plus rapide.
- Tu vois toutes les branches dans `git branch -a` depuis n'importe quel worktree.
- Un seul cache pour les remotes.

## Quand préférer 2 clones distincts

- Tu testes des configs git très différentes (rare).
- Le repo est tellement gros qu'un seul `.git` ralentit tout (rare).

## Référence

Boris Cherny "Mastering Claude Code in 30 min" — pattern multi-Claude solo.

## Cas d'usage observés

- Refactor large en cours sur `feat/refonte-v2`, mais besoin d'un hotfix urgent sur `main` → worktree `../repo-hotfix` + Claude dédié.
- Investigation d'un bug sur ancienne version → worktree sur le tag `v1.2.3` sans casser ton main.
