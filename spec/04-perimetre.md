# Périmètre

## Périmètre v1 (à livrer pour M+4)

### In-scope

- **Authentification SSO (OIDC)** avec l'IdP corporate (Authorization Code Flow + PKCE,
  Single Log-Out). Cf. Epic E2.
- **Front partenaire** (catalogue, consultation commandes, suivi, formulaire support,
  liste demandes). Cf. Epics E3 et E5.
- **API B2B refondue** (REST versionnée, contrats OpenAPI 3.x publiés aux partenaires).
  Cf. Epic E1 et stories transverses.
- **Module facturation** : consultation, génération PDF conforme aux mentions légales
  FR (article 289 CGI), paiement marketplace en stub fonctionnel (intégration PSP
  réelle reportée v1.1). Cf. Epic E4.
- **Monitoring & observabilité de base** (logs structurés, métriques, alerting).
  Cf. Epic E1.
- **Documentation partenaires FR/EN**. Cf. Epic E5.
- **Conformité WCAG 2.1 AA** sur parcours critiques. Cf. Epic E5.
- **Conformité RGPD** (registre traitement, droit d'accès, droit à l'effacement,
  bandeau cookies). Cf. Epic E6.

### Out-of-scope (v1)

- **Application mobile native** iOS / Android — reportée v2 (post-MEP)
- **Marketplace de paiement multi-PSP avancée** — v1 utilise un stub fonctionnel,
  l'intégration Stripe Connect / Adyen for Platforms est planifiée v1.1
- **Migration intégrale des données pré-2023** — gérée en différé via SCIM
- **Internationalisation au-delà du FR/EN** — v2+ selon adoption marché
- **Refonte ERP/CRM côté SI** — non concerné par le projet
- **Portail d'administration interne avancé** — reporté v1.1
- **Tableau de bord partenaire en accueil (widgets)** — reporté v1.1 suite incident
  I-02 (cf. CR-001, validé en CoPil M+2)

## Périmètre v1.1+ (post-MEP, planifié)

Pour mémoire et pour cadrer les attentes sponsor, voici ce qui est prévu mais hors
du périmètre M+4 :

- Intégration PSP réelle (Stripe Connect ou Adyen for Platforms)
- Dashboard partenaire (widgets accueil — reporté de v1)
- Export FEC (Fichier des Écritures Comptables) en plus du CSV
- Notifications push (in-app temps réel via WebSocket)
- Multi-language au-delà FR/EN (ES, DE selon demande)
- API publique avec quotas et clés d'accès pour intégrateurs partenaires

## Évolutions du périmètre depuis M+0

| Date | CR | Décision | Impact | Validé en |
|---|---|---|---|---|
| 2026-07-15 | **CR-001** | "Dashboard partenaire" reporté de Could-v1 à Won't-v1 | Libère ~8 points de charge sur S6, permet de sécuriser la conformité légale facturation | CoPil M+2 (fin S3) |

Le processus de Change Request est documenté dans `plan/06-gouvernance-rituels.md`.
