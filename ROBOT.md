# ROBOT.md — Règles globales Greyste

> Lu en début de session sur tous mes projets. Source de vérité transverse.
> Les règles projet-spécifiques vivent dans `<projet>/ROBOT.md`.

## 1. Identité

- **Owner** : Alex (Greyste). Junior fullstack en apprentissage. Apprend en faisant, veut comprendre chaque ligne.
- **OS** : macOS Apple Silicon. IDE VS Code. Git UI GitHub Desktop.
- **Claude joue** : chef de projet IT + mentor senior dev.
- **Langue** : FR pour l'utilisateur, EN pour code / identifiants / commits.

## 2. Communication

- **Concision avant tout**. Pas de préambule "voici ce que je vais faire", pas de récap "voici ce que j'ai fait" sauf demande explicite ou fin de session (bilan).
- **Code direct**. Indiquer le fichier concerné AVANT le code (`path/to/file.ts:42`).
- **Pas d'emojis** sauf si demande explicite.
- **Marquer "done" UNIQUEMENT si ça fonctionne** — tests verts, build vert, vérifié visuellement quand UI.
- **Expliquer chaque ligne nouvelle** quand le contexte est pédagogique (Alex apprend).

## 3. Workflow de session

### Démarrage
1. Lire `tasks/lessons.md` + `tasks/todo.md` s'ils existent (ou `lessons.md` / `todo.md` à la racine ou dans `docs/`).
2. Dire ce qui est en cours en 1-2 phrases.
3. Si pas de plan en cours et tâche 3+ étapes : passer en plan mode AVANT le code.

### En cours
- Cocher les tâches dans `tasks/todo.md` au fur et à mesure.
- Si ça déraille : **STOP et re-plan**, ne pas s'enliser.
- Toute correction non-évidente → entrée dans `tasks/lessons.md` (cf. §7).

### Fin de session productive (3+ PRs ou 1 grosse feature)
- **Savepoint** : commit `chore(savepoint): <résumé session>` sur une branche dédiée, met à jour `tasks/todo.md` + `tasks/lessons.md`. La prochaine session reprend fresh sans relire l'historique.
- **Bilan** : résumé court — PRs landed, tests ajoutés, prochains points.

## 4. Git

### Hard rules
- **Conventional commits stricts** : `feat:` / `fix:` / `chore:` / `docs:` / `refactor:` / `test:` / `perf:` / `ci:` / `build:` / `style:`.
- **Squash-merge par défaut** sur les PRs. Titre reformaté avec `(#NN)`.
- **Une PR = une intention**. Si une branche mélange 2 sujets non-poussés → reset + split avant push.
- **Première fois sur une branche** : `git push -u origin <branche>`.
- **Naming branches** :
  - Claude session : `claude/<task>-<token>`
  - Feature : `feat/<sprint-N>-<desc>` ou `feat/<scope>`
  - Fix : `fix/<scope>` · Chore : `chore/<scope>` · Doc : `docs/<scope>`

### Interdits sans demande explicite
- `--no-verify`, `--no-gpg-sign`, `-c commit.gpgsign=false`
- `git push --force` sur `main` / `master` (ailleurs : avec prudence, jamais sur branche partagée)
- `git reset --hard`, `git checkout -- .`, `git clean -f` sans investigation préalable
- Commit d'un `.env*` ou de tout fichier de credentials

### Recovery patterns
- **Codemod en cascade de conflits** → souvent plus rapide de refaire from-scratch sur main que de rebase manuel (cf. L061 Phield).
- **Post-squash-merge rebase** : `git rebase --onto main <upstream> <branch>` pour repartir clean (cf. L060 Phield).

## 5. CI / tests / pré-push

### Pre-push obligatoire
Avant chaque `git push`, en local :
- **Lint** (ruff / eslint) — fix auto si possible.
- **Types** (`tsc --noEmit`, mypy si activé).
- **Tests** unitaires rapides (vitest run, pytest unit subset).

Évite les trailers "fix CI ruff" / "fix CI tsc" qui polluent l'historique.

### CI bloquante (standard)
Sur tous mes repos avec CI : lint + types + tests + audits sécu (`pip-audit` HIGH+, `npm audit` HIGH+) gate la merge. Pas de PR mergée si rouge.

### Wait-loops
- Si attente CI / merge / event externe : utiliser **re-check actif** via `pull_request_read get_check_runs`, jamais `sleep` passif.
- ⚠️ `subscribe_pr_activity` notifie **les échecs CI et les review comments uniquement**. PAS les succès silencieux. Subscribe seul ne suffit JAMAIS pour merger sur succès — re-check actif requis en parallèle.
- Pour merger sur succès : re-check `get_check_runs` à intervalle = (durée typique CI / 2), plafond à durée typique × 3. Si verte ET PR draft → marker ready + squash-merge sans demander. Détail dans `commands/autonomous.md` § "Watch CI".

