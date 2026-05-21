# Incident I-01 — JWT validation intermittente (clock skew)

**Date détection** : mardi 23 juin 2026, 10h47 (S2 semaine 1)
**Date résolution** : jeudi 25 juin 2026, 16h12 (durée : 3 j ouvrés)
**Type** : Technique
**Sévérité** : 2 (élevée — bloque les tests E2E SSO en staging)
**Owner** : Dev 2
**Risque associé** : R-01 (partiellement matérialisé)
**Ticket Jira de suivi** : commentaire détaillé sur [KAN-27](https://projet-num.atlassian.net/browse/KAN-27)
**Référence journal** : [KAN-51](https://projet-num.atlassian.net/browse/KAN-51)

## Contexte

Pendant le sprint S2, intégration du flow OIDC sur Keycloak (cf. SPIKE-01, KAN-56). Après le déploiement initial sur staging, environ **7 % des requêtes authentifiées échouent avec `Invalid token : signature verification failed`**, même quand le token semble valide en inspection visuelle (jwt.io).

La reproduction n'est pas systématique : ça marche 9 fois sur 10, ça plante 1 fois sur 10. Pas de pattern évident sur la requête, l'utilisateur, ou le moment.

## Symptômes observés

- Requêtes API échouent en 401 avec corps `{"type":"...","title":"Invalid token"}`
- Logs API : `JWT signature verification failed, exp=..., iat=..., now=...`
- Logs Keycloak : aucune anomalie côté IdP — le token a bien été émis et signé
- Reproduction : ~7 % des requêtes pendant les tests E2E Playwright

## Impact

- Tests E2E E-S2 ouverts impossibles à fiabiliser (CI bloquante en sortie)
- Démo SSO interne du jeudi 25 juin reportée d'un jour
- Risque de glissement sur le jalon **M+2** (SSO clos prévu fin S3 le 15/07) — heureusement absorbé

## Options examinées

### Option A — Désactiver la validation `exp` côté API

- **Sources (EN)** : RFC 7519 *JSON Web Token (JWT)* §4.1.4 (exp claim) — datatracker.ietf.org
- **Sources (EN)** : OWASP ASVS 4.0 §3.4 (JWT controls) — owasp.org/asvs
- **Pour** : résout immédiatement le symptôme
- **Contre** : **brèche sécurité grave** — permet le replay de tokens expirés
- **Décision** : **rejeté** (RSSI catégorique en revue express)

### Option B — Augmenter la tolérance `clockSkew` côté API

- **Sources (EN)** : Keycloak Server Admin Guide — *Token clock skew* — keycloak.org/docs
- **Sources (EN)** : Auth0 Engineering Blog — *Handle JWT clock skew in production*
- **Pour** : solution standard, peu intrusive, recommandée par les guides
- **Contre** : masque potentiellement un autre problème (NTP désynchronisé)
- **Pour aussi** : 30 secondes de tolérance n'ouvrent pas de fenêtre d'attaque pratique (replay impossible sans accès au token)

### Option C — Synchroniser les serveurs NTP (cluster k8s + IdP)

- **Sources (EN)** : NIST IR 8323 *Time Synchronization in Cloud Environments*
- **Sources (EN)** : Kubernetes Documentation — *Time synchronization in pods*
- **Pour** : traite la **cause racine** (drift d'horloge)
- **Contre** : nécessite l'intervention de l'équipe DevOps DSI (lead time)
- **Pour aussi** : amélioration permanente de toute l'infra

## Décision retenue

**Option C en cause racine + Option B en filet de sécurité.**

Dev 2 a investigué et découvert que **3 pods sur 5 du cluster staging avaient un drift d'horloge de 15 à 45 secondes** par rapport à l'IdP. C'est typiquement le cas quand NTP n'est pas configuré au pod-level. Correction de la cause (NTP) + ajout d'un filet de 30 secondes en `clockSkew` au cas où un pod ait à nouveau un petit drift.

## Mise en œuvre

| Action | Owner | Deadline | Statut |
|---|---|---|---|
| Demande NTP au DevOps DSI (configurer NTP sur tous les pods staging + prod) | Dev 2 | mercredi soir | ✅ Fait mercredi 16h45 |
| Ajout `clockSkew: 30s` dans la config `openid-client` côté API | Dev 2 | jeudi midi | ✅ Fait jeudi 11h22 |
| Vérification taux d'erreur < 0,1 % sur 24 h | Dev 3 | vendredi | ✅ 0,0 % sur 24 h post-correction |
| Ajout métrique "JWT validation errors" dans Grafana | Dev 2 | vendredi | ✅ Dashboard auth enrichi |
| Alerting si > 1 % erreur sur 5 min | Dev 2 | vendredi | ✅ Alertmanager configuré |

## Mesures de mitigation préventives

1. **Métrique Grafana "JWT validation errors"** ajoutée au dashboard auth — toute anomalie future sera détectée en quelques minutes.
2. **Alerting Slack** si > 1 % d'erreur sur 5 min.
3. **Section "JWT validation failures"** ajoutée au runbook (à finaliser S7) — top 3 scénarios : clock skew, mauvaise clé publique, token révoqué.
4. **Checklist déploiement** mise à jour : *"Vérifier sync NTP avant déploiement"* (intégré au plan de bascule MEP).

## RETEX intégré (au RETEX Sprint S2)

**Plus** :

- **Résolution rapide (3 j)** grâce au pair-programming Dev 2 + Dev 3 dès la détection.
- **Sources de qualité** : 4 sources EN de référence consultées (RFC, OWASP, Keycloak, Auth0). Décision argumentée.
- **Refus de la solution facile (Option A)** validé par revue RSSI express en 15 min — montre que le processus sécurité fonctionne même en urgence.

**Delta** :

- **Sync NTP** aurait dû être vérifié dès le déploiement initial du cluster staging. Action ajoutée à la checklist déploiement.
- **Le test E2E a été le détecteur** — heureusement, mais sans monitoring proactif sur le taux d'erreur JWT avant l'incident. Corrigé désormais.

**Apprentissages formalisés** :

- *"Toujours configurer NTP au niveau pod, pas seulement node"* → ajouté au runbook futur (KAN-46).
- *"Pour les erreurs intermittentes, regarder l'horloge avant tout"* → ajouté aux réflexes de l'équipe Comité Risques.

## Sources consultées (4 sources EN)

- RFC 7519 *JSON Web Token (JWT)* §4.1.4 — IETF
- OWASP ASVS 4.0 §3.4 — JWT controls
- Keycloak Server Admin Guide — *Token clock skew*
- Auth0 Engineering Blog — *Handle JWT clock skew in production*
- NIST IR 8323 *Time Synchronization in Cloud Environments*

## Impact final

- **Temps perdu** : ~3 j × 1 ETP (Dev 2 principalement) = ~1,5 k€ de charge
- **Glissement projet** : aucun (sprint S2 a livré 64 pts sur 62 engagés)
- **Apprentissage net** : équipe monte d'un niveau sur OIDC + NTP + observabilité

**Bilan** : incident géré efficacement. Le RSSI l'a souligné en CoPil M+2.
