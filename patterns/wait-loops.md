# Pattern — Wait-loops sans sleep passif

**Règle** : ne jamais `sleep` passivement pour attendre CI / merge / event externe.

## Pourquoi

- `sleep` bloque le main loop, gaspille du token (Claude reste éveillé sans rien faire).
- Le harness Claude Code peut bloquer les `sleep` longs (sécurité / éviter les boucles).
- Il existe toujours une primitive event-driven qui est plus rapide ET plus sobre.

## Pour attendre une CI GitHub

### Option A — déjà subscribed
```
subscribe_pr_activity(pull_number=NN)
```
Puis ne rien faire. Les événements arrivent en `<github-webhook-activity>` et réveillent la session. Continue avec autre chose en attendant.

### Option B — Monitor poll 1 min
Si pas subscribed (ou sub indispo), utilise `Monitor` avec une boucle until :

```bash
until gh pr checks NN --watch; do sleep 60; done
```

Le `Monitor` notifie à la fin, pas besoin de poll Claude-side.

### Option C — bloquant court (acceptable)
Si tu sais que la CI prend < 2 min et que tu veux merger juste après :
```bash
gh pr checks NN --watch && gh pr merge NN --squash
```
Une seule commande, pas de boucle Claude.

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
