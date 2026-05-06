# Pattern — Tester un interceptor refresh-on-401 sans boucle infinie

**Le piège** : si tu mockes axios via `vi.mock` ou un adapter custom et que ton mock ne renvoie pas le `config` original dans l'erreur, le flag `_retry` posé par l'interceptor est perdu → l'interceptor relance, échoue, relance, échoue → boucle infinie ou stack overflow.

## La règle

**Le mock d'erreur doit toujours embarquer le `config` original** (avec ses headers + flags) :

```ts
const adapter = vi.fn(async (config) => {
  if (config.url === "/protected" && !config.headers["X-Retried"]) {
    // Premier appel → 401
    const error: any = new Error("Unauthorized");
    error.response = { status: 401, data: {} };
    error.config = config; // ← CRUCIAL : on passe le config original
    throw error;
  }
  if (config.url === "/auth/refresh") {
    return { data: { access_token: "new-token" }, status: 200, headers: {}, config };
  }
  // Retry après refresh → succès
  return { data: { ok: true }, status: 200, headers: {}, config };
});

api.defaults.adapter = adapter;
```

## Test complet

```ts
import { describe, it, expect, vi, beforeEach } from "vitest";
import api from "./client";

describe("api/client interceptor refresh-on-401", () => {
  beforeEach(() => {
    api.defaults.headers.common.Authorization = "Bearer expired";
  });

  it("refreshes token on 401 then retries the original request", async () => {
    const calls: string[] = [];
    api.defaults.adapter = vi.fn(async (config) => {
      calls.push(config.url!);
      if (config.url === "/protected" && !(config as any)._retry) {
        const err: any = new Error("401");
        err.response = { status: 401 };
        err.config = config;
        throw err;
      }
      if (config.url === "/auth/refresh") {
        return { data: { access_token: "new" }, status: 200, headers: {}, config };
      }
      return { data: { ok: true }, status: 200, headers: {}, config };
    });

    const r = await api.get("/protected");
    expect(r.data).toEqual({ ok: true });
    expect(calls).toEqual(["/protected", "/auth/refresh", "/protected"]);
  });

  it("redirects to login if refresh itself fails", async () => {
    api.defaults.adapter = vi.fn(async (config) => {
      const err: any = new Error("fail");
      err.response = { status: 401 };
      err.config = config;
      throw err;
    });

    await expect(api.get("/protected")).rejects.toThrow();
    // Assert side-effect : window.location, event emit, etc. selon l'impl
  });
});
```

## Garde-fou côté implémentation

Toujours poser le flag `_retry` AVANT de relancer la requête, pour casser la boucle si le refresh échoue lui aussi :

```ts
api.interceptors.response.use(
  (r) => r,
  async (error) => {
    const cfg = error.config;
    if (error.response?.status === 401 && !cfg._retry) {
      cfg._retry = true;
      try {
        const { data } = await api.post("/auth/refresh");
        cfg.headers.Authorization = `Bearer ${data.access_token}`;
        return api(cfg);
      } catch {
        // refresh failed → redirect login
        window.location.href = "/login";
        return Promise.reject(error);
      }
    }
    return Promise.reject(error);
  },
);
```
