Review critique des changements en cours, à la senior dev / sécu.

Cible : changements non encore mergés (diff branche vs `main`, ou diff staged + unstaged).

Grille :

### 1. Bugs / correctness
- Comportement aux edge cases (null, undefined, vide, négatif, très grand, concurrent)
- Erreurs silencieuses (catch sans rethrow / log)
- Race conditions, état partagé non synchronisé
- Off-by-one, logique inversée

### 2. Sécurité
- Secrets en dur dans le code / le diff
- Inputs non validés (XSS, SQL injection, path traversal, SSRF)
- Auth / authz (qui peut faire quoi, RLS si DB)
- Crypto faible (MD5, SHA-1, AES-ECB, predictable RNG)
- Cookies / tokens (httpOnly, Secure, SameSite, expiration)

### 3. Performance
- N+1 queries, boucles DB+HTTP (cf. L027 Phield)
- Pagination manquante, fetch all
- Re-render inutile (deps array, memoization)
- Bundle bloat (imports lourds non lazy)

### 4. Clean code
- Naming (variable / fonction / fichier)
- Fonctions trop longues (> 40 lignes = suspect)
- Duplication (DRY raisonnable, pas dogmatique)
- Commentaires "what" inutiles vs "why" légitimes
- Magic numbers / strings sans constante nommée

### 5. Tests
- Couverture des cas modifiés
- Tests qui testent l'implémentation (fragiles) vs le comportement
- Mocks excessifs (test devient inutile)

### 6. Conformité projet
- Conventional commits sur les commits
- Naming branches
- Lessons applicables ignorées (relire `tasks/lessons.md` pour les sujets touchés)
- Design system respecté (palette, fontSize floor, etc.)

Format de sortie : liste numérotée par sévérité (🔴 bloquant / 🟠 à corriger / 🟡 nice-to-have), avec fichier:ligne et reco concrète.

Ne pas modifier le code sauf demande explicite — ce slash est un audit, pas un fix.
