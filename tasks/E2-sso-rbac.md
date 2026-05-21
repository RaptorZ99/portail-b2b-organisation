# Epic E2 — Authentification SSO & RBAC

**Ticket Jira parent** : [KAN-9](https://projet-num.atlassian.net/browse/KAN-9)
**Owner** : Dev 2
**Sprints** : S2 → S3
**Estimation totale** : ~60 points
**Statut M+2,5** : ✅ **TERMINÉ** (démo sponsor + CoPil M+2, 15 juillet 2026 = fin S3)

## Objectif

Livrer l'**authentification unique (SSO)** via OIDC + PKCE avec l'IdP corporate, et
le **modèle de rôles RBAC** (viewer, orders_manager, billing_manager, admin).
Couvre US1 et FR-001 à FR-005, FR-040 à FR-042.

## Stories

| Ticket | Titre | Statut | Sprint | Notes |
|---|---|---|---|---|
| [KAN-27](https://projet-num.atlassian.net/browse/KAN-27) | OIDC Authorization Code Flow + PKCE | ✅ Terminé | S2 | Démo S2, validation RSSI |
| [KAN-28](https://projet-num.atlassian.net/browse/KAN-28) | Single Log-Out + refresh token rotation | ✅ Terminé | S2 | Tests E2E Playwright verts |
| [KAN-29](https://projet-num.atlassian.net/browse/KAN-29) | RBAC (4 rôles) + middleware authorization | ✅ Terminé | S3 | Matrice rôles × endpoints testée |
| [KAN-30](https://projet-num.atlassian.net/browse/KAN-30) | Gestion utilisateurs délégués (admin partenaire) | 🔄 **En cours de revue** | S3 → S4 *(carryover)* | PR Dev 3 ouverte en S3, non mergée à clôture sprint → carryover S4 actif |
| [KAN-31](https://projet-num.atlassian.net/browse/KAN-31) | Front pages d'authentification (login, logout, erreurs) | ✅ Terminé | S2-S3 | Accessibilité validée |

## Incident matérialisé

Pendant cet Epic, l'incident **I-01** (token JWT validation intermittente) a été
matérialisé. Résolu en 3 jours sans débordement de sprint. Voir
[`../pilotage/incidents/I-01-jwt-clock-skew.md`](../pilotage/incidents/I-01-jwt-clock-skew.md).

## Critères d'acceptation Epic

- [x] Partenaire connecté en 1 click via IdP, droits récupérés
- [x] Single Log-Out fonctionne (déconnexion propagée IdP)
- [x] RBAC contrôle l'accès aux ressources protégées (testé)
- [x] Audit log opérationnel (toutes connexions tracées)
- [x] 0 vulnérabilité critique sur module auth (SAST + revue RSSI)
- [ ] Gestion utilisateurs délégués (KAN-30 — en revue ; carryover S3→S4, merge prévue mi-S4)

**5/6 critères atteints, le 6ème en revue (carryover).**

## Bilan de l'Epic

Cet Epic était le **plus risqué** initialement (R-01 à criticité 15). Trois facteurs
ont contribué à sa réussite :

1. **SPIKE-01 décidé en CoPil M+0, exécuté dès S1** — validation du flow OIDC + PKCE avec un mock Keycloak avant de toucher au Keycloak corporate. Quand l'équipe identité a déployé le realm partenaire en S1, l'équipe était prête.

2. **Mock IdP en dev** — décision prise en SPIKE-01 et qui s'est révélée indispensable : aucune dépendance au Keycloak corporate en dev, ce qui accélère les itérations et permet de simuler les cas d'erreur (IdP down, token invalide…).

3. **Revue RSSI précoce** — sollicitation du RSSI dès S2 pour valider l'approche. Cela a évité des allers-retours tardifs (R-06 mitigé en amont).

**Apprentissage** : sur les Epics à risque technique élevé, **investir dans des
spikes courts et précoces paie 10×**. Le SPIKE-01 a coûté 2 j et a fait gagner
probablement 1 semaine sur l'incident I-01 (résolu en 3 j plutôt qu'en 1 semaine
grâce à la connaissance préalable du flow).
