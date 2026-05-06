# Pattern — Pre-push checks

**But** : éviter les commits trailers `fix CI ruff` / `fix CI tsc` qui polluent l'historique.

## Hook git suggéré

`.git/hooks/pre-push` (ou via `husky` / `lefthook`) :

```bash
#!/usr/bin/env bash
set -euo pipefail

# Frontend (si applicable)
if [ -d frontend ]; then
  echo "→ Lint frontend"
  (cd frontend && npx eslint src --max-warnings=0)
  echo "→ Types frontend"
  (cd frontend && npx tsc --noEmit)
  echo "→ Tests frontend (run, pas watch)"
  (cd frontend && npx vitest run --reporter=dot)
fi

# Backend (si applicable)
if [ -d backend ]; then
  echo "→ Lint backend"
  (cd backend && ruff check .)
  echo "→ Tests backend (rapides seulement)"
  (cd backend && pytest -q -m "not slow")
fi

echo "✓ Pre-push OK"
```

`chmod +x .git/hooks/pre-push`.

## Alternative : commande `make check`

Si tu préfères pas hook (parfois on veut push une WIP sur une branche perso sans gate) :

```makefile
check: lint types tests

lint:
	cd frontend && npx eslint src
	cd backend && ruff check .

types:
	cd frontend && npx tsc --noEmit

tests:
	cd frontend && npx vitest run
	cd backend && pytest -q
```

Et appel `make check` avant push manuellement (le `/ship` slash command peut le déclencher).

## Anti-pattern : `--no-verify`

Ne JAMAIS utiliser `--no-verify` pour bypass un hook qui fail. Si le hook fail :
1. Lis le message d'erreur.
2. Fix la cause.
3. Re-stage + nouveau commit (jamais `--amend` après hook fail).

Si le hook lui-même est cassé / pas pertinent → corrige le hook, ne le bypass pas.
