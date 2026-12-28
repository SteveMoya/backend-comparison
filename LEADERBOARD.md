# Runtime Bench — Leaderboard

Generado automáticamente desde los resultados en `leaderboard/results/`. No editar a mano.

Generado: 2026-12-28T12:58:04.929Z

## Escenario: load

| # | Adaptador | Runtime | Framework | RPS | p50 (ms) | p90 (ms) | p99 (ms) | No-2xx | Errores | Commit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Bun + Elysia | Bun 1.x | Elysia | 14,671 | 3 | 5 | 7 | 0 | 0 | `f99be66` |
| 2 | Go + Gin | Go 1.21 | Gin | 6,613 | 6 | 14 | 26 | 0 | 0 | `f99be66` |
| 3 | Astro + Bun | Bun 1.x | Astro | 3,966 | 15 | 18 | 22 | 0 | 0 | `f99be66` |
| 4 | Node.js + NestJS | Node.js 20 | NestJS | 2,821 | 20 | 23 | 32 | 0 | 0 | `f99be66` |
| 5 | Python + FastAPI | Python 3.11 | FastAPI | 886 | 60 | 90 | 128 | 0 | 0 | `f99be66` |

Entorno del resultado más reciente: AMD EPYC 9V74 80-Core Processor (4 núcleos), 16 GiB de RAM, Linux 7.0.0-1024-azure, Node v24.24.0.

## Cómo leer esto

- Un número solo es comparable contra otro obtenido en el mismo entorno y con el mismo escenario.
- La metodología y el contrato de adaptadores están en [docs/methodology.md](../docs/methodology.md) y [docs/adapter-contract.md](../docs/adapter-contract.md).
- Los resultados son por commit: no se mezclan corridas de commits distintos en la misma fila.
