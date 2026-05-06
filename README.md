# Robot-Memory

> Mémoire, règles et patterns partagés pour mes sessions Claude Code, harmonisés entre tous mes projets (Phield, Calisthenia, à venir).

## Pourquoi ce repo

Quand on bosse seul sur plusieurs projets avec Claude Code, on se retrouve à recopier les mêmes règles dans chaque `CLAUDE.md` ("squash-merge par défaut", "FR pour user / EN pour code", "pas de force-push main", etc.). À la 3ème duplication, ça diverge.

Robot-Memory centralise tout ce qui est **transverse** dans un endroit unique, pendant que chaque projet ne porte plus que son propre **stack-specific** dans son `ROBOT.md`.

Bonus : sur **Claude Code web**, il n'y a pas de `~/.claude/CLAUDE.md` qui persiste entre sessions. Ce repo sert de source de vérité centrale, fetchable via WebFetch en début de session.

## Philosophie

3 principes :

1. **Slim CLAUDE.md + skills lazy-loaded** — un `ROBOT.md` ≤ 200 lignes par projet, doc volumineuse dans `.claude/skills/` chargée à la demande. Mesuré -65 % de tokens d'amorce de session sur Phield.
2. **Une convention "robot" partout** — tous mes fichiers de mémoire s'appellent `ROBOT.md`. `CLAUDE.md` reste comme stub 1 ligne `@ROBOT.md` parce que Claude Code lit ce nom en dur, mais aucun contenu n'y vit.
3. **Patterns prouvés, pas opinions** — chaque règle dans `ROBOT.md` ou `patterns/` vient d'une session où l'absence de la règle a coûté du temps. Pas de wishful thinking.

## Structure

```
Robot-Memory/
├── README.md                          # ce fichier
├── ROBOT.md                           # règles transverses Greyste (~250 lignes)
├── INSTALL.md                         # 3 méthodes d'intégration (CLI/desktop/web)
├── workflows.md                       # 4 workflows Boris Cherny + autonome + savepoint
├── CROSS_PROJECT_ANALYSIS.md          # analyse Phield vs Calisthenia (divergences arbitrées)
├── global-settings.json.example       # permissions ~/.claude/settings.json pré-cochées
├── .gitignore
│
├── commands/                          # slash commands → ~/.claude/commands/
│   ├── ship.md                        # commit + push + PR draft
│   ├── bilan.md                       # récap fin de session structuré
│   ├── savepoint.md                   # capture l'avance + maj todo/lessons
│   ├── plan.md                        # Explore → Plan → Confirm → Code
│   ├── tdd.md                         # tests d'abord
│   ├── review.md                      # review critique senior
│   ├── lesson.md                      # ajoute une leçon à tasks/lessons.md
│   ├── autonomous.md                  # mode autonome long (CI watch + merge auto)
│   └── explain.md                     # explique un fichier / une fonction
│
├── project-template/                  # boilerplate à copier dans nouveaux repos
│   ├── CLAUDE.md                      # stub 1 ligne : @ROBOT.md
│   ├── ROBOT.md                       # template projet slim ≤ 200 lignes
│   ├── .gitignore.snippet             # à concaténer au .gitignore projet
│   ├── tasks/
│   │   ├── todo.md                    # template sprints + checkboxes
│   │   └── lessons.md                 # template avec 2 formats au choix
│   └── .claude/
│       ├── skills/README.md           # comment écrire un skill
│       ├── agents/README.md           # comment écrire un sub-agent
│       └── commands/lesson.md         # override projet du /lesson global
│
└── patterns/                          # 11 snippets réutilisables
    ├── tests-stub-orm.md              # SimpleNamespace + MagicMock backend
    ├── tests-mock-axios.md            # vi.mock client singleton frontend
    ├── tests-interceptor-401.md       # refresh-on-401 sans boucle infinie
    ├── savepoint-flow.md              # quand / comment savepointer
    ├── pre-push-checks.md             # hook git lint+types+tests
    ├── pr-one-intent.md               # split branch mélangée avant push
    ├── slim-claude-skills.md          # archi slim CLAUDE.md + skills lazy
    ├── sdk-aliases.md                 # weekly / explain-diff / ai-commit zsh
    ├── worktrees.md                   # multi-Claude avec git worktrees
    ├── wait-loops.md                  # Monitor / subscribe au lieu de sleep
    ├── keyboard-shortcuts.md          # # / @ / Esc Esc / Ctrl+R / Shift+Tab
    └── lesson-format.md               # numéroté Lxxx vs daté inline
```