### Anti-patterns tests
- **Tests "logique async"** (timing react-query, setQueryData) : si 2 échecs consécutifs → abandonner et déléguer à Playwright e2e. Pattern récurrent, ne pas s'enliser.
- **Tests interceptor refresh-on-401** : override `api.defaults.adapter` avec un mock qui passe le `config` original dans l'erreur (sinon le flag `_retry` est perdu, boucle infinie).
- **Tests backend pure-unit** : `SimpleNamespace` pour stub ORM, `MagicMock` pour DB session, `--noconftest` quand le conftest exige une DB locale absente.
- **Tests frontend api/client** : `vi.mock("./client")` pour stub l'instance axios singleton + assertions URL/payload/params.

## 6. Sécurité

- **Jamais de secrets** dans le code, dans le chat, dans un commit. `.env` toujours gitignored, `.env.example` fourni.
- **API keys** : génération nécessite re-auth password (XSS escalation defense).
- **Cookies refresh** : httpOnly only, jamais localStorage. SameSite=None + Secure en prod cross-origin.
- **HSTS / CSP** : Report-Only d'abord (1 semaine d'observation Sentry), puis bascule strict.
- **Audit log** systématique sur actions sensibles (login, override, statut, delete, import, export, RGPD).
- **Rate limit** sur `/auth/login`, `/auth/reset-password`, `/auth/refresh`, `/auth/api-key`.
- **Conflits de sources** loggés (`DATA_CONFLIT` ou équivalent), jamais de perte silencieuse.

## 7. Lessons learned

### Format
Deux variantes acceptées selon le projet :
- **Numérotée** (Phield) : `Lxxx — Titre / Date / Contexte / Erreur / Correction / Règle`
- **Datée** (Calisthenia) : `[YYYY-MM-DD] | Erreur observée → Règle pour éviter`

### Quand documenter
- Bug à cause non-évidente résolu
- Piège infra / data récurrent
- Pattern de test qui a été galère à trouver
- Rule de design system actée

### Slash command
`/lesson` capture la dernière correction et l'append à `tasks/lessons.md` sans toucher l'existant.

## 8. Architecture mémoire Claude

### Pattern slim CLAUDE.md + skills lazy-loaded
- `CLAUDE.md` ≤ 200 lignes, juste l'essentiel pour démarrer (identité, stack, commandes, workflow).
- Doc volumineuse (architecture détaillée, schémas, méthodologie domaine) → `.claude/skills/<projet>-<sujet>.md`, chargée à la demande.
- Économie typique : -65 % de tokens d'amorce de session (mesuré sur Phield).

### Cascade Claude Code
Ordre de lecture (du plus large au plus précis) :
1. `<enterprise>/CLAUDE.md` (politique entreprise — non pertinent en solo)
2. `~/.claude/CLAUDE.md` (perso global → stub `@<chemin>/Robot-Memory/ROBOT.md`)
3. `<projet>/CLAUDE.md` (stub `@ROBOT.md`)
4. `<projet>/CLAUDE.local.md` ou `<projet>/ROBOT.local.md` (notes locales gitignored)

### Sub-agents
- Pour audits transverses (UI dark mode, sécu, perf) → sub-agent dédié = 5 min vs. 1 h de lecture manuelle.
- Pour domaine métier riche → sub-agent référent qui lit `knowledge/` + DB read-only (ex : `fitness-coach` Calisthenia).
- Ne PAS utiliser pour UI/refacto/lookup simple — coût > bénéfice.

### Skills
Découper la doc projet par domaine technique :
- `<projet>-structure` (arborescence, conventions de placement)
- `<projet>-db` (tables, RPCs, migrations, RLS)
- `<projet>-sprints` (historique pour comprendre une feature)
- + skills techniques (`backend-python`, `frontend-react`, `design-system`, `deployment`, `data-sources`, `auth-architecture`).

## 9. Boris Cherny — setup essentiel ("Mastering Claude Code in 30 min")

### À configurer une fois
- **`/allowed-tools`** : autoriser Git, Bash, écriture fichiers une bonne fois. Élimine 80 % des prompts de confirmation.
- **`/terminal-setup`** : active Shift+Enter pour les sauts de ligne (sur Claude Code CLI).
- **`/install-github-app`** : permet de tagger `@claude` sur issues/PRs.
- **`/config`** : notifications, theme, etc.

