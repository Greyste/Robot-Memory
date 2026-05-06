# Skills — `<projet>/.claude/skills/`

Skills lazy-loadés : doc volumineuse chargée à la demande, pas en début de session. Permet de garder `ROBOT.md` slim ≤ 200 lignes.

## Quand créer un skill

- La doc dépasse ~150 lignes ou contient des références qu'on ne consulte qu'occasionnellement.
- Le sujet est circonscrit (une couche, un domaine, un sous-système).
- Le contenu serait dupliqué sinon dans plusieurs CLAUDE.md / sessions.

## Convention de nommage

`<projet>-<sujet>.md` — ex :

- `<projet>-structure.md` — arborescence + conventions de placement
- `<projet>-db.md` — tables, RPCs, triggers, RLS, migrations
- `<projet>-sprints.md` — historique sprints + features
- Skills techniques transverses : `backend-python.md`, `frontend-react.md`, `design-system.md`, `deployment.md`, `data-sources.md`, `auth-architecture.md`

## Format d'un skill

```markdown
# <Sujet>

> À charger quand : <déclencheur clair>

## <Section 1>
...

## <Section 2>
...
```

Mention "À charger quand" en haut = aide Claude à savoir s'il doit le pull dans le contexte courant.

## Bénéfice mesuré (Phield)

Découper un mega-CLAUDE.md en 7 skills ≈ -65 % de tokens d'amorce de session.
