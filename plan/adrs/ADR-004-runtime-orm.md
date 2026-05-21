# ADR-004 — Stack runtime + ORM

**Statut** : Accepted
**Date** : 2026-06-15 (fin S1, post SPIKE-04)
**Auteur principal** : Dev 2
**Consulté** : DSI Architecte

## Contexte

Nous devons choisir le runtime API et l'ORM avec deux critères principaux :

1. **Performance** : tenir le SLO p95 ≤ 200 ms
2. **Productivité** : développement rapide, typage strict, maintenabilité

## Options examinées (SPIKE-04, 1 j)

Bench sur scénario représentatif (100 req/s pendant 5 min) :

| Stack | p50 (ms) | p95 (ms) | p99 (ms) | DX | Maintenance |
|---|---|---|---|---|---|
| Node 20 + Fastify + **Prisma** | 24 | 89 | 178 | ★★★★★ | ★★★★ |
| Node 20 + Fastify + Drizzle | 22 | 84 | 160 | ★★★★ | ★★★★ |
| Node 20 + Express + Sequelize | 38 | 145 | 280 | ★★★ | ★★★ |
| NestJS + TypeORM | 32 | 110 | 220 | ★★★★ | ★★★★ |

## Décision

**Node.js 20 LTS + TypeScript 5 + Fastify 4 + Prisma 5**.

**Pourquoi** :

- **Node + TypeScript** : équipe à l'aise, écosystème mature, async-first
  performant pour I/O-bound (cas typique d'une API B2B).
- **Fastify** : 30 % plus rapide qu'Express, validation Zod native via plugins,
  documentation OpenAPI auto-générée.
- **Prisma** : DX excellente (schéma déclaratif, autocomplétion, type safety),
  migrations gérées, compatibilité PostgreSQL.

**Pourquoi pas Drizzle** : un peu plus rapide mais écosystème encore jeune, moins
de retours communauté pour les patterns complexes.

**Pourquoi pas Express** : trop legacy, perf moindre, plus de boilerplate.

**Pourquoi pas NestJS** : très bien mais opinionated DI lourd, overkill pour notre
échelle (3 personnes, ~50 endpoints).

## Conséquences positives

- p95 attendu 89 ms (largement sous cible 200 ms) → marge confortable
- Type safety strict (Zod + Prisma) → moins de bugs runtime
- Documentation OpenAPI auto-générée (FR-071)
- Migrations Prisma intégrées au workflow Git
- Profiling et observabilité natifs via OpenTelemetry

## Conséquences négatives

- Prisma a un overhead générationnel par rapport à un SQL direct (à mesurer en
  charge réelle)
- Le client Prisma génère du code → rebuild nécessaire à chaque schéma update
- Connexion pooling Prisma à tuner pour les pics

## Mesures de mitigation

- Connection pooling Prisma sizing : start 10, max 30 (à tuner selon k6)
- Index DB explicites sur clés étrangères + colonnes filtrées
- Tests de charge k6 en S6 pour valider en conditions pic (KAN-44)
- Mesure continue p95 en Grafana

## Sources consultées

- Fastify documentation + benchmarks (EN)
- Prisma documentation (EN)
- TechEmpower Framework Benchmarks (EN)
- Node.js 20 LTS release notes (EN)
- "Node.js Design Patterns" — Mario Casciaro, Packt (EN)
- Drizzle documentation (EN) — pour comparaison

## Tickets Jira associés

- KAN-25 (CI/CD + Observabilité — pipeline configuré pour Node 20 + Prisma)
- KAN-23 (Data Model — schéma Prisma initial)
- KAN-32 (API Commandes — première implémentation Fastify + Prisma)
