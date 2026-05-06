# Analyse cross-projets — Phield vs Calisthenia

> Réponse au brief d'harmonisation reçu en input. Synthèse des règles à promouvoir en global, à laisser projet, et des divergences à arbitrer.

## 1. À promouvoir en global (`Robot-Memory/ROBOT.md`)

Patterns transverses qui valent pour TOUS mes projets, déjà intégrés dans `ROBOT.md` :

| Pattern | Source | Section ROBOT.md |
|---|---|---|
| Conventional commits stricts + squash-merge default | Phield + Calisthenia | §4 Git |
| Une PR = une intention, split avant push | Phield | §4 Git + `patterns/pr-one-intent.md` |
| Pre-push lint+types+tests local | Phield (anti "fix CI ruff" trailers) | §5 CI/tests + `patterns/pre-push-checks.md` |
| Wait-loops : Monitor 1min ou subscribe_pr_activity, jamais sleep | Calisthenia | §5 + `patterns/wait-loops.md` |
| Concision, pas de récap, code direct | Calisthenia | §2 Communication |
| FR user / EN code-commits | Calisthenia | §1 Identité |
| Naming branches `claude/<task>-<token>` | Calisthenia | §4 Git |
| Jamais `--no-verify`, force-push main, .env commits | Phield + Calisthenia | §4 Git + §6 Sécu |
| Lessons learned (deux formats) | Phield (Lxxx) + Calisthenia (daté) | §7 + `patterns/lesson-format.md` |
| Slim CLAUDE.md + skills lazy-loaded | Phield (-65% tokens) | §8 + `patterns/slim-claude-skills.md` |
| Sub-agents pour audits transverses | Phield | §8 |
| Anti-pattern test logique async (2 fails → e2e) | Phield + Calisthenia | §5 |
| Stream timeout > ~400 lignes | Calisthenia | §10 |
| Sandbox limits (push tags / delete branch 403) | Calisthenia | §10 |

Patterns de tests promus en `patterns/` réutilisables : `tests-stub-orm.md`, `tests-mock-axios.md`, `tests-interceptor-401.md`.

## 2. À laisser projet-spécifique

Règles qui ne s'imposent pas hors du projet d'origine.

### Phield-only
- **Philosophie aide-pas-flicage** (pas de KPIs individuels, pas de `by_commercial[]`) — métier B2B pharmacie.
- Conventions palette **`apo.*`** / **`pharos.*`** — design system propre.
- **SIRET fait foi** (L001), **opposition_prospection** lecture seule (L008) — métier pharmacie.
- Sources externes : data.gouv `dataset_id` stable (L049), INPI rate-limit 1 req/s (L020), Doctolib fragile (L004), FINESS source `nb_lits` (L021).
- **Supabase Session Pooler obligatoire** (L011) + asyncpg SSL + `statement_cache_size=0` (L014) — propre à Phield Railway+Supabase eu-west-1.
- Skills `backend-python`, `frontend-react`, `design-system`, `data-sources`, `auth-architecture`, `scoring-algorithm`, `deployment` — génériques au nom près, exemples Phield-spécifiques.

### Calisthenia-only
- **Floor a11y typo 11px**, **Card padding V2.s.xl (18)**, **Max 3 zones gold** — design system V2 propre.
- Méthodologie callisthénie (Classic / GtG / familles / ultimates / niveaux XP).
- **`client_uid` UUID v4** sur PlayPage pour idempotence offline PWA — propre à PWA + offline.
- Tier free/alpha/beta/premium UI — modèle monétisation propre.
- Skills `calisthenia-structure`, `-supabase`, `-sprints` — projet-spécifiques par contenu.
- Sub-agent `fitness-coach` — domaine méthodologie fitness.

## 3. Divergences détectées entre projets

| Sujet | Phield | Calisthenia | Reco harmonisée |
|---|---|---|---|
| **Format lessons** | Numéroté `Lxxx` | Daté `[YYYY-MM-DD]` | Garder les deux (cf. `patterns/lesson-format.md`), choix par projet selon volume. **Pas d'unification forcée** : les deux formats ont leurs avantages. |
| **Emplacement lessons/todo** | racine (`lessons.md`, `todo.md`) | `tasks/` (`tasks/lessons.md`) | **Préférer `tasks/`** (plus propre, scope clair). À migrer Phield au prochain savepoint. |
| **Sprint structure** | Sprints non-numérotés explicitement dans todo.md | `## Sprint N — titre (date, statut)` strict | **Adopter Calisthenia format** (clair, recherchable). Phield gagne à l'adopter. |
| **Squash titre** | "Titre reformaté avec `(#NN)`" | Standard squash GitHub | **Aligné** — c'est le défaut GitHub squash. |
| **Branch naming Claude** | Pas explicité | `claude/<task>-<token>` | **Adopter Calisthenia** dans ROBOT.md global (déjà fait §4). |
| **CI gate** | ruff + pip-audit + tsc + ESLint + npm audit + pytest + Vitest + Vite build | lint + test + build (deploy gate) | Phield plus strict — laisser projet, mais **inscrire `pip-audit HIGH+ + npm audit HIGH+`** comme défaut quand il y a une couche audit. |
| **Sub-agents** | Ad-hoc (audits ponctuels) | Permanent (`fitness-coach`) | **Les deux légitimes**. Documenter comme deux usages valides dans `project-template/.claude/agents/README.md`. |
| **Slash commands** | Pas listées dans le brief | `/lesson` projet | **Promouvoir 8 commands en global** (`commands/`) + `/lesson` peut être override projet pour adapter format. |

