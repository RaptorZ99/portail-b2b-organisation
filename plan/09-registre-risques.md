# Registre des risques

## Méthodologie

Nous appliquons une **grille 5 × 5** : Probabilité (1 à 5) × Impact (1 à 5) =
**Criticité** (de 1 à 25).

| Criticité | Plage | Stratégie |
|---|---|---|
| 🟢 **Faible** | 1 – 6 | Accepté, monitoring passif |
| 🟡 **Modérée** | 7 – 11 | Plan de réponse léger, suivi mensuel |
| 🟠 **Élevée** | 12 – 17 | Plan de réponse formel, owner désigné, suivi hebdo |
| 🔴 **Critique** | 18 – 25 | Action immédiate, CoPil sous 48 h |

**Cadence** :
- Comité Risques hebdomadaire (lundi 15 min) — revue de tous les risques actifs
- Top 5 présenté en CoPil mensuel
- Tout risque qui bascule à 🟠 ou 🔴 → escalade au CoPil sous 48 h

**Stratégies** : Éviter / Réduire / Transférer / Accepter.

## Registre actif (état au 2026-07-15, CoPil M+2 fin S3)

### Risques critiques ou élevés à surveiller

#### R-01 — IdP corporate indisponible ou mal configuré

| Champ | Valeur |
|---|---|
| Probabilité | 3 |
| Impact | 5 |
| **Criticité** | **🟠 15** |
| Stratégie | Réduire |
| Owner | Dev 2 |
| Plan de réponse | (1) SPIKE-01 décidé en CoPil M+0 et exécuté dès S1 pour valider OIDC + PKCE — **fait, ✅** (2) Mock IdP en dev pour ne pas dépendre du Keycloak corporate — **fait, ✅** (3) Contrat de service IdP négocié avec équipe identité — **fait, ✅** (4) Fallback page maintenance si IdP down (UX) — **fait, ✅** |
| Statut S3 | **Mitigé** — criticité baisse à 6 (probabilité ramenée à 2 grâce aux mesures). Continue d'être surveillé. |

#### R-02 — Glissement charge facturation

| Champ | Valeur |
|---|---|
| Probabilité initiale | 3 |
| Impact initial | 4 |
| **Criticité initiale** | **🟠 12** |
| Stratégie | Réduire |
| Owner | Dev 3 |
| Plan de réponse | (1) SPIKE-02 PDF en S0 — **fait, ✅** (2) Revue juridique en S2 — **❌ NON TENU** (compta sortie tardivement, déclenche I-02) (3) Scope minimal v1 (paiement stub) — **fait, ✅** |
| Statut S3 | **Partiellement réalisé via I-02** — la criticité a monté à 14 lors de la détection le 13/07 (S3 sem 2). CR-001 a libéré la charge en reportant US6 en v1.1, ramenant le risque à 8 (modérée) dès le CoPil M+2 du 15/07. |

#### R-04 — Scope creep sponsor

| Champ | Valeur |
|---|---|
| Probabilité | 3 |
| Impact | 4 |
| **Criticité** | **🟠 12** |
| Stratégie | Réduire |
| Owner | Dev 1 |
| Plan de réponse | (1) MoSCoW strict dès le cadrage — **fait, ✅** (2) Change Request formel obligatoire — **fait, ✅** (3) Jalons figés — **fait, ✅** |
| Statut S3 | **Mitigé** — sponsor respecte les Change Requests. Aucune demande hors processus à ce jour. Probabilité ramenée à 1. |

### Risques modérés

