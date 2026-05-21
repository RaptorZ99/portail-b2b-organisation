# Epic E6 — Qualité, Sécurité & Performance

**Ticket Jira parent** : [KAN-13](https://projet-num.atlassian.net/browse/KAN-13)
**Owner** : Dev 2
**Sprints** : S2 → S7 (continu, transversal)
**Estimation totale** : ~55 points
**Statut M+2,5** : 🔄 **EN COURS** (continu)

## Objectif

Garantir la **qualité non négociable** du livrable. C'est un Epic **transverse** :
il s'exécute en parallèle de toutes les Epics fonctionnelles depuis S2 et continue
jusqu'à la MEP M+4 (et au-delà via le hypercare E7).

## Stories

| Ticket | Titre | Statut | Sprint | Notes |
|---|---|---|---|---|
| [KAN-42](https://projet-num.atlassian.net/browse/KAN-42) | Sécurité applicative — SAST/DAST/SCA + SBOM | 🔄 En cours | S2→S6 continu | Pipeline en place depuis S2, 0 critique à ce jour |
| [KAN-43](https://projet-num.atlassian.net/browse/KAN-43) | Pentest tiers boîte grise avant MEP | ⏳ À faire | S6 | RFP léger lancé en S5, sélection cabinet en cours |
| [KAN-44](https://projet-num.atlassian.net/browse/KAN-44) | Tests de charge k6 + RGPD | ⏳ À faire | S5–S6 | RGPD : registre traitements en cours par Dev 1 |

## Activités quotidiennes / hebdomadaires

Cet Epic se manifeste par des **activités récurrentes** qui ne sont pas des
*stories* classiques mais font partie de la routine qualité :

- **CI sécurité** : SAST (Semgrep), SCA (Snyk/Trivy), DAST (ZAP staging) sur chaque PR / chaque nuit / chaque release
- **Couverture tests** : suivi quotidien dans le tableau de bord Grafana
- **Revues de code** : politique 1 reviewer ≠ auteur, suivi review time
- **Comité Risques hebdo** : revue R-06, R-10, R-15 (les 3 actifs sur cet Epic)

## Métriques de l'Epic à M+2,5

| Métrique | Cible | Mesure actuelle | Statut |
|---|---|---|---|
| Vulnérabilités critiques SAST | 0 | 0 | 🟢 |
| Vulnérabilités élevées SAST | 0 | 0 | 🟢 |
| Vulnérabilités CSA (libs vulnerables) | 0 critique | 0 | 🟢 |
| Couverture tests unitaires | ≥ 70 % | 68 % (+23 pts depuis S1) | 🟡 (trajectoire OK) |
| Couverture tests intégration API | ≥ 80 % parcours critiques | 75 % | 🟡 |
| Erreurs axe-core critiques | 0 sur parcours critiques | 0 (S2-S3) | 🟢 |
| Erreurs SAST nouvelles introduites par PR | 0 bloquant | 0 | 🟢 |
| Review time médian | < 24 h | 8 h | 🟢 |
| Defects post-review | (mesure de fuite) | 0 critique, 2 mineurs | 🟢 |

## Critères d'acceptation Epic (au M+4)

- [ ] Couverture tests ≥ 70 % maintenue (68 % à M+2,5, trajectoire OK)
- [ ] 0 vulnérabilité critique / élevée à la MEP M+4 (à confirmer post-pentest)
- [ ] p95 latence API ≤ 200 ms validé par k6 (178 ms en mesure POC)
- [ ] Conformité RGPD validée par audit interne
- [ ] Tableau de bord qualité publié et consulté en daily (✅ déjà en place)

## Risques associés

- **R-05** Performance API < cible : mitigé (POC 178 ms < 200 ms cible)
- **R-06** Vulnérabilité critique non détectée : actif, surveillance pentest S6
- **R-10** Non-conformité RGPD : actif, registre en cours
- **R-12** Dégradation perf en charge : actif, k6 pic à finaliser S6

## Bilan partiel

C'est l'Epic le plus *invisible* du projet : pas de démo spectaculaire à montrer
au sponsor, mais c'est lui qui garantit que **la MEP M+4 sera tenable**. À
M+2,5, **toutes les métriques sont au vert ou dans la trajectoire attendue**.

Le pentest tiers en S6 sera le moment de vérité — c'est là que se vérifiera la
robustesse des choix sécurité *by design* face à un attaquant professionnel.
