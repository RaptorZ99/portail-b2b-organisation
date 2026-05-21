# Exigences fonctionnelles (FR)

Liste exhaustive des **61 FR documentés** (numérotation FR-001 à FR-082, avec
plages réservées pour évolutions v1.1+), classées par domaine. Les notations
[FR-XXX] sont reprises telles quelles dans les tickets Jira (en description) pour
la traçabilité.

## Authentification & sécurité (FR-001 à FR-009)

- **FR-001** Le système DOIT permettre l'authentification SSO via un IdP corporate
  conforme **OIDC** (Authorization Code Flow + PKCE).
- **FR-002** Le système DOIT supporter le **Single Log-Out** (RP-Initiated Logout OIDC)
  propageant la déconnexion à l'IdP.
- **FR-003** Le système DOIT expirer la session après **8 h d'inactivité** ; refresh
  token rotation activée.
- **FR-004** Le système DOIT chiffrer toutes les communications en TLS ≥ 1.2 et
  appliquer HSTS, CSP, X-Frame-Options, X-Content-Type-Options.
- **FR-005** Le système DOIT journaliser chaque connexion / déconnexion (user, IP,
  user-agent, timestamp) avec rétention ≥ 12 mois.
- **FR-006** Le système DOIT supporter le passage d'identité via JWT signé (RS256)
  vers les services internes.
- **FR-007** Le système DOIT appliquer un rate limiting par IP + par user
  (cf. Redis).
- **FR-008** Le système DOIT auditer (audit log) toute opération admin (création /
  suppression / changement de rôle).
- **FR-009** Le système DOIT supporter CORS strict (allowlist origines partenaires).

## Commandes & support (FR-010 à FR-019)

- **FR-010** Le système DOIT afficher la liste des commandes d'un partenaire, paginée
  (≤ 50/page), triable par date / statut / montant.
- **FR-011** Le système DOIT permettre la consultation du détail d'une commande
  (statut, historique, contacts, livrables).
- **FR-012** Le système DOIT permettre la soumission d'une demande de support
  (type, priorité, description, pièces jointes ≤ 10 Mo, ≤ 5 fichiers).
- **FR-013** Le système DOIT permettre la relance d'une demande à partir de J+2 sans
  réponse.
- **FR-014** Le système DOIT notifier (in-app + email) le partenaire à chaque
  changement de statut significatif (configurable).
- **FR-015** Le système DOIT synchroniser les statuts commande depuis l'ERP (webhook
  ou pull périodique 15 min).
- **FR-016** Le système DOIT instrumenter le KPI "délai création → première réponse"
  (event sourcing) pour mesurer O-01.
- **FR-017** Le système DOIT permettre le filtrage par référence partenaire, période,
  statut, montant.
- **FR-018** Le système DOIT permettre l'export PDF d'une commande (bon de commande).
- **FR-019** Le système DOIT propager les changements de statut critique
  (livraison, annulation) en temps quasi-réel (≤ 30 s).

## Facturation (FR-020 à FR-029)

- **FR-020** Le système DOIT afficher la liste des factures du partenaire, filtrable
  par période / statut / montant.
- **FR-021** Le système DOIT générer un PDF de facture conforme aux mentions légales
  FR (article 289 CGI, n° TVA intracom, mentions auto-liquidation TVA UE si
  applicable, total HT / TTC, échéance, IBAN, n° SIRET émetteur) en < 3 s p95.
- **FR-022** Le système DOIT permettre le téléchargement du PDF (signed URL S3
  expirant 1 h).
- **FR-023** Le système DOIT exposer un statut de paiement par facture
  (Émise / À payer / En cours de règlement / Payée / En retard / Litige).
- **FR-024** Le système DOIT permettre l'export comptable CSV sur période
  sélectionnable (FEC en v1.1).
- **FR-025** Le système DOIT calculer automatiquement le statut "En retard" si
  date_échéance < now AND statut ≠ Payée.
- **FR-026** Le système DOIT synchroniser les factures depuis l'ERP (webhook ou pull
  périodique 1 h).
- **FR-027** Le système DOIT cacher les PDFs générés (S3 + signed URL réutilisée 24 h).
- **FR-028** Le système DOIT inclure un QR code de paiement (référence + IBAN) sur le
  PDF.
- **FR-029** Le système DOIT archiver les factures (rétention légale 10 ans côté ERP,
  cache portail 12 mois).

## Paiement (FR-030 à FR-039)

- **FR-030** Le système DOIT exposer un parcours de paiement (UI complète) sur une
  facture impayée.
- **FR-031** Le système DOIT garantir l'idempotence du paiement (clé technique
  Idempotency-Key + clé fonctionnelle invoice_id + amount).
- **FR-032** Le système DOIT journaliser chaque tentative de paiement (succès /
  échec) avec corrélation à la facture.
