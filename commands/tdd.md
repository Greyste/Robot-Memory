Workflow TDD — tests d'abord pour logique critique.

Étapes :

1. **Spec** — clarifier le comportement attendu :
   - Cas nominal (1-3 inputs typiques → outputs attendus)
   - Edge cases (vides, limites, invalides, racing conditions)
   - Si la logique est dupliquée Python ↔ SQL ou frontend ↔ backend : prévoir un test de parité explicite.
2. **Tests d'abord** — écris les tests, vérifie qu'ils sont **rouges** (`it.todo` n'est pas du TDD).
3. **Commit `test:`** — `test(<scope>): add tests for <comportement>`. Optionnel mais recommandé pour avoir l'historique.
4. **Implémentation** — code minimal pour passer les tests. Pas de feature creep.
5. **Itération** — si tests rouges, fix. Si refacto utile, fais-le maintenant que les tests existent (filet de sécurité).
6. **Commit final** — `feat:` ou `fix:` selon le cas.

Patterns de test à connaître (cf. ROBOT.md §5) :
- **Backend pure-unit** : `SimpleNamespace` pour stub ORM, `MagicMock` pour DB session, `--noconftest` si conftest exige une DB locale absente.
- **Frontend api/client** : `vi.mock("./client")` + assertions URL/payload/params.
- **Interceptor refresh-on-401** : override `api.defaults.adapter` avec mock qui passe `config` original dans l'erreur (sinon `_retry` perdu, boucle infinie).

Anti-pattern : tests "logique async" (timing react-query, setQueryData) — si 2 échecs consécutifs, abandonne et délègue à Playwright e2e.
