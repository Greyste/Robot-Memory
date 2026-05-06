# Pattern — Formats de lessons learned

Choisir UN format par projet et garder cohérent. Ne pas mélanger.

## Format A — numéroté (Phield)

Préféré pour projets matures avec >50 lessons et besoin de référencer (`cf. L062`).

```markdown
## L062 — Hover dark calibré sur ΔL* contre fond pas sur token aliasé
- **Date** : 2026-05-04
- **Contexte** : Sprint 35 dark mode, hover trop violent sur `.apo-card-secondary`
- **Erreur** : utilisé `hover:bg-pharos-300/50` (alpha modifier) qui compile en sélecteur séparé et override l'override dark mode
- **Correction** : remplacé par `hover:bg-pharos-700` (token plein, calibré sur ΔL* ~12 contre `bg-card-dark`)
- **Règle** : hover dark = token plein calibré sur ΔL* contre le fond, jamais alpha modifier
```

### Avantages
- Référence courte et stable (`cf. L062` lit comme un commentaire de code)
- Numérotation = ordre d'apparition (chronologique)
- Catégorisation possible par préfixe (L0XX = data, L1XX = sécu, etc.) — Phield n'a pas adopté mais transposable

### Inconvénients
- Verbeux pour des micro-leçons
- Incrémenter le numéro = lire le fichier (peu coûteux)

## Format B — daté inline (Calisthenia)

Préféré pour itération rapide, lessons fréquentes et courtes.

```markdown
[2026-05-05] | Erreur : password validation manquante côté frontend → user spam de comptes invalides | Règle : zod schema sur register/passwordChange, 10 chars min + lettre + chiffre (NIST 2024)
[2026-05-04] | Erreur : trigger Postgres BEFORE INSERT lit NEW.id null → fail silencieux | Règle : utiliser AFTER INSERT pour lire NEW.id, ou DEFAULT côté table
[2026-05-03] | Erreur : Vite cache obsolete sur deploy Cloudflare → user voit ancien JS | Règle : bump CACHE_NAME sw.js à chaque change service worker
```

### Avantages
- Densité élevée, lecture rapide (165 leçons en 165 lignes)
- Pas de numérotation à gérer
- Format inline en pipe = facile à grep

### Inconvénients
- Pas de référence courte (`cf. ?`) — on cite la date
- Moins structuré pour les leçons qui demandent un contexte long

## Quand choisir lequel

| Critère | Format A | Format B |
|---|---|---|
| Volume de lessons | <50 ou >50 stables | >50 et croissant rapide |
| Citation en code/docs | Fréquent | Rare |
| Longueur moyenne | > 5 lignes | 1 ligne |
| Catégorisation | Utile | Inutile |

## Champ commun à tout format

- **Erreur observée** (factuel)
- **Règle pour éviter** (actionnable, future-proof)

Si la règle se résume à "lire la doc" → ce n'est pas une lesson, skip.
