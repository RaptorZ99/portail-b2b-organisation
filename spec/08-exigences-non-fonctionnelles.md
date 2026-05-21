# Exigences non-fonctionnelles (NFR)

Les NFR définissent les **qualités** que le système doit avoir au-delà du
fonctionnel. Elles sont chiffrées et mesurables.

## NFR-001 — Performance

- **p95 latence API ≤ 200 ms** (hors génération PDF qui a son SLO propre ≤ 3 s)
- **p99 latence API ≤ 500 ms**
- **LCP front ≤ 2,5 s**, **TTI front ≤ 3 s**
- **Throughput** : 100 req/s soutenu, pic 500 req/s

**Validation** : tests de charge k6 (KAN-44) prévus S5-S6 ; monitoring continu via
Prometheus + Grafana (en place depuis S1).

## NFR-002 — Disponibilité

- **SLA portail ≥ 99,5 %** (≈ 3,6 h downtime max / mois post-MEP)
- **RTO ≤ 4 h**, **RPO ≤ 1 h** (sauvegardes incrémentales)

**Validation** : runbook (KAN-46) + procédure d'astreinte + dry-run S7. Dashboard
SLA en place dès la MEP.

## NFR-003 — Capacité

- Supporter **1 200 partenaires actifs** (baseline) avec croissance +30 % / an
- **100 utilisateurs concurrents** max (pic mois 1 post-MEP)
- DB sizing : 100 GB initiaux, croissance ~20 GB / an

## NFR-004 — Sécurité

- Conformité **OWASP Top 10** validée par pentest tiers boîte grise avant MEP
  (KAN-43)
- Conformité **RGPD** (cf. spec/05 contraintes)
- **0 vulnérabilité critique ou élevée** tolérée à la MEP
- SAST + DAST + SCA bloquants en CI (KAN-42, en place depuis S2)
- SBOM (CycloneDX) généré à chaque release
- Secrets gérés via Vault / Sealed Secrets (pas dans le code)

## NFR-005 — Accessibilité

- Conformité **WCAG 2.1 AA** sur les parcours critiques (connexion, commandes,
  factures, support)
- Navigation 100 % au clavier
- Lecteur d'écran (NVDA / VoiceOver) testé manuellement
- Contraste AA (≥ 4,5:1 texte normal, ≥ 3:1 texte large)
- axe-core bloquant en CI sur 0 erreur critique/sérieux

## NFR-006 — Maintenabilité

- **Couverture tests ≥ 70 %** (unitaires + intégration sur parcours critiques)
- Documentation OpenAPI publiée et à jour
- Politique de PR review systématique (≥ 1 reviewer ≠ auteur)
- ADRs documentés pour toute décision technique structurante

## NFR-007 — Réversibilité / portabilité

- Exports CSV / JSON disponibles sur toutes les ressources lisibles par le partenaire
- Pas de lock-in propriétaire fort (stack standard k8s + PostgreSQL + Redis + S3)
- Données partenaire exportables intégralement (droit RGPD)

## NFR-008 — Conformité légale

- **Article 289 CGI** : mentions légales facturation FR validées par compta
- **CNIL** : registre des traitements + bandeau cookies + politique de confidentialité
- **RGPD** : droit d'accès, droit à l'effacement, portabilité, consentement explicite

## Tableau de suivi NFR à M+2,5

| NFR | Cible | Mesure actuelle | Statut |
|---|---|---|---|
| 001 Performance p95 API | ≤ 200 ms | 178 ms (mesure POC sur /me + /orders) | 🟢 |
| 001 Performance LCP | ≤ 2,5 s | 2,1 s (Lighthouse staging) | 🟢 |
| 002 Disponibilité staging | 99 % | 99,4 % (suivi 30 derniers jours) | 🟢 |
| 004 Vulnérabilités critiques SAST | 0 | 0 | 🟢 |
| 004 Vulnérabilités élevées SAST | 0 | 0 | 🟢 |
| 005 Erreurs axe-core critiques | 0 | 0 (pages auth + accueil testées) | 🟢 |
| 006 Couverture tests | ≥ 70 % | 68 % (S3, +12 pts vs S2) | 🟡 (trajectoire OK) |

Le tableau de bord complet est dans `pilotage/kpi-tableau-de-bord.md`.
