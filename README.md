# Organisation projet — Refonte du Portail B2B

> **Équipe (3)** : Dev 3 · Dev 2 · Dev 1
> **Outil de pilotage** : Jira — projet `projet-num` (clé `KAN`) · https://projet-num.atlassian.net/jira/software/projects/KAN/boards/1

Ce dossier contient **l'intégralité de l'organisation du projet** : la manière dont l'équipe l'a cadré, planifié, gouverné, suivi et fait vivre. Il est complémentaire du livrable principal (`livrable/RAPPORT_FINAL.md`).

## Vue d'ensemble du dossier

```
organisation/
├── constitution.md              Principes équipe (7 règles non négociables)
│
├── spec/                        QUOI le projet livre, pourquoi, pour qui
│   ├── 01-contexte.md
│   ├── 02-vision-objectifs.md
│   ├── 03-parties-prenantes.md
│   ├── 04-perimetre.md
│   ├── 05-hypotheses-contraintes.md
│   ├── 06-user-stories.md
│   ├── 07-exigences-fonctionnelles.md
│   ├── 08-exigences-non-fonctionnelles.md
│   ├── 09-criteres-de-succes.md
│   ├── 10-modele-de-donnees.md
│   └── 11-edge-cases.md
│
├── plan/                        COMMENT s'organiser pour le livrer
│   ├── 01-methodologie.md
│   ├── 02-architecture.md
│   ├── 03-planning-jalons.md
│   ├── 04-budget.md
│   ├── 05-raci.md
│   ├── 06-gouvernance-rituels.md
│   ├── 07-communication.md
│   ├── 08-plan-qualite.md
│   ├── 09-registre-risques.md
│   └── adrs/                    Architecture Decision Records (5)
│
├── tasks/                       Le WBS — découpage par Epic
│   ├── 00-vue-ensemble.md
│   └── E0..E8-*.md              Un fichier par macro-périmètre
│
└── pilotage/                    Le projet EN MARCHE (M+2,5)
    ├── kpi-tableau-de-bord.md
    ├── matrice-competences.md
    ├── rapports-etape/          PV CoPil (M+0, M+1, M+2)
    ├── retex/                   RETEX de sprints (S1, S2, S3)
    ├── incidents/               Journaux d'incident (I-01, I-02)
    └── ateliers/                Ateliers techniques (AT-01, AT-02)
```

## Statut du projet au moment de la rédaction

> **M+2,5 — Sprint S4 actif (semaine 2), post CoPil M+2 du 15/07.**

Cette photo "mi-parcours" est intentionnelle : elle restitue un projet vivant en
plein milieu de son exécution. Les jalons M+0 (Cadrage, fin S0 = 03/06), M+1
(Fondations, fin S1 = 17/06) et M+2 (SSO + RBAC bout-en-bout, démontré en CoPil
M+2 du 15/07 = fin S3) sont derrière. Le sprint S4 actif (16/07 → 29/07) porte le
**Front Commandes + workflow Support**, source du KPI sponsor (−20 % délai de
traitement). Les jalons M+3 (Facturation, fin S5 = 12/08), M+4 (MEP, fin S7 =
09/09, bascule Sat 05/09) et M+5 (RETEX, fin S8 = 23/09) sont planifiés mais pas
encore exécutés.

L'état actualisé du backlog est consultable en temps réel dans Jira. Les statuts y
sont mixtes : `À faire`, `En cours`, `En cours de revue`, `Terminé`. Cf.
`tasks/00-vue-ensemble.md` pour la synthèse.
