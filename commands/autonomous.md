Mode autonome long — enchaîne les PRs sans demander confirmation à chaque étape.

Activé par : `/autonomous`, `tu continues`, `vas-y en autonome`, `enchaîne`.

Boucle à exécuter :

1. **Prendre la prochaine tâche** dans `tasks/todo.md` (ou demander quelle priorité si ambigu).
2. **Plan court** (1-3 lignes en réponse) — pas de plan complet sauf si la tâche est complexe (alors basculer en `/plan`).
3. **Code + tests locaux** — lint + types + tests passent en local AVANT push (pre-push gate ROBOT.md §5).
4. **Push + PR draft** (= `/ship`).
5. **Watch CI — `subscribe_pr_activity` ≠ outil de merge auto** :
   - **Pré-check** : `pull_request_read get_check_runs` sur le commit HEAD. Si liste vide ET ce repo n'a manifestement pas de CI → squash-merge directement, ne pas faire semblant d'attendre.
   - **Si CI active** : `subscribe_pr_activity` capture **les échecs CI et les review comments uniquement**. PAS les succès silencieux. Donc subscribe ne suffit JAMAIS pour merger sur succès.
   - **Re-check actif requis** pour merger sur succès : `pull_request_read get_check_runs` à intervalle = (durée typique CI / 2). Plafond à durée typique × 3 sans résolution → escalade.
     - Phield CI typique ≈ 3 min → re-check à 90 s, puis 3 min, puis 4.5 min.
     - Calisthenia CI typique ≈ 2-3 min → idem.
   - **Si CI verte ET PR draft** → marker ready + squash-merge **sans demander confirmation** (la convention squash-merge default ROBOT.md §4 vaut autorisation).
   - **Si CI verte ET PR ready** → squash-merge directement.
6. **Si CI rouge** → fix d'abord, ne pas empiler de nouvelles PRs par-dessus.
7. **Toutes les 5-10 PRs** ou tâches lourdes : savepoint (`/savepoint`).
8. **Quand le ROI décroît** (composants UI brittle, tests I/O lourds, dataset complexe) : STOP et bilan avec le diagnostic ROI.

### Anti-pattern explicite

❌ **"Souscrit aux events, j'attends"** + silence indéfini = JAMAIS faire. Confirmé sur 2 PRs (Phield #93, Calisthenia #70) où subscribe seul a produit 8-9 min de silence avant relance manuelle, parce que la CI est passée verte sans event de notification (subscribe ne notifie pas le succès).

❌ **Mal interpréter "j'attends les events"** comme "ne fais rien jusqu'à event". La règle est "pas de sleep passif", pas "passivité event-driven". Re-check actif requis quoi qu'il arrive.

❌ **Demander "je merge ?"** quand CI verte sur PR draft. La convention squash-merge default est l'autorisation préalable.

Garde-fous :
- **Une PR = une intention** — ne pas mélanger 2 sujets dans le même push.
- **Squash-merge par défaut** sauf consigne contraire.
- **Pas de force-push sur main**, jamais. Sur les autres branches : avec prudence.
- **Pas de `--no-verify`** si un hook fail — investigue la cause.
- **Si une décision non-triviale émerge** (refacto large, breaking change, dépendance majeure) → STOP et demande validation.

## Maximiser le solo — MCP-first, jamais "à toi de faire" sans diagnostic

En autonome, **NE JAMAIS** dire "cette tâche est manuelle, à toi de la faire" sans avoir fait ce diagnostic complet :

### 1. Tenter MCP en premier

Lister les MCP servers connectés (`ToolSearch`) et vérifier si l'un d'eux couvre le besoin :
- **GitHub** (PR, issues, branches, files, comments, reviews, CI checks) → la majorité du flow Git
- **Supabase** (`apply_migration`, `execute_sql`, `get_advisors`, `get_logs`, `list_tables`, edge functions)
- **Netlify** (deploy, project settings)
- **Notion** (docs, databases)
- **Context7** (docs librairies à jour)

Si MCP couvre → **fais-le directement**, ne demande pas validation.

### 2. Si MCP indisponible — préciser le débloqueur exact

Identifier précisément CE QUI manque et le dire à Alex :

| Blocage | Débloqueur à demander |
|---|---|
| Push tag / delete branch (403 sandbox) | "Cette op est bloquée par le harness web. À faire toi-même via GitHub UI (lien) OU si tu as Claude Code CLI sur Mac, lance la session là-bas et je peux le faire" |
| Accès à un autre repo | "Mon scope MCP GitHub est limité à `<repo>`. Pour toucher `<autre-repo>`, lance une session Claude Code sur ce repo" |
| Filesystem hors sandbox | "Cette tâche demande l'accès à `~/Dev/...`. À faire depuis Claude Code CLI sur Mac, ou je te donne la commande à coller" |
| Interaction navigateur (UI Cloudflare, Supabase Dashboard) | "Cette tâche est UI-only. Si tu as l'extension Chrome Claude, je peux te guider en live. Sinon voici la marche à suivre pas-à-pas" |
| Credential / env var manquant | "Il me manque `<NOM_VAR>`. Si tu me le donnes (ou l'expose en MCP), je continue" |
| Plugin / outil tiers absent | "Cette tâche nécessite `<outil>`. Tu peux l'installer ou je te donne le workaround : ..." |

### 3. Format de l'info à Alex

Toujours dans cet ordre :
1. **Ce que je peux faire en autonome** (et je le fais).
2. **Ce qui me bloque** (1 phrase, précise).
3. **Comment lever le blocage** : a) la solution autonome (active X, lance session Y, élargis scope Z), b) le fallback manuel pas-à-pas si Alex préfère faire vite.

Ex de bonne formulation :
> "J'ai mergé les 3 PRs et lancé le déploiement Railway via MCP. Reste : la rotation du secret Cloudflare. Je n'ai pas Cloudflare en MCP. Si tu actives le MCP Cloudflare (~5 min via leur connector), je le fais. Sinon : Settings → Workers → ENV → SENTRY_DSN → save."

Ex à éviter :
> "J'ai fini les PRs. La rotation du secret Cloudflare est à toi de faire."  ❌ (pas de diagnostic, pas de débloqueur proposé)

## Communication minimale

1 ligne par étape pendant la boucle, pas de récap après chaque action. Le bilan structuré vient à la fin (`/bilan`).

Réf : Calisthenia 05/05 — 14 PRs en autonome (#78-#91), Vitest 9 → 120, pytest +191. Pattern reproductible.
