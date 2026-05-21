# AT-01 — Atelier "OIDC en pratique"

**Date** : jeudi 9 juillet 2026, 14h00 — 15h30
**Durée** : 90 minutes
**Animateur** : Dev 2
**Participants** : Dev 3, Dev 2, Dev 1 (présence 100 %)
**Ticket Jira** : [KAN-58](https://projet-num.atlassian.net/browse/KAN-58) (Task) ·
parent [KAN-49](https://projet-num.atlassian.net/browse/KAN-49) (Story 4 ateliers)

## Objectif

Montée en compétence collective sur **OIDC + PKCE + SLO** pour préparer
l'implémentation de l'Epic E2 et faciliter la résolution éventuelle d'incidents
liés à l'auth.

## Programme

### 1. Théorie (30 min)

- Différence Authentication vs Authorization
- Flows OAuth 2.0 : Authorization Code (recommandé), Implicit (deprecated), Client Credentials (M2M)
- Pourquoi PKCE (RFC 7636) : protection contre l'interception du code
- Anatomie d'un JWT (header, payload, signature, claims standards : `iss`, `sub`, `aud`, `exp`, `iat`, `nbf`, `nonce`)
- Single Log-Out OIDC : RP-Initiated Logout vs Back-Channel

### 2. Hands-on (45 min)

Configuration d'un client OIDC sur Keycloak local :

- Création d'un realm `partners`
- Création d'un client `portail-b2b`
- Configuration du flow Authorization Code + PKCE
- Récupération du token via curl + jwt.io
- Vérification de la signature avec la clé publique de l'IdP
- Test du Single Log-Out

### 3. Q/R + quiz (15 min)

10 questions QCM sur les concepts clés.

## Résultats

### Présence

| Membre | Présent ? | Engagement |
|---|---|---|
| Dev 3 | ✅ | Très actif, beaucoup de questions |
| Dev 2 | ✅ (animateur) | Préparation excellente |
| Dev 1 | ✅ | Engagé, prises de notes denses |

**Présence totale : 100 %** (cible ≥ 80 % atteinte).

### Quiz post-atelier

10 questions QCM. Résultats :

- Dev 3 : 9 / 10
- Dev 1 : 9 / 10
- Dev 2 : (animateur, non testé)
- **Moyenne participants : 90 %** (cible ≥ 80 % atteinte)

Question manquée par les deux : *"Quelle est la différence entre Back-Channel Logout et RP-Initiated Logout en OIDC ?"* — point à clarifier en suivi.

### Support de l'atelier

Publié sur Confluence (page *AT-01 OIDC en pratique*) avec :

- Slides théoriques (15 slides)
- Code source du POC hands-on (commit `feat/atelier-oidc` sur Git)
- Liste des sources de référence
- Quiz + corrigé

## RETEX de l'atelier

### Plus

- **Hands-on très apprécié** — selon Dev 3 : *"C'est en configurant le realm Keycloak que j'ai vraiment compris PKCE."*
- **Le format 30 min théorie / 45 min pratique / 15 min Q/R** est équilibré.
- **L'atelier a anticipé l'incident I-01** : 2 semaines plus tard quand le clock skew est apparu, l'équipe avait le bon réflexe (regarder les claims `exp` et `iat`).

### Delta

- **Manque un peu de temps pour les cas avancés** (refresh token rotation, back-channel logout). À prévoir dans un atelier *"AT-04 OIDC avancé"* en v2.
- **Le quiz pourrait inclure 2 questions hands-on** (pas seulement QCM).

## Sources utilisées (pour le support)

- RFC 6749 *The OAuth 2.0 Authorization Framework* (EN)
- RFC 7519 *JSON Web Token (JWT)* (EN)
- RFC 7636 *Proof Key for Code Exchange* (EN)
- RFC 8252 *OAuth 2.0 for Native Apps* (EN)
- *OAuth 2 in Action* — Justin Richer & Antonio Sanso, Manning (EN)
- Keycloak Server Administration Guide (EN)
- Auth0 Engineering Blog — sélection d'articles (EN)

## Impact mesuré

**Avant atelier (mesure RETEX S2)** :

- OIDC compétence Dev 3 : niveau 1 (notion)
- OIDC compétence Dev 2 : niveau 2 (autonome)
- OIDC compétence Dev 1 : niveau 1 (notion)

**Après atelier + résolution I-01 (mesure RETEX S3)** :

- OIDC compétence Dev 3 : niveau **3** (expert) — **+2 niveaux**
- OIDC compétence Dev 2 : niveau **3** (expert) — **+1 niveau** (animation = formation pour le formateur)
- OIDC compétence Dev 1 : niveau **2** (autonome) — **+1 niveau**

**Résultat** : 4 niveaux gagnés au total sur la matrice compétences.

## Prochain atelier

**AT-02 *Facturation B2B & conformité légale FR*** — jeudi 30 juillet 2026
(premier jour du sprint S5), animé par Dev 3. Préparation accélérée suite à
l'incident I-02.
Voir [`AT-02-facturation-b2b.md`](./AT-02-facturation-b2b.md).
