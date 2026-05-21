# Matrice compétences × membres

> **Niveau** : 0 inconnu — 1 notion — 2 autonome — 3 expert
> **Mise à jour** : mensuelle, présentée en CoPil
> **Dernière révision** : 2026-07-15 (CoPil M+2)

## Snapshot M+0 (2026-06-03) vs M+2,5 (2026-07-15)

| Compétence | Dev 3 M+0 / M+2,5 | Dev 2 M+0 / M+2,5 | Dev 1 M+0 / M+2,5 | Action |
|---|---|---|---|---|
| **TypeScript / Node / Fastify** | 3 / **3** | 3 / **3** | 2 / **2** | – |
| **React / Next.js** | 2 / **2** | 1 / **1** | 3 / **3** | – |
| **PostgreSQL** | 3 / **3** | 2 / **3** ⬆ | 1 / **2** ⬆ | Pairing Prisma migrations en S1 |
| **OIDC / SSO** | 1 / **3** ⬆⬆ | 2 / **3** ⬆ | 1 / **2** ⬆ | **AT-01 OIDC + pairing I-01** |
| **Kubernetes / Helm** | 1 / **1** | 3 / **3** | 1 / **1** | – |
| **CI/CD (GitHub Actions / Argo)** | 2 / **2** | 3 / **3** | 2 / **2** | – |
| **Sécurité (OWASP)** | 1 / **2** ⬆ | 3 / **3** | 1 / **2** ⬆ | Revue PR Dev 2 systématique |
| **Accessibilité (WCAG / RGAA)** | 1 / **1** | 1 / **1** | 2 / **2** | AT-03 prévu M+3 |
| **Facturation B2B / Mentions légales FR** | 1 / **1** | 0 / **0** | 1 / **1** | **AT-02 cette semaine** |
| **PSP / Stripe Connect / Adyen** | 1 / **1** | 1 / **1** | 1 / **1** | Auto-formation Dev 3 prévue S5 |
| **Observabilité / SRE** | 1 / **1** | 2 / **2** | 1 / **1** | AT-04 prévu M+3,5 |
| **RGPD** | 1 / **1** | 1 / **1** | 2 / **2** | Revue DPO prévue S5 |
| **PDF generation (Puppeteer)** | 1 / **2** ⬆ | 1 / **1** | 1 / **1** | SPIKE-02 Dev 3 |
| **Animation atelier / formation** | 1 / **1** | 1 / **2** ⬆ | 2 / **3** ⬆ | Animation AT-01 par Dev 2 |
| **KPI / Reporting** | 1 / **1** | 1 / **1** | 3 / **3** | – |
| **Gestion de projet / RACI** | 1 / **2** ⬆ | 1 / **2** ⬆ | 3 / **3** | Rotation des rôles PM |

⬆ = montée d'un niveau · ⬆⬆ = montée de deux niveaux

## Lecture-clé

À M+2,5, sur 16 compétences suivies, **10 montées de niveau** ont été enregistrées.
Trois zones de progression marquantes :

1. **OIDC / SSO** : Dev 3 passe de 1 (notion) à 3 (expert) — montée de **+2
   niveaux** en 2 mois, principalement grâce à l'atelier AT-01 et à la résolution
   de l'incident I-01 (pair-programming avec Dev 2).
2. **Gestion de projet** : Dev 3 et Dev 2 montent de 1 à 2 grâce à la rotation
   des rôles (chacun a été PM ou PO au moins une fois).
3. **Animation atelier** : Dev 1 monte à 3 (expert), Dev 2 monte à 2 grâce à son
   animation de AT-01.

## Gaps actifs (à combler)

| Compétence | Membre | Niveau actuel | Cible | Action prévue |
|---|---|---|---|---|
| Facturation B2B / Légal FR | Dev 3 | 1 | 3 (expert MEP) | **AT-02 jeudi 30 juillet** |
| Accessibilité | Dev 3, Dev 2 | 1 | 2 (autonome) | **AT-03 M+3** |
| Observabilité / SRE | Dev 1 | 1 | 2 | **AT-04 M+3,5** |
| PSP intégration | Dev 3 | 1 | 2 (préparation v1.1) | Auto-formation S5 + revue Stripe Connect docs |
| RGPD | Dev 3, Dev 2 | 1 | 2 | Revue DPO S5 (cf. R-10) |

## Plan de formation individuel (extrait)

### Dev 3

- **Priorité 1** : Facturation B2B & conformité légale FR (AT-02 le 30/07)
- **Priorité 2** : RGPD (revue DPO S5)
- **Priorité 3** : Accessibilité (AT-03 M+3)
- **Auto-formation** : Stripe Connect docs (2 h/sem pendant S5)

### Dev 2

- **Priorité 1** : Accessibilité (AT-03 M+3) — son niveau le plus faible
- **Priorité 2** : RGPD (revue DPO S5)
- **Auto-formation** : aucune planifiée — déjà expert sur ses compétences clés

### Dev 1

- **Priorité 1** : Observabilité / SRE (AT-04 M+3,5)
- **Priorité 2** : Sécurité OWASP (passage en niveau 3)
- **Auto-formation** : 1 h/sem sur monitoring Grafana avancé

## Mesure d'impact

L'effet de notre dispositif de montée en compétences est **mesurable** :

- **+10 montées de niveau** en 2,5 mois (vs cible théorique : 8 sur 4 mois)
- **Score RETEX "j'ai appris quelque chose ce sprint"** : 4,3 / 5 moyenne S1-S3
- **Quiz post-atelier AT-01** : 90 % (cible ≥ 80 %)
- **Couverture tests** : +23 pts en 2,5 mois (effet direct des pairings et revues
  croisées)
- **Defects post-review** : 0 critique, 2 mineurs (qualité des revues s'améliore)

Ces métriques sont reportées au CoPil mensuel.
