# CoPil M+1 — Validation jalon Fondations

**Date** : mercredi 17 juin 2026, 14h00 — 15h00 (fin du sprint S1)
**Lieu** : visio
**Statut** : 📜 PV signé par le sponsor le 18 juin 2026

## Présents

- **Sponsor** : DSI Adjointe
- **Équipe projet** : Dev 1 (PM rotation), Dev 3, Dev 2
- **Invités** : DSI Architecte (revue d'architecture), RSSI (validation sécurité
  OIDC)

## Ordre du jour

1. Rapport d'étape M+1 (15 min)
2. Revue d'architecture (15 min, présentée par Dev 2)
3. Démo POC SSO sur Keycloak local (10 min, Dev 2)
4. Top 5 risques actualisé (5 min)
5. Décisions + signatures (15 min)

## Synthèse du rapport d'étape

```
┌────────────────────────────────────────────────────────────┐
│ RAPPORT D'ÉTAPE — M+1 (fin S1)                             │
├────────────────────────────────────────────────────────────┤
│ Jalons       M+0✓  M+1✓  M+2⏳  M+3⏳  M+4⏳   M+5⏳         │
│                                                            │
│ KPI Mgmt     SPI 0,99  CPI 0,99                            │
│              Coût cumulé 60 k€ / budget cumulé 62,4 k€     │
│                                                            │
│ KPI Agile    Vélocité S1 : 58 pts livrés / 60 engagés ✅   │
│              Lead time 9 j                                 │
│                                                            │
│ KPI Qualité  Couverture 45 % (premiers tests unitaires)    │
│              0 vuln. critique/élevée                       │
│                                                            │
│ HIGHLIGHTS                                                 │
│   + 4 spikes terminés, 5 ADRs publiées                     │
│   + CI/CD opérationnelle (lint, test, SAST, deploy)        │
│   + Architecture C4 validée                                │
│   + OIDC + PKCE démontré sur Keycloak local                │
│                                                            │
│ LOW-LIGHTS                                                 │
│   − Daily de plus de 15 min en S1 (correction RETEX)       │
│   − SPIKE-03 a découvert que CRM = pas de webhook          │
│     (ADR-003 hybride à la place)                           │
│                                                            │
│ DÉCISIONS DEMANDÉES (aucune cette fois)                    │
│                                                            │
│ PROCHAIN JALON   M+2 (SSO complet, fin S3 = 15/07)         │
└────────────────────────────────────────────────────────────┘
```

## Décisions actées

| Décision | Détail |
|---|---|
| ✅ **Jalon M+1 atteint** | Tous les critères Quality Gates remplis |
| ✅ **Architecture C4 + 5 ADRs validés** | Pas d'objection DSI Architecte |
| ✅ **POC OIDC validé** | RSSI rassuré, autorise la poursuite Epic E2 |
| ✅ **Budget : pas de réajustement** | CPI 0,98, tendance saine |
| ✅ **Risques : R-01 réévalué à la baisse** | De 🟠 15 à 🟢 6 grâce aux mitigations |

## Action items

| Item | Owner | Deadline | Statut M+2,5 |
|---|---|---|---|
| Finaliser ADR-005 i18n | Dev 1 | S+1 | ✅ Fait le 25/06 |
| Préparer revue sécurité formelle avec RSSI | Dev 2 | S+3 | ✅ Réalisée le 08/07 |
| Recruter cabinet pentest (RFP léger) | Dev 1 | Avant M+3 | 🔄 RFP envoyé S5 (en cours) |
| Anticiper revue compta sur PDF facture | Dev 3 | Avant S5 | ⚠ **Retard** — sera corrigé via AT-02 anticipé en début S5 |

> **Note rétrospective M+2,5** : l'action "anticiper revue compta" n'a pas été
> tenue à temps lors de S2. Elle a finalement été exécutée par Dev 3 le 13/07
> (S3 sem 2), déclenchant la détection précoce de l'incident I-02 avant le démarrage
> de S5. Apprentissage formalisé.

## Commentaires du sponsor

> "Je suis impressionné par la rigueur des ADRs. La revue d'architecture est de très
> bonne qualité. Je m'attends à voir le SSO live en démo lors du prochain CoPil
> M+2." — DSI Adjointe

## Signature

- **Sponsor** : 18 juin 2026, 11h32
- **Animateur (Dev 1)** : 17 juin 2026, 15h08

## Référence Jira

- Activité tracée par CoPil mensuel (process)
- Top 5 risques snapshotté sur [KAN-18](https://projet-num.atlassian.net/browse/KAN-18)