- **FR-033** Le système DOIT (v1.1+) intégrer un PSP réel (Stripe Connect / Adyen) —
  **out of scope v1**, mais l'adapter pattern est en place.
- **FR-034** Le système DOIT déclencher une notification email post-paiement.
- **FR-035** Le système DOIT propager le statut "Payée" vers l'ERP (webhook ou queue).

## Profil & délégation (FR-040 à FR-049)

- **FR-040** Le système DOIT permettre à un partenaire admin d'inviter / révoquer
  des utilisateurs de son organisation.
- **FR-041** Le système DOIT supporter 4 rôles : `viewer`, `orders_manager`,
  `billing_manager`, `admin` (hérite tout).
- **FR-042** Le système DOIT révoquer les sessions actives d'un utilisateur révoqué
  en < 1 min.
- **FR-043** Le système DOIT permettre à un utilisateur de modifier ses préférences
  (langue, notifications, fuseau horaire).
- **FR-044** Le système DOIT supporter la fédération SCIM (provisioning initial des
  utilisateurs partenaires).

## Notifications (FR-050 à FR-059)

- **FR-050** Le système DOIT envoyer des notifications in-app (badge + liste) et
  email pour les événements clés.
- **FR-051** Le système DOIT permettre au partenaire de configurer ses préférences
  (canaux, fréquence) dans son profil.
- **FR-052** Le système DOIT supporter le canal SMS (v1.1+, hors scope v1).
- **FR-053** Le système DOIT envoyer des relances automatiques sur factures en retard
  (J+7, J+15 configurables).
- **FR-054** Le système DOIT garantir l'idempotence des notifications (clé par
  événement).

## Multilingue (FR-060 à FR-069)

- **FR-060** Le système DOIT supporter au minimum **FR et EN** (UI + emails) ;
  détection automatique (préférence profil > Accept-Language).
- **FR-061** Le système DOIT permettre le changement de langue à la volée (sélecteur
  header).
- **FR-062** Le système DOIT localiser les formats date, heure, devise.
- **FR-063** Le système DOIT supporter les caractères non-ASCII (UTF-8 partout).

## API & intégration SI (FR-070 à FR-079)

- **FR-070** Le système DOIT exposer une API REST versionnée (`/api/v1`) pour les
  ressources : commandes, factures, demandes, profil.
- **FR-071** Le système DOIT documenter l'API via **OpenAPI 3.x** publique aux
  partenaires (lecture).
- **FR-072** Le système DOIT synchroniser les données partenaires depuis le CRM
  (lecture périodique ou webhook) et les factures depuis l'ERP.
- **FR-073** Le système DOIT exposer une API publique sécurisée par clé d'accès pour
  les intégrateurs partenaires (v1.1+).
- **FR-074** Le système DOIT supporter la pagination par curseur opaque
  (`?limit=50&cursor=...`).
- **FR-075** Le système DOIT retourner les erreurs au format RFC 7807 (Problem
  Details).
- **FR-076** Le système DOIT supporter le filtrage et le tri sur tous les endpoints
  de listing.
- **FR-077** Le système DOIT exposer un endpoint `/health` (liveness + readiness).
- **FR-078** Le système DOIT exposer un endpoint `/metrics` (format Prometheus).

## Observabilité (FR-080 à FR-082)

- **FR-080** Le système DOIT exposer des **logs structurés** (JSON) avec corrélation
  (request-id, trace-id, span-id).
- **FR-081** Le système DOIT exposer des **métriques applicatives** (latence p50/p95,
  erreurs, throughput) consommables par Prometheus / équivalent.
- **FR-082** Le système DOIT alerter sur les **erreurs critiques** (5xx > seuil,
  latence p95 dégradée, IdP down) via canal opérationnel (PagerDuty / équivalent).

## Statut de couverture à M+2,5

| Domaine | FR couverts en code (terminés) | En cours | À venir |
|---|---|---|---|
| Auth & sécurité | FR-001..009 (S2-S3) | – | – |
| Commandes & support | FR-010 (KAN-32 ✅), FR-016 (S3) | FR-011..014 (S4 en cours) | FR-015, 017, 018, 019 |
| Facturation | – | – | **FR-020..029 (S5)** |
| Paiement | – | – | FR-030..035 (S5, hors FR-033 v1.1+) |
| Profil & délégation | FR-041 (S3) | FR-040, 042 (S3 en revue) | FR-043, 044 |
| Notifications | – | – | FR-050..054 (S6, hors FR-052 v1.1+) |
| Multilingue | – | – | FR-060..063 (S6) |
| API & intégration | FR-070..078 (S1-S2-S3) | – | – (FR-073 v1.1+) |
| Observabilité | FR-080..082 (S1-S2) | – | – |

**Total documenté** : 61 FR (numérotation 001-082 avec plages réservées pour évolutions v1.1+).
**Statut M+2,5** : 24 terminés, 6 en cours, 29 à venir, 2 hors-v1 — soit ≈ 49 % couverts.
