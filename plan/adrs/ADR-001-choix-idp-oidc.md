# ADR-001 — Choix IdP & flow OIDC

**Statut** : Accepted
**Date** : 2026-06-10 (fin S1, post SPIKE-01)
**Auteur principal** : Dev 2
**Consulté** : RSSI, DSI Architecte

## Contexte

Le projet implique un SSO partenaire B2B. Plusieurs flows et plusieurs IdP étaient
possibles. La sécurité B2B impose un standard maintenu et largement audité.

## Options examinées (SPIKE-01)

1. **OIDC Authorization Code Flow + PKCE** sur Keycloak corporate (DSI)
2. **SAML 2.0** sur Keycloak corporate
3. **OIDC Implicit Flow** (deprecated par OWASP)
4. **Custom token endpoint** maison

## Décision

**OIDC Authorization Code Flow + PKCE** sur Keycloak corporate.

**Pourquoi** :

- **Sécurité** : recommandé OWASP, RFC 6749 + RFC 7636 ; PKCE protège contre
  l'interception du code d'autorisation.
- **Maintien** : standard moderne, large adoption.
- **Compatibilité** : Keycloak supporte nativement et offre Single Log-Out.
- **Coût** : aucun coût additionnel (Keycloak corporate déjà déployé).

**Pourquoi pas SAML** : plus verbeux, plus difficile à débugger, moins adapté aux
applications web modernes (front SPA + API).

**Pourquoi pas Implicit Flow** : deprecated par OAuth 2.0 Security Best Current
Practice (RFC 8252). Risque de leak token dans l'URL.

**Pourquoi pas Custom** : reinvent the wheel, surface d'attaque inutile, dette
maintenance.

## Conséquences positives

- Sécurité conforme aux standards de l'industrie
- Single Log-Out natif (RP-Initiated Logout)
- Audit log côté IdP (en plus du nôtre)
- Migration facilitée si changement d'IdP plus tard (Azure AD, Okta) — protocoles
  standards

## Conséquences négatives

- Dépendance forte au Keycloak corporate (risque R-01)
- Configuration Keycloak réalm partenaire requiert l'équipe identité DSI (lead time)
- Plus de configuration côté API (RP) que pour un flow plus simple

## Mesures de mitigation

- Mock IdP en environnement de dev pour ne pas dépendre du Keycloak corporate
- Contrat de service IdP signé avec l'équipe identité
- Page de maintenance en fallback si IdP down (R-01 mitigé)

## Sources consultées (recherche FR/EN)

- RFC 6749 "The OAuth 2.0 Authorization Framework" (EN) — IETF
- RFC 7636 "Proof Key for Code Exchange by OAuth Public Clients" (EN) — IETF
- RFC 8252 "OAuth 2.0 for Native Apps" (EN) — IETF
- OWASP Application Security Verification Standard 4.0 — section 3 (EN) — OWASP
- Keycloak Server Administration Guide (EN)
- "OAuth 2 in Action" — Justin Richer & Antonio Sanso, Manning (EN)
- Auth0 Engineering Blog — articles PKCE et SLO (EN)

## Tickets Jira associés

- KAN-56 (SPIKE-01)
- KAN-27 (OIDC Authorization Code + PKCE)
- KAN-28 (Single Log-Out + refresh rotation)
- KAN-29 (RBAC)
