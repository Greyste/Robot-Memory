# Pattern — Aliases zsh exploitant le SDK Claude Code

**Source** : Boris Cherny "Mastering Claude Code in 30 min".

À ajouter dans `~/.zshrc`, puis `source ~/.zshrc`.

```bash
# Récap de ta semaine sur le repo courant
weekly() {
  claude -p "résume ce que j'ai fait cette semaine sur ce repo, en bullets concis" \
    --allowedTools "Bash(git log:*)" --output-format text
}

# Explainer de diff
explain-diff() {
  git diff "$@" | claude -p "explique ces changements en plain french, file par file" \
    --output-format text
}

# Commit message conventional auto
ai-commit() {
  local msg
  msg=$(git diff --staged | claude -p "génère UN message de commit conventional (feat/fix/chore/docs/refactor/test/perf/ci) court, ≤72 chars, en anglais. Pas de body. Juste la première ligne." --output-format text)
  if [ -z "$msg" ]; then
    echo "no staged changes or empty message"
    return 1
  fi
  echo "→ $msg"
  read -q "ok?Use this message? (y/n) "
  echo
  [ "$ok" = "y" ] && git commit -m "$msg"
}

# Review du dernier commit
review-last() {
  git show HEAD | claude -p "review ce commit comme un senior strict — bugs, sécu, perf, clean code. Format : liste numérotée par sévérité." \
    --output-format text
}

# Quick Q&A sur la codebase
ask() {
  claude -p "$*" --output-format text
}
```

## Usage

```bash
weekly                      # résume ma semaine
explain-diff                # explique unstaged
explain-diff main..HEAD     # explique le diff de la branche
ai-commit                   # commit avec message auto-généré
review-last                 # review du dernier commit
ask "pourquoi ce fichier importe tel module ?"
```

## Custom aliases utiles à ajouter

- `daily` (récap journalier)
- `weekly-team` (récap aggregating multi-repos)
- `pr-summary` (à coller dans le body d'une PR)

## Important

Toujours scoper `--allowedTools` au strict nécessaire. Pour `weekly` qui ne lit que `git log`, pas besoin de filesystem write ou Bash arbitraire.
