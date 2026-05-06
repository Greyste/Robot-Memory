# Sub-agents — `<projet>/.claude/agents/`

Sub-agents = instances Claude dédiées à une mission cadrée, invoquées explicitement. Évite de polluer le contexte principal et permet du parallélisme.

## Quand créer un sub-agent

- **Audit transverse** (UI dark mode, sécu, perf) — 5 min vs. 1 h manuel.
- **Domaine métier riche** — un référent qui lit `knowledge/` + DB read-only (ex : `fitness-coach` Calisthenia).
- **Tâches répétitives spécialisées** — review de PR, migration de codemod.

## Quand NE PAS

- UI / refacto / lookup simple — coût > bénéfice.
- Tâche qui demande 1-2 fichiers seulement → fais-le toi-même dans la conversation principale.

## Format d'un sub-agent

```markdown
---
name: <agent-name>
description: <quand l'invoquer, en 1-2 phrases — Claude principal s'appuie là-dessus pour décider>
tools: [Read, Grep, Glob, ...]   # optionnel, restreint le toolkit
model: sonnet                     # optionnel, sinon hérite
---

# <Agent name>

## Mission
<ce que fait cet agent>

## Source de vérité
<fichiers / DB / docs à lire>

## Règles
- <règle 1>
- <règle 2>
```

## Exemples observés

- **`fitness-coach`** (Calisthenia) — référent design-time pour la méthodologie. Lit `knowledge/` (5 familles + 2 méthodologies + monetization tiers + sources) + DB read-only.
- **Sub-agent audit UI** (Phield, ad-hoc) — rapport sur le dark mode hover en 5 min.
