# ROBOT.md — <NOM_PROJET>

> Slim ≤ 200 lignes. La doc volumineuse va dans `.claude/skills/` (lazy-loaded).
> Les règles transverses Greyste sont dans `~/Dev/Robot-Memory/ROBOT.md` (importé via `~/.claude/CLAUDE.md`).

## 1. Identité

**<NOM_PROJET>** — <pitch en 1 phrase>.

- **Repo** : `github.com/Greyste/<repo>` (privé / public)
- **Prod** : `https://<url-prod>`
- **Owner** : Alex
- **Statut** : <sprint courant ou phase actuelle>

(Si applicable) **Philosophie produit non-négociable** : <règle métier dure, ex: "aide commerciale, pas de flicage" pour Phield>.

## 2. Stack

| Couche | Tech |
|---|---|
| Frontend | <ex: React 19 + Vite 8 + Tailwind v4> |
| Backend | <ex: FastAPI + SQLAlchemy 2 / Supabase RPCs> |
| BDD | <ex: PostgreSQL via Supabase, région X, Session Pooler> |
| Tests | <ex: pytest + Vitest + Playwright> |
| Lint | <ex: ruff / ESLint + tsc strict> |
| CI | <fichier workflow + ce qui gate la merge> |
| Hébergement | <ex: Railway / Cloudflare Pages / Vercel> |

## 3. Variables d'environnement

```
VITE_X=<exemple>
DATABASE_URL=<...>
```

Pas de secret en clair ici. `.env.example` à la racine.

## 4. Commandes

```bash
# Dev local
<commande>

# Tests
<commande>

# Build prod
<commande>

# Lint / types
<commande>
```

## 5. Stratégie git

- **Branche principale** : `main`.
- **Branches** : `feat/<scope>` / `fix/<scope>` / `chore/<scope>` / `claude/<task>-<token>`.
- **Squash-merge** par défaut, conventional commits stricts.
- **Pre-push** : lint + types + tests locaux (cf. ROBOT.md global §5).

## 6. Skills disponibles

Lazy-loaded dans `.claude/skills/`. Charge à la demande.

| Skill | Quand l'invoquer |
|---|---|
| `<projet>-structure` | Avant de créer un fichier ou chercher où est un module |
| `<projet>-db` | Toute manipulation DB (tables, RPCs, migrations, RLS) |
| `<projet>-sprints` | Comprendre le contexte d'une feature, retracer un sprint |
| `<technique-1>` | <ex: backend-python, frontend-react, design-system> |

## 7. Sub-agents

- `<agent-name>` (`.claude/agents/<agent-name>.md`) — <quand l'invoquer, ex: "fitness-coach pour méthodologie callisthénie">

## 8. Workflow Claude pour ce projet

### Démarrage
Lis `tasks/lessons.md` + `tasks/todo.md`, dis ce qui est en cours.

### Conventions spécifiques au projet
- <règle 1, ex: "Floor a11y typo : 11px, fontSize <11 interdit">
- <règle 2, ex: "Card padding standard : V2.s.xl (18) sauf exception">
- <règle 3, ex: "Pas de comparatif entre commerciaux (philo aide-pas-flicage)">

### Pièges connus à NE PAS reproduire
- <piège 1 + ref vers `tasks/lessons.md` Lxxx>
- <piège 2>

## 9. État actuel

> Section à maintenir à jour à chaque savepoint (cf. `/savepoint`).

**Date** : <YYYY-MM-DD>
**Branche** : <branche courante>
**Sprint en cours** : <numéro + résumé>
**Dernière session** : <résumé 2-3 lignes>

### Métriques courantes
- Bundle main : <X kB gzip>
- Tests : <N>/<N> verts (frontend) / <N> tests pytest (backend)
- Lint : <clean / N warnings>
- DB : <N tables, N RPCs, N triggers, N migrations>

### Backlog code
- [ ] <tâche 1>
- [ ] <tâche 2>

### Actions Alex (manuel, hors code)
- [ ] <action infra / dashboard>
- [ ] <action manuelle>
