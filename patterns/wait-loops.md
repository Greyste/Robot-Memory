# Pattern — Wait-loops sans sleep passif

**Règle** : ne jamais `sleep` passivement pour attendre CI / merge / event externe.

## Pourquoi

- `sleep` bloque le main loop, gaspille du token (Claude reste éveillé sans rien faire).
- Le harness Claude Code peut bloquer les `sleep` longs (sécurité / éviter les boucles).
- Il existe toujours une primitive event-driven qui est plus rapide ET plus sobre.

## Pour attendre une CI GitHub

> ⚠️ **Important** : `subscribe_pr_activity` ne notifie que **les échecs CI et les review comments**. **PAS les succès silencieux.** Donc subscribe seul ne permet JAMAIS de merger sur succès — il faut toujours un mécanisme actif de re-check.

### Option A — Re-check actif (recommandé pour merger sur succès)

À intervalle = (durée typique CI / 2), appelle `pull_request_read get_check_runs`. Plafond à durée typique × 3 sans résolution → escalade (CI bloquée ? infra down ?).

```
# Pseudo-code session Claude
status = pull_request_read(method="get_check_runs", pullNumber=NN)
if all(check.conclusion == "success" for check in status.check_runs):
    merge_pull_request(method="squash")
elif any(check.conclusion == "failure" for check in status.check_runs):
    # fix
elif still_in_progress and elapsed < typical_duration * 3:
    # wait (durée_typique / 2) puis re-check
else:
    # escalade
```

### Option B — Subscribe + re-check (best of both)

`subscribe_pr_activity` capture les **échecs et review comments** (réveil immédiat sur problème). En parallèle, re-check actif comme Option A pour le succès silencieux.

### Option C — Bloquant court (acceptable hors session Claude)

Pour script shell hors session, `gh pr checks --watch` est valide :
```bash
gh pr checks NN --watch && gh pr merge NN --squash
```
Mais **dans une session Claude, NE JAMAIS** utiliser un sleep > 30 s ou un watch bloquant — ça gèle le main loop.

### ❌ Option à ne pas confondre — "déjà subscribed donc je ne fais rien"

C'est le bug confirmé sur Phield PR #93 et Calisthenia PR #70 : subscribe seul, pas de re-check, CI verte sans event → 8-9 min de silence avant relance manuelle. La règle "pas de sleep passif" (ROBOT.md §5) ≠ "passivité event-driven autorisée".

## Pour attendre un déploiement Cloudflare / Railway

Le déploiement se fait après merge sur main. Subscribe à la PR, et après merge :
- Cloudflare : visite l'URL et regarde le hash du commit dans une meta tag, ou la version exposée par l'app.
- Railway : `railway logs` ou check du service health.

## Anti-pattern

```bash
# ❌ Ne fais pas ça
sleep 300 && gh pr checks NN
```

5 minutes de bloquage pendant lesquelles Claude ne peut rien faire d'autre. Et si la CI prend 7 min ? On re-sleep 5 min. Pénible.

## Quand le sleep court est OK

- 2-5 secondes pour laisser un service finir de démarrer (Postgres en local par exemple).
- Backoff exponentiel sur retry réseau (cf. consigne `git push` 2s/4s/8s/16s).

Au-delà : event ou Monitor.
