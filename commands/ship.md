Commit + push + ouvre PR pour les changements en cours.

Étapes :
1. Vérifie `git status` et `git diff`. Si rien à committer, dis-le et stop.
2. Si la branche est `main` / `master`, refuse — demande de créer une feat/fix branche.
3. Stage les fichiers modifiés (jamais `git add -A` — sélectionne explicitement).
4. Génère un message conventional commit (`feat:` / `fix:` / `chore:` / `docs:` / `refactor:` / `test:` / `perf:` / `ci:`) court (≤ 72 chars) basé sur le diff.
5. Commit. Si hook fail, fix la cause et fais un NOUVEAU commit (jamais `--amend` après hook fail).
6. Push avec `-u origin <branche>` si première fois sur la branche, sinon push simple.
7. Ouvre une PR draft avec :
   - Titre = sujet du commit (ou résumé si plusieurs commits)
   - Body avec section `## Summary` (1-3 bullets) + `## Test plan` (checklist)
8. Retourne l'URL de la PR.

Si la branche mélange visiblement deux intentions (cf. ROBOT.md §4 "One PR = one intent"), arrête-toi et propose un split avant push.
