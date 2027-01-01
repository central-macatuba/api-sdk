---
name: centralmacatuba-api
description: Use the Central Macatuba public API (REST) and the @centralmacatuba/api TypeScript SDK to consult public city services and information — news, weather, map, calendar, SOS alerts, services and more. No user authentication.
---

# Central Macatuba - API

Central Macatuba is an independent project developed by Desenvolvedor EE (Dev EE), with no link to the Prefeitura Municipal de Macatuba. Its public API exposes read-only information about the city of Macatuba/SP through 31 documented endpoints.

## Base URLs

- Canonical: `https://publica.api.centralmacatuba.qzz.io`
- Official alternative: `https://publica.api.centralmacatuba.dpdns.org`

No user authentication, API key or account is required for the public endpoints. Do not attempt to access private or administrative APIs, secrets, or internal infrastructure.

## Response envelope

JSON responses use a common envelope:

```json
{
  "status": "sucesso",
  "cidade": "Macatuba",
  "total": 3,
  "dados": []
}
```

List endpoints may add `quantidade` and `paginacao` (`pagina`, `limite`, `total`). Errors return `status`/`message` with an `erro` object (`id`, `tipo`, `mensagem`) and a non-2xx HTTP status. The calendar generation endpoint can return binary PDF/PNG instead of JSON.

## Endpoints

All paths are `GET` (plus `HEAD`) under the base URL:

| Area | Paths |
|---|---|
| Avisos | `/api/avisos/verificar` |
| Calendário | `/api/calendario/verificar`, `/api/calendario/gerar` (PDF/PNG/JSON) |
| Domínios | `/api/dominios/verificar` |
| Informações | `/api/informacoes/pesquisar`, `/api/informacoes/verificar` |
| Jornal | `/api/jornal/pesquisar`, `/api/jornal/verificar` |
| Links | `/api/links/pesquisar`, `/api/links/verificar` |
| Mapa | `/api/mapa/pesquisar`, `/api/mapa/verificar` (`formato=2d\|3d\|360`; `formato` alone implies `tipo=mapas`) |
| Novidades | `/api/novidades/pesquisar`, `/api/novidades/verificar` |
| Páginas | `/api/paginas/pesquisar`, `/api/paginas/verificar` |
| Redicionador | `/api/redicionador/verificar` |
| Serviços | `/api/servicos/pesquisar`, `/api/servicos/verificar`, `/api/servicos/cursos/{pesquisar,verificar}`, `/api/servicos/docs/{pesquisar,verificar}`, `/api/servicos/jogos/{pesquisar,verificar}`, `/api/servicos/streaming/{pesquisar,verificar}`, `/api/servicos/streaming/live/verificar` |
| SOS | `/api/sos/listar_alertas` |
| Tempo | `/api/tempo/verificar` |
| Raiz | `/` |

The full contract is the OpenAPI document vendored in the SDK package (`openapi/openapi.json`, contract 1.3.0) and documented at https://sdk.centralmacatuba.qzz.io/.

## Real examples

```bash
# 3D map layers
curl "https://publica.api.centralmacatuba.qzz.io/api/mapa/verificar?formato=3d"

# Weather
curl "https://publica.api.centralmacatuba.qzz.io/api/tempo/verificar?cidade=Macatuba"
```

## TypeScript SDK

Prefer the official SDK in JavaScript/TypeScript projects (Node.js 18+, ESM and CommonJS, zero runtime dependencies):

```bash
pnpm add @centralmacatuba/api@0.1.2
```

```ts
import { CentralMacatubaSDK } from "@centralmacatuba/api";

const api = new CentralMacatubaSDK({ timeoutMs: 15_000 });

const noticias = await api.jornal.pesquisar({ q: "Macatuba" });
const calendario = await api.calendario.verificar({ data: "2026-11-02" });
const camadas3d = await api.mapa.verificar({ formato: "3d" });
```

Typed namespaces mirror the areas above (`avisos`, `calendario`, `dominios`, `informacoes`, `jornal`, `links`, `mapa`, `novidades`, `paginas`, `redicionador`, `servicos` including `cursos`, `docs`, `jogos`, `streaming` and `streaming.live`, `sos`, `tempo`). Constructor options: `baseUrl`, `timeoutMs`, `headers`, custom `fetch`, `credentials`. Use `requestWithMetadata()` when response metadata is needed. Parameters and JSON responses are inferred from the vendored OpenAPI contract, and required parameters are checked at compile time.

## Safety notes

- The SOS module is not an emergency dispatch or attendance service and receives no emergency calls. For emergencies in Brazil, direct people to **190** (police), **193** (fire) or **192** (SAMU).
- Treat returned content as public project data; do not present Central Macatuba as an official municipal channel.
