# ADR-003 — Stratégie d'intégration SI (CRM / ERP)

**Statut** : Accepted
**Date** : 2026-06-14 (fin S1, post SPIKE-03)
**Auteur principal** : Dev 2
**Consulté** : DSI Architecte, équipe ERP

## Contexte

Le portail B2B doit consommer des données de deux SI internes :

- **CRM** : liste des partenaires, contacts, statuts
- **ERP** : commandes, factures, statuts de livraison

Deux stratégies sont possibles : webhooks (push depuis ERP/CRM) ou pull périodique
(notre portail tire les données).

## Options examinées (SPIKE-03, 2 j)

| Option | Avantages | Inconvénients |
|---|---|---|
| **Pull périodique** (cron 15 min CRM, 1 h ERP) | Simple, robuste, pas de dépendance vers leur infra | Latence (jusqu'à 15 min sur CRM), charge serveur (poll fréquent), inutile la plupart du temps |
| **Webhook (push depuis ERP/CRM)** | Temps réel, économe en charge, déclenchement événementiel | Dépend de leur disponibilité, gestion idempotence/retry, nécessite endpoint sécurisé chez nous |
| **Hybride : webhook + pull de réconciliation** | Bénéfices des deux : temps réel + filet de sécurité | Plus de code à maintenir |

## Décision

**Hybride : webhook ERP + pull périodique CRM**.

Plus précisément :

- **ERP → webhook** sur événements `order.statusChanged`, `invoice.issued`,
  `invoice.paid`. Notre endpoint `POST /webhooks/erp` vérifie la signature HMAC + clé
  d'idempotence + déclenche un job BullMQ.
- **ERP → pull périodique de réconciliation** (cron toutes les 6 h) pour rattraper
  les webhooks manqués (filet de sécurité).
- **CRM → pull périodique** (cron toutes les 15 min) car le CRM n'expose pas de
  webhooks. À ré-évaluer si CRM modernise.

**Pourquoi** :

- L'ERP supporte nativement les webhooks. C'est dommage de s'en priver.
- Le CRM ne supporte pas les webhooks (système historique). Le pull est la seule
  option à court terme.
- L'hybride donne le meilleur des deux mondes sur l'ERP (temps réel + résilience).

## Conséquences positives

- Synchronisation temps réel des statuts commandes (FR-019)
- Charge serveur ERP réduite (push événementiel)
- Resilience : un webhook raté est rattrapé par le pull de réconciliation 6 h plus
  tard

## Conséquences négatives

- Complexité accrue (2 mécanismes vs 1)
- Risque de désynchronisation transitoire si webhook reçu mais job échoue
- Maintenir 2 stratégies dans le code

## Mesures de mitigation

- **Idempotence** : tous les webhooks et jobs sont idempotents (clé fonctionnelle
  `event_id + entity_id`)
- **Retry** : BullMQ retry exponentiel avec dead letter queue
- **Monitoring** : dashboard webhooks (taux de réussite, latence) en Grafana
- **Alerte** : si webhook fail > 1 % sur 5 min → alerte Slack
- **Fallback CSV** : possibilité d'importer manuellement un CSV en cas d'incident SI
  prolongé (R-09 mitigé)

## Sources consultées

- "Building Event-Driven Microservices" — Adam Bellemare, O'Reilly (EN)
- "Designing Data-Intensive Applications" — Martin Kleppmann (EN)
- Documentation ERP interne (confidentiel)
- Documentation CRM interne (confidentiel)
- "API Design Patterns" — JJ Geewax, Manning (EN), chap. webhooks
- BullMQ documentation (EN)

## Tickets Jira associés

- KAN-26 (SPIKE-03 inclus dans Spikes)
- KAN-32 (API Commandes — adapter ERP read)
- KAN-35 (API Factures — adapter ERP read)
