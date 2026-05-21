# Epic E1 — Fondations Architecture & DevOps

**Ticket Jira parent** : [KAN-8](https://projet-num.atlassian.net/browse/KAN-8)
**Owner** : Dev 2
**Sprints** : S1
**Estimation totale** : ~50 points
**Statut M+2,5** : ✅ **TERMINÉ** (validation en CoPil M+1, 17 juin 2026 = fin S1)

## Objectif

Poser les **fondations techniques** du projet : architecture cible, modèle de
données, contrats API, CI/CD opérationnelle, observabilité de base, environnements
dev/staging/prod, ADRs.

## Stories

| Ticket | Titre | Statut | Notes |
|---|---|---|---|
| [KAN-22](https://projet-num.atlassian.net/browse/KAN-22) | Architecture C4 & ADRs (5 décisions clés) | ✅ Terminé | 5 ADRs publiées (ADR-001 à ADR-005) |
| [KAN-23](https://projet-num.atlassian.net/browse/KAN-23) | Modèle de données conceptuel & logique | ✅ Terminé | ERD publié Confluence, migration Prisma OK |
| [KAN-24](https://projet-num.atlassian.net/browse/KAN-24) | Contrats API OpenAPI 3.x | ✅ Terminé | Swagger UI accessible, FR-070 à FR-078 |
| [KAN-25](https://projet-num.atlassian.net/browse/KAN-25) | CI/CD + observabilité + environnements | ✅ Terminé | Pipeline GitHub Actions + Argo CD + Grafana + 3 envs |
| [KAN-26](https://projet-num.atlassian.net/browse/KAN-26) | Spikes techniques (OIDC, PDF, intégration SI, perf) | ✅ Terminé | 4 ADRs en sortie |

## Tasks (spikes)

| Ticket | Titre | Statut | Owner |
|---|---|---|---|
| [KAN-56](https://projet-num.atlassian.net/browse/KAN-56) | SPIKE-01 POC OIDC + IdP Keycloak (2 j) | ✅ Terminé | Dev 2 |
| [KAN-57](https://projet-num.atlassian.net/browse/KAN-57) | SPIKE-02 POC génération PDF facture (1 j) | ✅ Terminé | Dev 3 |

> SPIKE-03 (intégration SI) et SPIKE-04 (perf) sont des sous-tâches de KAN-26 (non
> matérialisées en tickets séparés sur Jira mais documentées dans Confluence).

## Critères d'acceptation Epic (tous atteints)

- [x] Architecture validée en revue d'architecture (S1, DSI Archi présent)
- [x] CI/CD opérationnelle (lint, test, build, deploy)
- [x] 3 environnements (dev / staging / prod) accessibles
- [x] 4 spikes terminés avec ADRs publiés

## Bilan de l'Epic

Cet Epic était critique : c'est lui qui permettait à toutes les Epics suivantes de
démarrer. Le choix de **boxing fort en S0–S1** (parallèle cadrage + spikes) a
payé : **toutes les hypothèses critiques (H-01, H-02) ont été levées avant le
sprint S2**, ce qui a permis d'aborder l'Epic E2 (SSO) avec confiance.

**Ce qui a bien marché** :

- Les spikes étaient **time-boxed strict** (1–2 jours max). Aucun n'a dérivé.
- Les ADRs ont été rédigés **en parallèle** des spikes (pas en rattrapage après).
- L'équipe DevOps DSI a été engagée dès S0, ce qui a évité les blocages d'environnement.

**Ce qui a moins bien marché** :

- Le SPIKE-03 (intégration SI) a découvert que le CRM n'expose pas de webhooks — ce qui a obligé à adopter une stratégie hybride (cf. ADR-003). Décision saine, mais qui aurait pu être anticipée en lisant la documentation CRM en S0.

**Apprentissage formalisé au RETEX S1** : *"Lire systématiquement la documentation
des SI cible avant les spikes — ça évite de découvrir des contraintes en spike"*.
