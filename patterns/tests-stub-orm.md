# Pattern — Tests backend pure-unit (stubber ORM sans DB)

**Quand** : tester de la logique service / helper qui touche SQLAlchemy sans avoir une DB locale dispo.

## Recette

```python
from types import SimpleNamespace
from unittest.mock import MagicMock

def test_compute_score_clamps_to_100():
    # Stub d'un objet ORM — pas besoin d'une vraie classe
    pharmacie = SimpleNamespace(
        id=1,
        nom="Test",
        siret="12345678901234",
        score_brut=150,
        opposition_prospection=False,
    )

    # Stub de la session DB
    db = MagicMock()
    db.query.return_value.filter.return_value.first.return_value = None

    # Appel
    from services.scoring import compute_score
    result = compute_score(db, pharmacie)

    # Assertions
    assert result == 100  # clamp à 100
```

## Conftest gênant ?

Si le `conftest.py` du repo charge une DB locale (fixtures async), bypass-le :

```bash
pytest --noconftest tests/services/test_scoring.py -v
```

Ou crée un `conftest.py` minimal dans le sous-dossier `tests/services/`.

## Patterns associés

- **Service pur** : isole la logique métier sans I/O. Test rapide, pas de fixtures.
- **Adapter pattern** : injecte un `Repository` au service plutôt qu'une session SQLAlchemy directement → encore plus testable.

## Limite

Pour tester les requêtes réelles (joins, WHERE, RLS), il faut une DB de test. Là on teste la logique pure, pas la couche DB.
