# Budget prévisionnel

## Synthèse

Le budget cible **284 000 €** sur 4 mois a été validé en CoPil M+0. Il intègre une
provision pour aléas de 10 %, conforme à notre principe constitutionnel sur la
gestion des risques.

| Poste | Montant (€) | % du budget | Notes |
|---|---|---|---|
| **Charge équipe** | 240 000 | 85 % | 3 ETP × 4 mois × 20 k€ (coût chargé moyen) |
| **Infrastructure** | 8 000 | 3 % | Cluster k8s mutualisé + DB + Redis + S3 (2 k€/mois × 4) |
| **Outils & licences** | 3 000 | 1 % | Jira, Confluence, Git, monitoring, axe-core (forfait équipe) |
| **Pentest tiers** | 5 000 | 2 % | Cabinet externe, boîte grise, ~2 j ingénieur sénior + rapport |
| **Formation externe (provision)** | 2 000 | 1 % | Provision auto-formation, MOOC, livres |
| **Sous-total** | **258 000** | 91 % | |
| **Provision aléas (10 %)** | 25 800 | 9 % | Couvre R-01 à R-15 (registre risques) |
| **TOTAL BUDGET** | **283 800** | 100 % | Validé en CoPil M+0 |

## Détail par poste

### Charge équipe (240 k€ — 85 %)

3 ETP × 4 mois × 20 k€/mois coût chargé.

Le coût chargé 20 k€/mois est une moyenne d'industrie pour un développeur sénior
sur le marché parisien, charges patronales et coûts indirects (poste de travail,
licences, formation continue) inclus. Cette estimation est volontairement
conservatrice pour absorber la variabilité réelle des profils mobilisés.

### Infrastructure (8 k€ — 3 %)

Coût mensuel cluster Kubernetes mutualisé (~500 €) + DB managée (~600 €) + Redis
managé (~150 €) + S3 (~50 €) + CDN/DNS (~100 €) + reverse proxy / load balancer
(~100 €) + observabilité hébergée (~500 €) = **~2 k€/mois × 4 mois = 8 k€**.

Note : la stack étant mutualisée DSI, ce coût pourrait être absorbé par la facturation
interne. Nous le valorisons pour transparence.

### Outils & licences (3 k€ — 1 %)

Jira + Confluence (Atlassian Standard, 3 utilisateurs) ~ 50 €/mois = 200 €.
GitHub Team (~12 €/utilisateur/mois) = 144 €. Outils annexes (Linear si bug,
Notion partagé) = 100 €. Forfait estimé : **3 k€ pour 4 mois** (inclut une marge).

### Pentest tiers (5 k€ — 2 %)

Cabinet externe sélectionné par RFP léger en S5. Périmètre : OWASP Top 10, auth,
paiement, upload, RBAC, RGPD. Boîte grise (compte test + doc archi). ~2 jours
ingénieur sénior + rédaction rapport.

### Formation externe (2 k€ — 1 %)

Provision pour formations externes ou MOOC certifiants si gap critique identifié.
À M+2,5, **non consommée** (les ateliers internes ont suffi).

### Provision aléas (25,8 k€ — 9 %)

Cette ligne couvre les risques R-01 à R-15. Sa consommation est suivie mensuellement
en CoPil. À M+2,5 :

| Risque | Montant consommé estimé | Justification |
|---|---|---|
| R-02 (I-02 glissement facturation) | ~3 k€ | 1 j supplémentaire d'effort Dev 3 + 0,5 j Dev 2 pour adapter règles métier |
| R-01 (IdP — mock impl) | ~1 k€ | 0,5 j travail Dev 2 mock IdP pour tests dev |
| **Sous-total consommé** | **~4 k€** | |
| **Reste disponible** | **~21,8 k€** | Marge pour S4-S8 |

## Suivi à M+2,5

### Coût engagé vs budget cumulé

| Sprint | Coût engagé (cumulé) | Budget cumulé (référence) | Écart |
|---|---|---|---|
| S0 (fin sem 2) | 30 k€ | 31,2 k€ | −1,2 k€ |
| S1 (fin sem 4) | 60 k€ | 62,4 k€ | −2,4 k€ |
| S2 (fin sem 6) | 91 k€ | 93,6 k€ | −2,6 k€ |
| S3 (fin sem 8) | 124 k€ | 124,8 k€ | −0,8 k€ |

**Lecture** : nous sommes **−0,8 k€ par rapport à la trajectoire idéale**. CPI =
124,8 / 124 = **1,006** (très légèrement au-dessus de 1, signe d'efficience).

Le budget cumulé de référence est calculé linéairement : budget total / nombre de
sprints × nombre de sprints écoulés (approximation simple).

### CPI mensuel (cf. tableau de bord)

| Période | CPI | État |
|---|---|---|
| M+1 (fin S2) | 0,98 | 🟢 |
| M+2 (fin S3) | **0,96** | 🟢 |
| M+3 (fin S5) | (à venir) | – |
| M+4 (fin S7) | (à venir) | – |

CPI sera reporté à chaque CoPil mensuel.

## Risque budgétaire à surveiller

**Sprint S5 (Facturation)** est le sprint historiquement le plus à risque (R-02
matérialisé en partie I-02). Notre prévision actuelle reste dans les clous (~32 k€
sur S5), mais nous prévoyons un suivi serré du CPI hebdomadaire pendant ce sprint.

## Décision en cas de dérive

- **CPI 0,90 – 0,95** : avertissement en CoPil, plan d'action correctif validé en
  équipe.
- **CPI < 0,90** : alerte CoPil sous 48 h, plan d'action sous 5 j, options
  envisagées en MoSCoW (report Could → v1.1).
- **CPI < 0,80** : escalade à la Direction Générale via sponsor, audit racine.

À ce jour, **nous n'avons jamais déclenché de procédure d'alerte budgétaire**.