## Convention de nommage

| Fichier | Emplacement | Rôle |
|---|---|---|
| `ROBOT.md` (ce repo) | racine de Robot-Memory | Règles transverses Greyste |
| `~/.claude/CLAUDE.md` | home global | Stub 1 ligne : `@~/Dev/Robot-Memory/ROBOT.md` |
| `<projet>/CLAUDE.md` | racine projet | Stub 1 ligne : `@ROBOT.md` |
| `<projet>/ROBOT.md` | racine projet | Mémoire projet slim (stack, conventions, état) |
| `<projet>/ROBOT.local.md` | racine projet (gitignored) | Notes locales, TODO du moment |
| `<projet>/tasks/todo.md` | projet | État sprints + checkboxes |
| `<projet>/tasks/lessons.md` | projet | Lessons learned (deux formats au choix) |
| `<projet>/.claude/skills/*.md` | projet | Doc volumineuse lazy-loadée |
| `<projet>/.claude/agents/*.md` | projet | Sub-agents domaine |
| `<projet>/.claude/commands/*.md` | projet | Slash commands projet (override possible) |

## Quick start (Claude Code CLI/desktop sur macOS)

```bash
# 1. Cloner le repo dans un emplacement stable
git clone git@github.com:Greyste/Robot-Memory.git ~/Dev/Robot-Memory

# 2. Faire pointer ~/.claude/CLAUDE.md vers le ROBOT.md du repo
mkdir -p ~/.claude
echo "@~/Dev/Robot-Memory/ROBOT.md" > ~/.claude/CLAUDE.md

# 3. Symlinker les slash commands (mises à jour automatiques sur git pull)
ln -s ~/Dev/Robot-Memory/commands ~/.claude/commands

# 4. Optionnel — copier l'exemple de settings
cp ~/Dev/Robot-Memory/global-settings.json.example ~/.claude/settings.json
# puis adapter (allowed-tools, deny list)
```

À chaque session Claude Code dans n'importe quel projet, tu auras maintenant :
- Les règles transverses chargées via `~/.claude/CLAUDE.md` → `@ROBOT.md`
- `/ship`, `/bilan`, `/savepoint`, `/plan`, `/tdd`, `/review`, `/lesson`, `/autonomous`, `/explain` disponibles
- Les permissions Claude Code pré-cochées (Boris Cherny — élimine 80 % des prompts de confirmation)

## Quick start (nouveau projet)

À la racine d'un repo projet, tu copies le boilerplate :

```bash
TEMPLATE=~/Dev/Robot-Memory/project-template

cp $TEMPLATE/CLAUDE.md ./CLAUDE.md          # stub @ROBOT.md
cp $TEMPLATE/ROBOT.md  ./ROBOT.md           # à customiser
mkdir -p tasks .claude/{skills,agents,commands}
cp $TEMPLATE/tasks/todo.md     ./tasks/
cp $TEMPLATE/tasks/lessons.md  ./tasks/
cp $TEMPLATE/.claude/skills/README.md   ./.claude/skills/
cp $TEMPLATE/.claude/agents/README.md   ./.claude/agents/
cp $TEMPLATE/.claude/commands/lesson.md ./.claude/commands/

cat $TEMPLATE/.gitignore.snippet >> .gitignore

# Puis remplir le ROBOT.md projet (identité, stack, commandes, état)
$EDITOR ROBOT.md
```