## 4. Greyste.md révisé — proposition

Le `ROBOT.md` créé dans ce repo intègre déjà tout ça. La structure :

1. Identité (qui je suis, ce que Claude joue)
2. Communication (concision, FR/EN, no récap)
3. Workflow de session (start, en cours, savepoint)
4. Git (hard rules + interdits + recovery)
5. CI / tests / pré-push (gates, wait-loops, anti-patterns)
6. Sécurité (secrets, cookies, audit, rate limit)
7. Lessons learned (deux formats)
8. Architecture mémoire Claude (slim + skills + cascade + sub-agents)
9. Boris Cherny — setup essentiel (allowed-tools, raccourcis, 4 workflows, SDK, worktrees, Codebase Q&A)
10. Limites du sandbox / harness
11. Vocabulaire perso (incantations)
12. Anti-patterns à fuir

**Total : ~250 lignes**, dans le créneau slim. Si je devais couper plus, je migrerais §9 (Boris Cherny) vers `workflows.md` qui le couvre déjà partiellement.

## 5. Nouveaux skills réutilisables proposés

À créer dans `Robot-Memory/skills-templates/` (à venir, non créés ici par souci de scope) :

### Skill `editorial-design-tokens`
- Rampes de couleur calibrées sur ΔL* (perceptual luminance contrast)
- Hover dark = token plein, jamais alpha modifier (cf. L062 Phield + lessons Calisthenia sprint 33+)
- Floor a11y typo (Calisthenia : 11px) configurable par projet
- Max N zones d'accent par viewport (anti-inflation)
- Hairline conventions (gold 22% sur dark, ink sur light)

**Cible** : tout projet avec design system + dark mode override + souci a11y.

### Skill `pr-flow-with-savepoint`
- Danse `/ship` → CI watch → squash-merge → savepoint
- Patterns de subscribe_pr_activity vs Monitor poll
- Recovery après squash-merge (rebase --onto)
- Recovery après codemod en cascade (refaire from-scratch)
- Format du commit savepoint + body

**Cible** : tout projet avec CI gate + auto-deploy.

### Skill `webhook-driven-session`
- Comment configurer subscribe_pr_activity correctement
- Patterns de réception d'event github-webhook-activity
- Différencier événements actionnables vs bruit
- Ne JAMAIS poll quand subscribed

**Cible** : sessions autonomes longues sur Claude Code web.

### Skill `frontend-test-patterns`
- Mock axios singleton (`vi.mock("./client")`)
- Interceptor refresh-on-401 sans boucle infinie
- Mock React Query avec setQueryData
- Anti-pattern timing async → e2e

**Cible** : tout projet React + axios + React Query + auth.

### Skill `backend-test-patterns`
- `SimpleNamespace` stub ORM
- `MagicMock` DB session
- `pytest --noconftest` quand conftest exige DB
- Parité Python ↔ SQL test explicite

**Cible** : tout projet FastAPI / SQLAlchemy avec scoring/logique métier dupliquée.

## 6. Questions ouvertes

1. **Migration Phield `lessons.md` racine → `tasks/lessons.md`** : ✅ **fait** dans Phield PR #93 (squash-merged dans main).
2. **Adoption format sprint Calisthenia dans Phield todo.md** : ✅ **fait** dans Phield PR #93 (convention écrite dans ROBOT.md § Conventions de format, pas de rewrite historique).
3. **Skills templates** : créer un dossier `Robot-Memory/skills-templates/` avec les 5 skills proposés (en attente de validation).
4. **Repo claude-rules existant** : ce Robot-Memory remplace claude-rules ou cohabite ?

## 7. PRs d'harmonisation — historique d'application

| Repo | PR | Statut | Notes |
|---|---|---|---|
| `Greyste/calisthenia-rpg` | [#70](https://github.com/Greyste/calisthenia-rpg/pull/70) | mergée (60e66da) + lesson capture (b136da8) | Déjà ~95 % conforme avant. Renommage CLAUDE.md → ROBOT.md + stub + .gitignore snippet. |
| `Greyste/pharos` (Phield) | [#93](https://github.com/Greyste/pharos/pull/93) | mergée (f9d76bd) | Renommage + slim ROBOT.md (163 L) + déplacement `lessons.md` + `todo.md` vers `tasks/` + format sprint pour les nouveaux. |

### Bug observé sur les 2 PRs (intégré comme règle ROBOT.md §5 + commands/autonomous.md)

Les 2 sessions ont buté sur le même piège : `subscribe_pr_activity` puis silence prolongé (8-9 min) parce que la CI est passée verte sans event de notification. La souscription ne notifie que **les échecs CI et les review comments**, pas les succès silencieux.

**Règle ajoutée** (PR Robot-Memory #4) : re-check actif via `pull_request_read get_check_runs` à intervalle = (durée typique CI / 2), squash-merge auto sur succès sans demander confirmation. Détail dans `commands/autonomous.md` § "Watch CI" + `patterns/wait-loops.md`.
