# Runtime Bench — Leaderboard

Generado automáticamente desde los resultados en `leaderboard/results/`. No editar a mano.

Generado: 2026-12-07T14:59:06.061Z

## Escenario: load

| # | Adaptador | Runtime | Framework | RPS | p50 (ms) | p90 (ms) | p99 (ms) | No-2xx | Errores | Commit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Bun + Elysia | Bun 1.x | Elysia | 7,516 | 7 | 9 | 13 | 0 | 0 | `238a21c` |
| 2 | Go + Gin | Go 1.21 | Gin | 6,553 | 6 | 14 | 27 | 0 | 0 | `238a21c` |
| 3 | Astro + Bun | Bun 1.x | Astro | 5,061 | 11 | 15 | 19 | 0 | 0 | `238a21c` |
| 4 | Node.js + NestJS | Node.js 20 | NestJS | 2,023 | 28 | 32 | 45 | 0 | 0 | `238a21c` |
| 5 | Python + FastAPI | Python 3.11 | FastAPI | 566 | 94 | 141 | 199 | 0 | 0 | `238a21c` |

Entorno del resultado más reciente: AMD EPYC 7763 64-Core Processor (4 núcleos), 16 GiB de RAM, Linux 7.0.0-1020-azure, Node v24.22.3.

## Cómo leer esto

- Un número solo es comparable contra otro obtenido en el mismo entorno y con el mismo escenario.
- La metodología y el contrato de adaptadores están en [docs/methodology.md](../docs/methodology.md) y [docs/adapter-contract.md](../docs/adapter-contract.md).
- Los resultados son por commit: no se mezclan corridas de commits distintos en la misma fila.