## Quick start (Claude Code web)

Pas de filesystem persistant entre sessions. Au début de chaque session importante :

> Lis `https://raw.githubusercontent.com/Greyste/Robot-Memory/main/ROBOT.md` avant de commencer, ce sont mes règles globales.

Pour les slash commands, copier-coller le contenu d'un fichier `commands/X.md` dans le prompt suffit pour cette session.

## Comment Claude Code l'utilise

Cascade de chargement à chaque session (du plus large au plus précis) :

1. `~/.claude/CLAUDE.md` (= stub `@~/Dev/Robot-Memory/ROBOT.md`) — règles globales
2. `<projet>/CLAUDE.md` (= stub `@ROBOT.md`) — règles projet
3. `<projet>/ROBOT.local.md` — notes locales (gitignored)
4. `<projet>/tasks/lessons.md` + `tasks/todo.md` — chargés en début de session par convention `ROBOT.md` §3

Les `.claude/skills/*.md` ne sont PAS chargés automatiquement : Claude les pull à la demande quand le sujet est touché. C'est ce qui permet de garder le `ROBOT.md` slim.

## Workflow d'usage type

### Session courte / one-shot
```
Alex: "fix le bug de pagination dans /pharmacies"
Claude: lit ROBOT.md global + projet, lit lessons.md (cherche pagination), corrige
        → /ship → PR draft → CI verte → squash merge
```

### Session productive autonome
```
Alex: "tu continues sur le backlog frontend tests"
Claude: /autonomous activé
        prend tâche du tasks/todo.md → plan court → code → tests locaux
        → /ship → subscribe_pr_activity → CI verte → merge → tâche suivante
        Toutes les 5-10 PRs : /savepoint → /bilan
        Quand ROI décroît : STOP avec diagnostic
```

### Session apprentissage
```
Alex: "explique-moi ce hook useAuth"
Claude: /explain → rôle / imbrication / logique / pièges / refacto suggérée
```

### Fin de soirée
```
Alex: "savepoint et bilan"
Claude: /savepoint → maj todo + lessons + commit + push + PR draft
        /bilan → PRs landed, tests ajoutés, lessons, restes, prochaine action
```

## Inspirations

- **Boris Cherny — "Mastering Claude Code in 30 minutes"** (Anthropic) : les 4 workflows, raccourcis clavier, SDK, worktrees, le principe "always give Claude a way to verify its work". Repris dans `ROBOT.md §9` et `workflows.md`.
- **Architecture Phield slim CLAUDE.md + 7 skills** : -65 % tokens d'amorce mesuré. Repris dans `patterns/slim-claude-skills.md`.
- **Workflow Calisthenia tasks/todo.md + tasks/lessons.md + /lesson** : structuration sprints + capture en continu. Repris en standard dans `project-template/`.
- **Sessions autonomes 14 PRs Calisthenia 05/05** : preuve qu'avec subscribe_pr_activity + Monitor + savepoint, le mode autonome long marche. Repris dans `commands/autonomous.md`.

## Statut

Document vivant. Chaque pattern qui se confirme cross-projets vient se cristalliser ici. Les divergences entre projets sont tracées dans `CROSS_PROJECT_ANALYSIS.md`.

**Owner** : Alex (Greyste). Solo, macOS, VS Code, GitHub Desktop.

**Mises à jour** : `cd ~/Dev/Robot-Memory && git pull` propage à toutes mes sessions immédiatement (si symlinks sur les commands).

## Voir aussi

- [`ROBOT.md`](./ROBOT.md) — les règles transverses elles-mêmes
- [`INSTALL.md`](./INSTALL.md) — 3 méthodes d'intégration détaillées
- [`workflows.md`](./workflows.md) — quand utiliser quel workflow
- [`CROSS_PROJECT_ANALYSIS.md`](./CROSS_PROJECT_ANALYSIS.md) — Phield vs Calisthenia, divergences arbitrées, skills réutilisables proposés
