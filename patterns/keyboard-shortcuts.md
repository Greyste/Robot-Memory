# Pattern — Raccourcis clavier Claude Code CLI

**Source** : Boris Cherny "Mastering Claude Code in 30 min".

| Touche | Action | Quand l'utiliser |
|---|---|---|
| `Shift+Tab` | Auto-accept des éditions | Mode trust : Claude édite sans confirmation chaque fichier. Utile sur tâche bien cadrée. |
| `#` | Crée une mémoire (ajoutée au CLAUDE.md / ROBOT.md) | "On n'utilise jamais lodash" → `#`. Rapide. |
| `!` | Mode Bash inline | `!ls` exécute et l'output entre dans le contexte. |
| `@` | Injecter un fichier / dossier dans le contexte | `@src/components/Button.tsx`. Plus précis qu'un Read. |
| `Esc` | Annuler l'opération en cours | Claude part dans une mauvaise direction → coupe. |
| `Esc Esc` | Remonter dans l'historique | Puis `--resume` pour reprendre une session passée. |
| `Ctrl+R` | Voir le raisonnement détaillé | Debug : pourquoi Claude a fait ce choix. |

## `#` — le sous-utilisé

Pendant une session, dès que tu te dis "ah je dois lui dire que..." → tape `#` et l'info est enregistrée pour les prochaines sessions, dans le bon ROBOT.md (projet ou global selon où tu es).

Exemples :
- `# on utilise pnpm pas npm`
- `# le linter est dans backend/, pas à la racine`
- `# ne jamais toucher à scripts/data/raw/*`

## `@` vs Read tool

`@file` est plus rapide pour Claude (pas un appel d'outil), à privilégier pour injecter rapidement quelques fichiers en contexte.

Read tool reste meilleur pour :
- Lire un fichier précis avec ranges (offset/limit).
- Lire en boucle dans un script (Claude orchestre).

## Dictée macOS

Boris recommande la dictée système (Réglages → Clavier → Dictée) pour les prompts longs sans taper. Active aussi les raccourcis clavier Claude dans `/terminal-setup`.
