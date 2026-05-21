# Planning, jalons & chemin critique

## Vue d'ensemble — 9 sprints sur ~18 semaines (cycles Jeu-Mer × 2 semaines)

| Sprint | Dates (Jeu-Mer) | Jalon couvert | Sprint Goal |
|---|---|---|---|
| **S0** | 21/05 → 03/06 | M+0 Cadrage (fin S0) | Cadrage clos, gouvernance posée, backlog initial figé, spikes lancés |
| **S1** | 04/06 → 17/06 | M+1 Fondations (fin S1) | Architecture posée, CI/CD prête, premiers POC SSO et data model |
| **S2** | 18/06 → 01/07 | SSO 1ʳᵉ moitié | OIDC bout-en-bout, /me + /orders en lecture |
| **S3** | 02/07 → 15/07 | M+2 SSO clos (fin S3) | Parcours connecté complet, RBAC, démo sponsor + CoPil M+2 |
| **S4** | 16/07 → 29/07 *(actif)* | Commandes + Support | Story commandes + support complète, démo |
| **S5** | 30/07 → 12/08 | M+3 Facturation (fin S5) | Factures + PDF + paiement stub, validation comptable |
| **S6** | 13/08 → 26/08 | Pentest + a11y + notif | Notifications, FR/EN, accessibilité, perf, pentest |
| **S7** | 27/08 → 09/09 | **M+4 MEP** (fin S7) | Stabilisation, bascule prod (sam 05/09), hypercare |
| **S8** | 10/09 → 23/09 | M+5 RETEX & Capitalisation | RETEX projet, rapport final v2, bilan KPI projet, capitalisation & playbook équipe, clôture hypercare |

## Vue Gantt (synthèse texte)

```
            mai      juin       juillet     août       septembre
            21        4   18    2   16  30  13   27    10
            M+0       M+1       M+2       M+3       M+4       M+5
             │         │         │         │         │         │
S0  ████ (21/05 → 03/06)
S1      ████ (04/06 → 17/06)
S2          ████ (18/06 → 01/07)
S3              ████ (02/07 → 15/07)
S4                  ████ (16/07 → 29/07)  ← M+2,5 NOUS SOMMES ICI
S5                      ████ (30/07 → 12/08)
S6                          ████ (13/08 → 26/08)
S7                              ████ (27/08 → 09/09)  ← MEP sam 05/09
S8                                  ████ (10/09 → 23/09)
                                            ▲
                                        MEP M+4
                                       sam 05/09
Continus :
E0 Cadrage    ████████████████████████████████████████████████████████
E6 Qualité            ██████████████████████████████████████████████
E8 RETEX     ████████████████████████████████████████████████████████
```

## Macro-jalons (figés)

### M+0 — Cadrage (fin S0 = mer 03/06/2026)

**Livrables** :
- Note de cadrage v1.0, charte projet, RACI, registre des risques v1
- WBS, planning Gantt, budget prévisionnel
- Backlog Jira initial (Epics + Stories principales)
- Constitution équipe signée
- PV CoPil M+0 signé sponsor

**Statut M+2,5** : ✅ **TENU** (CoPil 03/06, PV signé 04/06, cf. PV).

### M+1 — Fondations (fin S1 = mer 17/06/2026)

**Livrables** :
- Architecture C4 + 5 ADRs publiés (KAN-22)
- Modèle de données figé (KAN-23)
- Contrats OpenAPI v1 publiés (KAN-24)
- CI/CD opérationnelle (KAN-25)
- 4 spikes terminés avec ADRs (KAN-26)
- POC SSO démontré sur Keycloak local (avant développement bout-en-bout en S2-S3)

**Statut M+2,5** : ✅ **TENU** (CoPil M+1 le 17/06 avec revue d'architecture
intégrée, cf. PV CoPil M+1).

### M+2 — SSO complet (fin S3 = mer 15/07/2026)

**Livrables** :
- OIDC + Single Log-Out + Refresh rotation (KAN-27, KAN-28)
- RBAC 4 rôles + middleware (KAN-29)
- Front pages auth (KAN-31)
- Démo sponsor : parcours partenaire connecté de bout en bout

**Statut M+2,5** : ✅ **TENU** (démo + CoPil M+2 le 15 juillet 2026, validée par
sponsor + RSSI).

### M+3 — Facturation v1 (fin S5 = mer 12/08/2026)

