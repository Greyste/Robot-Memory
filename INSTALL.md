# INSTALL — Intégrer Robot-Memory à un projet ou en global

Trois méthodes selon le contexte (Claude Code CLI/desktop vs web).

## A. Claude Code CLI/desktop (macOS) — recommandé

### A.1. Mémoire perso globale

Cloner ce repo dans un emplacement stable (ex. `~/Dev/Robot-Memory`) et créer un stub `~/.claude/CLAUDE.md` qui pointe vers son `ROBOT.md` :

```bash
git clone git@github.com:Greyste/Robot-Memory.git ~/Dev/Robot-Memory
mkdir -p ~/.claude
echo "@~/Dev/Robot-Memory/ROBOT.md" > ~/.claude/CLAUDE.md
```

Claude Code lit auto `~/.claude/CLAUDE.md` à chaque session, qui importe les règles de ce repo. Quand tu mets à jour `ROBOT.md` dans ce repo, ça se propage immédiatement à toutes tes sessions (pas besoin de re-installer).

### A.2. Slash commands globales

```bash
mkdir -p ~/.claude/commands
cp ~/Dev/Robot-Memory/commands/*.md ~/.claude/commands/
```

Tu invoques ensuite `/ship`, `/bilan`, `/savepoint`, `/plan`, `/tdd`, `/review`, `/lesson`, `/autonomous` depuis n'importe quel projet.

### A.3. Settings globaux

Voir `Robot-Memory/global-settings.json.example` pour un exemple de `~/.claude/settings.json` avec permissions et `allowed-tools` pré-cochés (Boris Cherny — élimine 80 % des prompts de confirmation).

### A.4. Pour un nouveau projet

À la racine du repo projet :

```bash
# Copie le template
cp ~/Dev/Robot-Memory/project-template/CLAUDE.md ./CLAUDE.md
cp ~/Dev/Robot-Memory/project-template/ROBOT.md ./ROBOT.md
mkdir -p tasks .claude/{skills,agents,commands}
cp ~/Dev/Robot-Memory/project-template/tasks/todo.md ./tasks/
cp ~/Dev/Robot-Memory/project-template/tasks/lessons.md ./tasks/
cp ~/Dev/Robot-Memory/project-template/.claude/commands/lesson.md ./.claude/commands/

# Ajoute les entrées au .gitignore
cat ~/Dev/Robot-Memory/project-template/.gitignore.snippet >> .gitignore
```

Puis remplis le `ROBOT.md` projet avec ton stack / archi / commandes / état actuel.

## B. Claude Code web — pas de filesystem persistant

Pas de `~/.claude/` qui survit entre sessions. Workaround :

### B.1. WebFetch en début de session

Dans le premier prompt de chaque session, demande :

> Lis `https://raw.githubusercontent.com/Greyste/Robot-Memory/main/ROBOT.md` avant de commencer, ce sont mes règles globales.

Claude Code web peut WebFetch et garder le contenu en contexte pour la session.

### B.2. Repo embedded

Pour un projet sur Claude Code web, le `CLAUDE.md` du repo (1 ligne `@ROBOT.md`) suffit puisque le repo contient son propre `ROBOT.md`. C'est juste pour les règles globales transverses qu'il faut le WebFetch initial.

## C. Hybride / minimal (pour petit projet ou one-shot)

Tu peux aussi juste copier-coller la section qui t'intéresse de `ROBOT.md` directement dans le `CLAUDE.md` du projet, sans passer par les imports. Moins propre mais zero setup.

## Vérifier que ça marche

Après install :
- Lance `claude` dans un projet équipé.
- Tape `/memory` (ou `# show memory`) pour vérifier que les fichiers sont bien chargés.
- Tape `/help` pour voir tes slash commands disponibles.

## Mise à jour

```bash
cd ~/Dev/Robot-Memory && git pull
# Si tu as copié les commands au lieu de symlinker :
cp commands/*.md ~/.claude/commands/
```

Pour les slash commands, tu peux aussi symlinker plutôt que copier :
```bash
rm -rf ~/.claude/commands
ln -s ~/Dev/Robot-Memory/commands ~/.claude/commands
```