| ID | Risque | P | I | Crit | Stratégie | Owner | Statut |
|---|---|---|---|---|---|---|---|
| R-03 | Absence/maladie membre équipe (effectif 3) | 2 | 5 | 🟡 10 | Réduire | Dev 1 | Mitigé via binômage + rotation rôles + doc Confluence à jour |
| R-05 | Performance API < cible (−20 % délai non atteint) | 2 | 5 | 🟡 10 | Réduire | Dev 2 | SPIKE-04 fait (p95 178 ms < 200 ms cible), monitoring continu. À re-confirmer post-MEP. |
| R-06 | Vulnérabilité critique non détectée avant MEP | 2 | 5 | 🟡 10 | Réduire | Dev 2 | SAST/DAST/SCA en CI depuis S2 (0 critique à ce jour). Pentest tiers prévu S6. |
| R-07 | Adoption SSO faible (< 95 %) | 2 | 4 | 🟡 8 | Réduire | Dev 1 | Communication partenaires en cours, vidéo onboarding et FAQ prévues S6. |
| R-08 | PDF facture non conforme légalement | 2 | 5 | 🟡 10 | Réduire | Dev 3 | SPIKE-02 fait, revue compta S5 (AT-02 en cours), sources DGFiP + art. 289 CGI. **Partiellement réalisé via I-02.** |
| R-09 | Dépendance ERP/CRM (synchro données) | 3 | 3 | 🟡 9 | Réduire | Dev 2 | SPIKE-03 fait, ADR-003 publié, fallback CSV documenté. |
| R-10 | Non-conformité RGPD | 2 | 5 | 🟡 10 | Réduire | Dev 1 | Registre traitements en cours (S5-S6), droits d'accès/effacement spécifiés (FR), bandeau cookies S6, revue DPO planifiée. |
| R-11 | Régression accessibilité (WCAG 2.1 AA) | 3 | 3 | 🟡 9 | Réduire | Dev 1 | axe-core en CI bloquant depuis S2, audit manuel mensuel, atelier équipe S6. |
| R-12 | Dégradation perf en charge (pic mois 1) | 2 | 4 | 🟡 8 | Réduire | Dev 2 | k6 scénarios pic à faire S6, hypercare 2 semaines post-MEP, auto-scale k8s opérationnel. |
| R-15 | Bug critique post-MEP (régression) | 2 | 5 | 🟡 10 | Réduire | Dev 3 | Hypercare 2 semaines, astreinte renforcée, runbook S7, dashboard alerting. |

### Risques faibles

| ID | Risque | P | I | Crit | Stratégie | Owner | Statut |
|---|---|---|---|---|---|---|---|
| R-13 | Indisponibilité environnement staging | 2 | 3 | 🟢 6 | Réduire | Dev 2 | Convention de service signée DevOps DSI, snapshot DB, restauration auto. À ce jour 0 incident sur staging. |
| R-14 | Glissement clôture S8 (RETEX projet, bilan, capitalisation) | 1 | 3 | 🟢 3 | Accepter | Dev 1 | Préparation progressive S6-S7, planning ferme S8, check-points hebdo. |
| R-16 | Sortie soudaine d'un membre clé du sponsor (réorg DSI) | 2 | 3 | 🟢 6 | Accepter | Dev 1 | Ajouté en S2. Aucune indication à ce jour. |

## Évolution du registre

### Initial (M+0, CoPil de cadrage)

15 risques identifiés au cadrage. 5 risques évalués 🟠 élevés (R-01, R-02, R-04 + 2
autres reclassés depuis).

### M+1 (mi-S2)

- R-01 baisse à 🟢 6 (SPIKE-01 réussi, mock IdP, contrat de service)
- 1 nouveau risque ajouté : R-16 (sortie sponsor)

### M+2 (CoPil M+2, 2026-07-15)

- R-02 (12) → réalisé partiellement via I-02 — re-évalué à 🟡 8 après CR-001
- R-04 (12) → baisse à 🟢 (probabilité ramenée à 1)
- R-08 (10) → réalisé partiellement via I-02 — re-évalué à 🟡 6 après revue compta

## Top 5 risques actifs à M+2,5 (présentés au CoPil M+2)

1. **R-06** Vulnérabilité critique non détectée avant MEP — surveillance continue
   via CI sécurité + pentest tiers S6
2. **R-10** Non-conformité RGPD — registre traitements en cours, revue DPO
   planifiée S6
3. **R-15** Bug critique post-MEP — atténué par hypercare 2 semaines, astreinte
   renforcée
4. **R-12** Dégradation perf en charge — k6 scénarios pic à finaliser S6
5. **R-05** Performance API < cible KPI sponsor — instrumentation OK, à mesurer
   post-MEP

## Incidents matérialisés (risques réalisés)

Voir `pilotage/incidents/` :

- **I-01** — JWT validation intermittente (S2, R-01 partiellement) — résolu en 3 j
- **I-02** — Glissement périmètre facturation (anticipé en S3 sem 2 le 13/07,
  avant S5 ; R-02 et R-08 partiellement) — résolu par CR-001 au CoPil M+2 du 15/07
