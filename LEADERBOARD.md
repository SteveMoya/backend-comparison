# Runtime Bench — Leaderboard

Generado automáticamente desde los resultados en `leaderboard/results/`. No editar a mano.

Generado: 2026-11-30T15:08:13.047Z

## Escenario: load

| # | Adaptador | Runtime | Framework | RPS | p50 (ms) | p90 (ms) | p99 (ms) | No-2xx | Errores | Commit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Go + Gin | Go 1.21 | Gin | 6,677 | 6 | 14 | 26 | 0 | 0 | `ebaf5f4` |
| 2 | Bun + Elysia | Bun 1.x | Elysia | 5,582 | 9 | 13 | 17 | 0 | 0 | `ebaf5f4` |
| 3 | Astro + Bun | Bun 1.x | Astro | 4,836 | 12 | 15 | 18 | 0 | 0 | `ebaf5f4` |
| 4 | Node.js + NestJS | Node.js 20 | NestJS | 2,367 | 24 | 27 | 38 | 0 | 0 | `ebaf5f4` |
| 5 | Python + FastAPI | Python 3.11 | FastAPI | 662 | 81 | 120 | 166 | 0 | 0 | `ebaf5f4` |

Entorno del resultado más reciente: INTEL(R) XEON(R) PLATINUM 8573C (4 núcleos), 16 GiB de RAM, Linux 7.0.0-1020-azure, Node v24.22.3.

## Cómo leer esto

- Un número solo es comparable contra otro obtenido en el mismo entorno y con el mismo escenario.
- La metodología y el contrato de adaptadores están en [docs/methodology.md](../docs/methodology.md) y [docs/adapter-contract.md](../docs/adapter-contract.md).
- Los resultados son por commit: no se mezclan corridas de commits distintos en la misma fila.
