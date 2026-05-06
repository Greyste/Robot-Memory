# Pattern — Tests frontend api/client (mock axios singleton)

**Quand** : tester un module qui consomme l'instance axios singleton (`api/client.ts`) sans toucher au réseau.

## Recette

```ts
// tests/api/pharmacies.test.ts
import { describe, it, expect, vi, beforeEach } from "vitest";

vi.mock("./client", () => ({
  default: {
    get: vi.fn(),
    post: vi.fn(),
    put: vi.fn(),
    delete: vi.fn(),
  },
}));

import api from "./client";
import { fetchPharmacies, createPharmacie } from "./pharmacies";

describe("api/pharmacies", () => {
  beforeEach(() => vi.clearAllMocks());

  it("fetchPharmacies hits GET /pharmacies with filters", async () => {
    (api.get as any).mockResolvedValue({ data: { results: [], total: 0 } });

    await fetchPharmacies({ dept: "75", limit: 50 });

    expect(api.get).toHaveBeenCalledWith("/pharmacies", {
      params: { dept: "75", limit: 50 },
    });
  });

  it("createPharmacie POSTs the payload", async () => {
    (api.post as any).mockResolvedValue({ data: { id: 42 } });

    const result = await createPharmacie({ siret: "12345678901234" });

    expect(api.post).toHaveBeenCalledWith("/pharmacies", {
      siret: "12345678901234",
    });
    expect(result.id).toBe(42);
  });
});
```

## Avantages

- Pas besoin de MSW pour les tests unitaires de modules API.
- Test découplé du transport — on teste la forme de l'appel, pas le réseau.
- Rapide (pas de boot serveur, pas d'interception HTTP).

## Quand préférer MSW

Pour les tests d'intégration de composants qui font des appels réseau via React Query : MSW est meilleur (tu testes la chaîne entière).

Pour les tests unitaires de fonctions API : `vi.mock` du client suffit.