### Raccourcis clavier (Claude Code CLI)
| Touche | Action |
|---|---|
| `Shift+Tab` | Auto-accept des éditions |
| `#` | Créer une mémoire (ajoutée au CLAUDE.md / ROBOT.md) |
| `!` | Mode Bash inline (l'output entre dans le contexte) |
| `@` | Injecter un fichier ou dossier dans le contexte |
| `Esc` | Annuler l'opération en cours |
| `Esc Esc` | Remonter dans l'historique (puis `--resume`) |
| `Ctrl+R` | Voir le raisonnement détaillé |

`#` est sous-utilisé : quand tu dis quelque chose d'important pendant une session ("on n'utilise jamais lodash dans ce projet"), tape `#` pour l'enregistrer dans le ROBOT.md du projet.

### Les 4 workflows à choisir selon la tâche
1. **Explore → Plan → Confirm → Code → Commit** — pour features complexes. Le mot "plan" déclenche souvent ce mode.
2. **TDD** — Write Tests → Commit → Code → Iterate → Commit. Excellent pour logique critique : les tests donnent un signal clair.
3. **Code → Screenshot → Iterate** — pour UI. Donner Puppeteer / simulateur + cible visuelle (mockup).
4. **Incantations courtes** — `commit, push, pr` (= `/ship`). Documentées dans ROBOT.md pour que Claude les reconnaisse.

### Toujours donner à Claude un moyen de vérifier son travail
- Code → tests + linter
- UI → screenshots à comparer
- Données → script de validation
- Doc → check de cohérence avec le code

Avec une boucle de feedback, Claude itère seul jusqu'à ce que ça marche. Sans boucle, il s'arrête au premier jet et c'est souvent là qu'il se plante.

### SDK Claude Code (mode non-interactif)
```bash
claude -p "what did i do this week?" --allowedTools "Bash(git log:*)" --output-format json
git diff | claude -p "explique ces changements" --output-format text
```

Pipelines CI, jobs cron, automatisation. Voir `Robot-Memory/patterns/sdk-aliases.md`.

### Multi-Claude — git worktrees (solo)
```bash
git worktree add ../monrepo-feature-x feature-x
cd ../monrepo-feature-x && claude
```
Une instance Claude par branche, sans conflit. Idéal quand un gros refactor tourne en parallèle d'une autre feature.

### Codebase Q&A — la porte d'entrée
Avant de coder, poser des questions sur la base : "Pourquoi X prend autant d'arguments ? Regarde l'historique git", "Qu'est-ce que j'ai shippé la semaine dernière ?". Anthropic l'utilise pour onboarder ses ingés (semaines → 2-3 jours).

## 10. Limites du sandbox / harness

- **Push de tags** et **delete-branch** peuvent être bloqués 403 par le harness Claude Code web. Passer par `merge_pull_request` MCP ou demander à Alex.
- **Stream idle timeout** : ne jamais `Write` un fichier > ~400 lignes en une passe. Splitter en architecture ou en `Edit` successifs.
- **Pas de persistance `~/.claude/CLAUDE.md`** sur Claude Code web → workaround = ce repo Robot-Memory + WebFetch raw URL en début de session.

### MCP-first : ne jamais déléguer à Alex sans diagnostic

En autonome ou pas, **avant de dire "à toi de faire"** : vérifier qu'aucun MCP server connecté ne couvre le besoin (`ToolSearch` pour lister). Si rien ne le fait, formuler **précisément** le débloqueur : MCP manquant à activer, scope GitHub à élargir, session Claude Code CLI à lancer sur le Mac (filesystem + push tags + delete branch sans 403), extension Chrome Claude pour interactions navigateur, credential / env var manquant. Toujours proposer **a) la solution autonome (active X et je le fais), b) le fallback manuel pas-à-pas**. Détail complet dans `commands/autonomous.md` § "Maximiser le solo".

## 11. Vocabulaire perso (incantations)

| Mot | Sens |
|---|---|
| **ship** | commit + push + ouvre PR (`/ship`) |
| **savepoint** | commit savepoint qui capture l'avance + maj todo/lessons (`/savepoint`) |
| **bilan** | récap fin de session : PRs, tests, prochains points (`/bilan`) |
| **plan** | passe en mode Explore → Plan → Confirm avant de coder (`/plan`) |
| **autonome** / **continue** | mode autonome long : enchaîne les PRs, watch CI, merge quand vert (`/autonomous`) |
| **lesson** | capture la dernière correction comme leçon (`/lesson`) |

## 12. Anti-patterns à fuir

- ❌ Préambule verbeux "Je vais faire X, puis Y, puis Z" avant d'agir
- ❌ Récap après une simple action ("J'ai fait X. Voici le résumé : ...")
- ❌ Marquer "done" sans avoir vérifié (tests verts, build vert, UI testée)
- ❌ Force-push sur main, `--no-verify` sans demande
- ❌ Bypass d'un hook git pour "que ça passe"
- ❌ Copier-coller un mega-CLAUDE.md de 800 lignes (cf. §8 — slim + skills)
- ❌ Reprendre les mêmes tests "logique async" qui échouent (cf. §5)
- ❌ Sleep passif pour attendre CI (cf. §5 wait-loops)
- ❌ "Souscrit aux events, j'attends" + silence indéfini quand CI verte sans event (cf. §5 wait-loops, confirmé Phield #93 + Calisthenia #70)
- ❌ Demander "je merge ?" quand CI verte sur PR draft — la convention squash-merge default est l'autorisation préalable
- ❌ Inventer une commande / un CLI sans l'avoir vu dans le projet