**Livrables** :
- API Factures + génération PDF conforme (KAN-35)
- Paiement marketplace stub (KAN-36)
- Front Factures + workflow Paiement (KAN-37)
- Export CSV
- Validation comptable formelle (préparée par AT-02 du 30/07)

**Statut M+2,5** : ⏳ **À VENIR** — instruction sponsor : pas de glissement
(Change Request CR-001 accepté précisément pour sécuriser ce jalon).

### M+4 — Première MEP (fin S7 = mer 09/09/2026 ; bascule sam 05/09)

**Livrables** :
- Pentest tiers réalisé en S6, 0 critique/élevée
- Bug bash final + Go/No-Go signé
- Runbook + formation support N1
- **Bascule production** : samedi 05/09/2026, fenêtre 4 h à 8h du matin
- Hypercare 2 semaines lancé (du 07/09 au 18/09, sur fin S7 + début S8)

**Statut M+2,5** : ⏳ **À VENIR** — en ligne. Plan de bascule rédigé pour S7.

### M+5 — RETEX & Capitalisation (fin S8 = mer 23/09/2026)

**Livrables** :
- RETEX projet collectif (séance Start/Stop/Continue à l'échelle projet)
- Rapport collectif final v2 (post-MEP, intégrant bilan post-MEP + analyse écarts globaux)
- Bilan KPI projet complet (SPI/CPI/Vélocité/Qualité, 17 critères de succès, KAN-53)
- Playbook équipe pour futurs projets DSI (méthodologie hybride, Quality Gates, gabarit rapport 1 page, KAN-54)
- RETEX MEP + clôture hypercare formalisée + passation RUN DSI (KAN-55)

**Statut M+2,5** : ⏳ **À VENIR**.

## Chemin critique

Le chemin critique du projet est :

```
Cadrage M+0
   │
   ▼
SPIKE-01 OIDC (S0-S1)
   │
   ▼
Fondations architecture (S1)
   │
   ▼
SSO bout-en-bout (S2-S3)
   │
   ▼
API Commandes + Support (S3-S4)  ← KPI sponsor O-01 instrumenté ici
   │
   ▼
Facturation v1 + PDF (S5)
   │
   ▼
Pentest + corrections (S6)
   │
   ▼
MEP M+4 (S7)
```

**Tout glissement sur le chemin critique déclenche un CoPil extraordinaire sous
48 h** (cf. constitution §I).

## Chemins parallèles non critiques

- **E6 Qualité/Sécurité/Performance** : continu S1-S7. Bloque la MEP si non terminé,
  mais a son propre rythme (SAST/DAST/SCA en CI dès S2, pentest en S6).
- **E8 RETEX/Formation** : continu S0-S8. Indépendant du delivery
  fonctionnel.
- **E5 Notifications/i18n/UX** : S6 seulement. Non critique pour la MEP fonctionnelle
  (notifications et i18n pourraient slipper en v1.1 si nécessaire, mais c'est notre
  marge de manœuvre).

## Buffers et marge

Notre planning intègre une **marge structurelle d'environ 15 %** :

- Capacité théorique : 3 × 25 pts/sprint × 8 sprints delivery (S0-S7) = 600 pts (S8 réservé clôture RETEX & Capitalisation)
- Charge estimée : ~515 pts
- **Marge : ~85 pts** (≈ 15 %)

Cette marge a été conçue pour absorber les aléas (risques R-01 à R-15) et les
ré-estimations en raffinage. À M+2,5, **nous avons consommé ~20 pts de marge**
(dont 8 pts sur R-02/I-02), il en reste ~65 pts pour S4-S8. C'est suffisant mais
nous restons vigilants.

## Synchronisation avec dépendances externes

- **Équipe identité (Keycloak corporate)** : déploiement realm partenaire S1
  (validé). Tout glissement de leur côté = activation R-01.
- **Comptabilité** : revue PDF facture S5. Mentions légales fournies en avance
  désormais (apprentissage I-02).
- **Cabinet pentest** : RFP léger lancé en S5, sélection S6, pentest mi-S6 (KAN-43).
- **DevOps DSI** : convention de service signée S1, environnements dev/staging/prod
  opérationnels.

## État global à M+2,5

> **Tous les jalons écoulés ont été tenus. Le projet est en ligne pour MEP M+4. CPI
> 0,96 / SPI 0,96 — tous deux au-dessus du seuil d'alerte (0,90).**
