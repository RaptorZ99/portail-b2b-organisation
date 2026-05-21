# Architecture cible

Les choix d'architecture sont documentés ici pour la cohérence du dossier
(estimations, risques, plan qualité). Ils sont fondés sur les standards du marché
et les contraintes DSI imposées.

## Vue C4 — Niveau Context

```
            ┌─────────────────────────────────────────┐
            │       Partenaires B2B (1 200)           │
            └────────────────┬────────────────────────┘
                             │ HTTPS
                             ▼
            ┌─────────────────────────────────────────┐
            │  PORTAIL B2B (notre projet)             │
            │  ────────────────────────               │
            │  Front (Next.js) ─ API (Fastify) ─ DB   │
            └────────┬──────────┬──────────┬──────────┘
                     │          │          │
                     │ OIDC     │ Webhook  │ SMTP
                     ▼          ▼          ▼
              ┌──────────┐  ┌──────┐  ┌─────────┐
              │ IdP      │  │ ERP  │  │ Email   │
              │ Corporate│  │      │  │ Provider│
              │(Keycloak)│  │      │  │         │
              └──────────┘  └──────┘  └─────────┘
                                │
                                │ API REST
                                ▼
                            ┌──────┐
                            │ CRM  │
                            └──────┘
```

## Vue C4 — Niveau Container

| Container | Tech | Responsabilité |
|---|---|---|
| **Front partenaire** | Next.js 14 + React 18 + Tailwind CSS | UI partenaire, App Router, SSR, accessibilité |
| **API B2B** | Node.js 20 + TypeScript + Fastify | API REST versionnée, OIDC RP, RBAC, business logic |
| **PostgreSQL 15** | Cloud managed | Stockage relationnel (Partners, Users, Orders, Invoices…) |
| **Redis** | Cloud managed | Cache, sessions, queue jobs (BullMQ) |
| **S3-compatible** | Cloud DSI | PDFs facturation, pièces jointes support |
| **Keycloak** | corporate | IdP — Authorization Code Flow + PKCE |
| **Email provider** | SaaS (à valider) | Notifications email (provider à sélectionner S5) |

## Stack technique (justifiée par ADRs)

| Couche | Choix | ADR |
|---|---|---|
| Front | **Next.js 14 + React 18 + Tailwind** | choix par défaut équipe + écosystème + SSR + accessibilité native |
| API | **Node.js 20 + TypeScript + Fastify** | ADR-004 |
| ORM | **Prisma** | ADR-004 |
| Auth | **OIDC via Keycloak (PKCE)** | ADR-001 |
| PDF | **Puppeteer (HTML→PDF)** | ADR-002 |
| Intégration SI | **Webhooks (ERP) + Pull périodique (CRM)** | ADR-003 |
| i18n | **next-i18next + ICU** | ADR-005 |

## Sécurité by design

- **Headers de sécurité** : HSTS, CSP strict, X-Frame-Options DENY,
  X-Content-Type-Options nosniff, Referrer-Policy strict-origin-when-cross-origin.
- **Authentification** : OIDC Authorization Code Flow + PKCE (FR-001) ; refresh
  token rotation ; expiration 8 h.
- **Autorisation** : RBAC 4 rôles (FR-041) appliqué via middleware Fastify.
- **Validation** : Zod sur toutes les entrées API.
- **Audit log** : opérations sensibles tracées (FR-008).
- **Pas de secrets dans le code** : Vault / Sealed Secrets.
- **CI sécurité** : SAST (Semgrep) + SCA (Snyk / Trivy) + DAST (OWASP ZAP) en CI.
- **SBOM** : CycloneDX généré à chaque release.

## Observabilité

- **Logs** : pino → Loki (structurés JSON, request-id, trace-id).
- **Métriques** : OpenTelemetry → Prometheus → Grafana.
- **Traces** : OpenTelemetry → Tempo.
- **Alerting** : Alertmanager → PagerDuty / Slack.
- **Dashboards** : latence p50/p95/p99, taux d'erreur, throughput, queue size,
  défauts ouverts, accessibilité.

## API design

- **REST versionnée** `/api/v1` (FR-070).
- **OpenAPI 3.x** publié et auto-généré (FR-071).
- **Pagination** par curseur opaque (FR-074).
- **Erreurs** RFC 7807 "Problem Details" (FR-075).
- **Idempotence** sur opérations financières (FR-031).
- **Versionning** : v1.x rétrocompatible ; major bump pour breaking change.

## Données

- **Sessions** : stockées dans Redis (key TTL 8 h).
- **PDFs facturation** : cachés dans S3 avec signed URLs (1 h TTL).
- **Pièces jointes support** : S3 + ClamAV scan async.
- **Backup DB** : snapshots managés DSI, RTO 4 h, RPO 1 h.

## Choix structurels

### Monorepo

Backend + Frontend + Infra dans un seul repo Git. Choix retenu pour : simplifier
CI/CD (un seul pipeline), partager les types TypeScript front/back, déploiements
coordonnés sur les jalons. Trade-off accepté : couplage de versionnement, mais
acceptable à l'échelle 3 personnes.

### Adapter pattern pour PSP

Le paiement v1 utilise un **stub** mais expose la même interface que ce qui sera
implémenté en v1.1 avec Stripe Connect ou Adyen. Cf. KAN-36 et ADR future (S5).

### Event sourcing partiel pour le KPI sponsor

Sur l'Epic E3 (Commandes & Support), nous appliquons un event sourcing partiel pour
mesurer précisément le délai création → réponse (KPI O-01). Cf.
`spec/10-modele-de-donnees.md`.

## Diagrammes à fournir

Pour le livrable final et les annexes documentaires :

- C4 Context (1 schéma) — *placeholder image existant*
- C4 Container (1 schéma) — *placeholder image existant*
- Séquence "Login OIDC + RBAC check" (1 schéma) — *placeholder image existant*
- Séquence "Génération PDF facture" (1 schéma) — *placeholder image existant*
- Séquence "Paiement idempotent" (1 schéma) — *placeholder image existant*

Ces diagrammes sont à compléter dans `livrable/images/` au format SVG/PNG haute
résolution. Le rapport final référence chaque placeholder par son numéro.
