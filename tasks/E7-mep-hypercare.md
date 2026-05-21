# Epic E7 — Stabilisation, MEP & Hypercare

**Ticket Jira parent** : [KAN-14](https://projet-num.atlassian.net/browse/KAN-14)
**Owner** : Dev 3
**Sprints** : S7 (27/08 → 09/09) + hypercare 2 semaines (du 07/09 au 18/09, fin S7 et début S8)
**Estimation totale** : ~40 points
**Statut M+2,5** : ⏳ **À VENIR** (S7 démarre dans ~5 semaines)

## Objectif

Préparer et exécuter la **mise en production à M+4**, puis assurer l'**hypercare**
(2 semaines post-MEP avec astreinte renforcée).

## Stories planifiées

| Ticket | Titre | Statut | Sprint | Notes |
|---|---|---|---|---|
| [KAN-45](https://projet-num.atlassian.net/browse/KAN-45) | Bug bash final + Go/No-Go MEP | ⏳ À faire | S7 | À raffiner en S6 |
| [KAN-46](https://projet-num.atlassian.net/browse/KAN-46) | Runbook incidents + procédure d'astreinte | ⏳ À faire | S7 | Dev 2 preparera |
| [KAN-47](https://projet-num.atlassian.net/browse/KAN-47) | Formation support N1 + MEP M+4 + Hypercare 2 semaines | ⏳ À faire | S7 | Multi-volets |

## Critères d'acceptation Epic

- [ ] Checklist Go/No-Go signée par sponsor
- [ ] MEP réalisée à M+4 sans incident bloquant
- [ ] Smoke tests post-MEP 100 % verts
- [ ] Runbook documenté et testé (1 dry-run)
- [ ] Support N1 formé (quiz ≥ 80 %)
- [ ] Reporting sponsor quotidien 5 jours ouvrés post-MEP
- [ ] Astreinte renforcée 2 semaines post-MEP

## Préparation en amont (S2 → S6)

Bien que l'Epic ne soit pas actif en delivery à M+2,5, **plusieurs préparatifs sont
en cours** :

1. **Plan de bascule** rédigé en draft par Dev 2 (à finaliser S6)

2. **Procédure rollback** documentée dans Confluence
3. **Communication MEP partenaires** : email J-30 / J-15 / J-7 / J-1 (cf. `plan/07-communication.md`)

4. **Cabinet pentest** : RFP léger envoyé à 3 cabinets en S5, sélection en cours
5. **Plan de formation support** : Dev 1 a commencé à recueillir les besoins du responsable support en S3

## Risques associés

- **R-15** Bug critique post-MEP — mitigé par hypercare 2 semaines + astreinte renforcée + runbook
- **R-12** Dégradation perf en charge — mitigé par k6 + auto-scale k8s + monitoring

## Stratégie de bascule

**Fenêtre de bascule prévue** : **samedi 5 septembre 2026 à 8h du matin** (4 h max),
partenaires informés J-1 :

1. Maintenance page activée sur portail v0 (legacy)
2. Bascule DNS vers portail v1
3. Smoke tests automatisés (15 min)
4. Démo manuelle équipe (15 min)
5. Bascule effective + portail v0 désactivé
6. Communication *"MEP réussie"* J+0 16h
7. Daily MEP de J+1 à J+10 (10 jours ouvrés)

**Rollback** : si critique en smoke tests → bascule DNS inverse, portail v0
restauré, communication *"MEP reportée"*.
