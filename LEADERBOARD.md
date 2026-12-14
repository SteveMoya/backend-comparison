# Runtime Bench — Leaderboard

Generado automáticamente desde los resultados en `leaderboard/results/`. No editar a mano.

Generado: 2026-12-14T20:40:08.573Z

## Escenario: load

| # | Adaptador | Runtime | Framework | RPS | p50 (ms) | p90 (ms) | p99 (ms) | No-2xx | Errores | Commit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Bun + Elysia | Bun 1.x | Elysia | 11,816 | 4 | 6 | 9 | 0 | 0 | `637aad2` |
| 2 | Go + Gin | Go 1.21 | Gin | 7,744 | 5 | 12 | 24 | 0 | 0 | `637aad2` |
| 3 | Astro + Bun | Bun 1.x | Astro | 3,756 | 15 | 19 | 23 | 0 | 0 | `637aad2` |
| 4 | Node.js + NestJS | Node.js 20 | NestJS | 1,954 | 29 | 33 | 45 | 0 | 0 | `637aad2` |
| 5 | Python + FastAPI | Python 3.11 | FastAPI | 692 | 77 | 115 | 158 | 0 | 0 | `637aad2` |

Entorno del resultado más reciente: AMD EPYC 7763 64-Core Processor (4 núcleos), 16 GiB de RAM, Linux 7.0.0-1020-azure, Node v24.22.3.

## Cómo leer esto

- Un número solo es comparable contra otro obtenido en el mismo entorno y con el mismo escenario.
- La metodología y el contrato de adaptadores están en [docs/methodology.md](../docs/methodology.md) y [docs/adapter-contract.md](../docs/adapter-contract.md).
- Los resultados son por commit: no se mezclan corridas de commits distintos en la misma fila.
