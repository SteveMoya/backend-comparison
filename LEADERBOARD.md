# Runtime Bench — Leaderboard

Generado automáticamente desde los resultados en `leaderboard/results/`. No editar a mano.

Generado: 2026-12-21T11:42:44.663Z

## Escenario: load

| # | Adaptador | Runtime | Framework | RPS | p50 (ms) | p90 (ms) | p99 (ms) | No-2xx | Errores | Commit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Bun + Elysia | Bun 1.x | Elysia | 5,756 | 9 | 13 | 17 | 0 | 0 | `882ab08` |
| 2 | Go + Gin | Go 1.21 | Gin | 4,963 | 9 | 18 | 35 | 0 | 0 | `882ab08` |
| 3 | Astro + Bun | Bun 1.x | Astro | 2,959 | 19 | 25 | 31 | 0 | 0 | `882ab08` |
| 4 | Node.js + NestJS | Node.js 20 | NestJS | 2,814 | 20 | 23 | 32 | 0 | 0 | `882ab08` |
| 5 | Python + FastAPI | Python 3.11 | FastAPI | 678 | 78 | 118 | 166 | 0 | 0 | `882ab08` |

Entorno del resultado más reciente: Intel(R) Xeon(R) 6973P-C (4 núcleos), 16 GiB de RAM, Linux 7.0.0-1024-azure, Node v24.24.0.

## Cómo leer esto

- Un número solo es comparable contra otro obtenido en el mismo entorno y con el mismo escenario.
- La metodología y el contrato de adaptadores están en [docs/methodology.md](../docs/methodology.md) y [docs/adapter-contract.md](../docs/adapter-contract.md).
- Los resultados son por commit: no se mezclan corridas de commits distintos en la misma fila.
