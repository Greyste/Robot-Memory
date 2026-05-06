# Robot-Memory

Mémoire et règles partagées pour mes sessions Claude Code, harmonisées entre tous mes projets (Phield, Calisthenia, etc.).

## Pourquoi ce repo

Sur Claude Code web il n'y a pas de `~/.claude/ROBOT.md` persistant. Ce repo sert de source de vérité centrale, accessible de n'importe quelle session via WebFetch sur le raw URL, ou copiable dans `~/.claude/` sur Claude Code desktop/CLI.

Il contient :

- **`ROBOT.md`** — règles transverses (greyste). Ce qui vaut pour TOUS mes projets.
- **`commands/`** — slash commands réutilisables à copier dans `~/.claude/commands/`.
- **`project-template/`** — boilerplate à copier dans tout nouveau repo (ou à appliquer aux existants).
- **`patterns/`** — snippets de patterns prouvés (tests, PR flow, savepoint).
- **`workflows.md`** — les workflows Claude que j'utilise (Explore-Plan-Confirm-Code, TDD, autonome, savepoint).

## Convention de nommage

Tous mes fichiers de mémoire / règles s'appellent `ROBOT.md` (ou `robot.md`). Mais Claude Code lit automatiquement `CLAUDE.md` à la racine d'un projet — donc ce dernier reste, mais réduit à une ligne `@ROBOT.md` qui importe le vrai contenu.

| Fichier | Rôle |
|---|---|
| `CLAUDE.md` (à la racine d'un projet) | Stub 1 ligne : `@ROBOT.md`. Lu auto par Claude Code. |
| `ROBOT.md` (à la racine d'un projet) | Mémoire projet (slim, ≤ 200 lignes). |
| `~/.claude/CLAUDE.md` (perso global) | Stub 1 ligne : `@./ROBOT.md` (référence le ROBOT.md de ce repo). |
| `~/.claude/ROBOT.md` ou ce repo | Mémoire perso globale (greyste). |
| `tasks/todo.md` | État des tâches / sprints, par projet. |
| `tasks/lessons.md` | Lessons learned numérotées, par projet. |

## Usage rapide

Voir `INSTALL.md` pour les 3 méthodes d'intégration (copie locale, symlink, WebFetch in-session).

## Statut

Document vivant. Chaque pattern qui se confirme cross-projets vient se cristalliser ici.
