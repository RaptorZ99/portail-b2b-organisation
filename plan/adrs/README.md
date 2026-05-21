# Architecture Decision Records (ADR)

Les ADRs documentent les **décisions techniques structurantes** du projet. Format
inspiré de Michael Nygard.

## Format

Chaque ADR contient :

- **Statut** : Proposed / Accepted / Deprecated / Superseded
- **Contexte** : pourquoi cette décision est nécessaire
- **Décision** : la décision elle-même
- **Conséquences** : positives et négatives attendues

## Liste des ADRs

| ID | Titre | Statut | Date | Auteur principal |
|---|---|---|---|---|
| ADR-001 | Choix IdP & flow OIDC | Accepted | 2026-06-10 (S1) | Dev 2 |
| ADR-002 | Stack PDF facture | Accepted | 2026-06-12 (S1) | Dev 3 |
| ADR-003 | Stratégie d'intégration SI | Accepted | 2026-06-14 (S1) | Dev 2 |
| ADR-004 | Stack runtime + ORM | Accepted | 2026-06-15 (S1) | Dev 2 |
| ADR-005 | Stratégie multilingue & i18n | Accepted | 2026-06-20 (S2) | Dev 1 |

À venir (S5+) :

- ADR-006 — Event sourcing partiel pour KPI sponsor
- ADR-007 — Adapter pattern Payment Provider (Stripe Connect / Adyen prévision)
- ADR-008 — Stratégie de cache PDF (S3 signed URL TTL)
