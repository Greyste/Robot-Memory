Explique-moi un fichier, une fonction, ou un coin de code comme à quelqu'un qui découvre la codebase.

Cible : argument du slash (`/explain path/to/file.ts` ou `/explain useAuth`), sinon le fichier ouvert / le dernier touché.

Format attendu :

### Rôle en 1 phrase
Ce que fait ce fichier / cette fonction dans la vie du projet.

### Comment ça s'imbrique
- Qui l'appelle (callers principaux)
- Ce que ça appelle (deps clés)
- Schéma DB / API touchés si pertinent

### Logique en plain french
Étape par étape, en évitant le pseudo-code redondant. Pointer les invariants implicites.

### Pièges / pourquoi c'est écrit comme ça
- Décisions historiques visibles dans `git log` ou `tasks/lessons.md`
- Pattern non-obvious (ex: client_uid pour idempotence offline, refresh httpOnly, etc.)
- Anti-patterns à NE PAS introduire ici (cf. lessons projet)

### Ce que je modifierais en premier si je devais évoluer
2-3 idées de refacto / amélioration (pas de fix, juste suggérer).

Ton : clair, didactique mais pas condescendant. C'est Alex (junior fullstack en apprentissage), il veut comprendre le "pourquoi" pas juste le "quoi".
