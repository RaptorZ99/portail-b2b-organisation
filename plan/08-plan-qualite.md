# Plan qualité

La qualité, dans notre projet, n'est pas un livrable distinct : c'est une exigence
permanente, intégrée à chaque étape du cycle de vie d'une story.

## Definition of Ready (DoR)

Avant qu'une story entre en sprint, six conditions doivent être réunies. Si une
seule manque, la story reste dans la colonne "Backlog" et n'est pas tirée.

1. **User story formulée** au format "En tant que … je veux … afin de …"
2. **≥ 1 critère d'acceptation** explicite, formulé en Gherkin (Given/When/Then)
3. **Estimation Fibonacci** (1, 2, 3, 5, 8, 13). Au-delà de 13, découpage obligatoire
   en sprint planning.
4. **Dépendances identifiées** via les Jira issue links (Blocks / Is Blocked By /
   Relates to)
5. **Assignable** : la compétence existe dans l'équipe, ou un plan de formation est
   déclenché en amont
6. **Petite** : ≤ 8 points. Au-delà, on découpe.

**Taux de DoR à l'entrée sprint** : SC-032 vise ≥ 90 %. À M+2,5, nous sommes à
**94 %**.

## Definition of Done (DoD)

Pour qu'une story passe au statut "Terminé" (et soit comptée dans la vélocité), six
conditions doivent être satisfaites.

1. **Critères d'acceptation validés** un par un (checkbox DoD dans le ticket Jira)
2. **Documentation à jour** (Confluence + README du module concerné)
3. **Peer review effectuée** par au moins un membre ≠ owner, commentaires consignés
4. **Tests passants** (selon nature du livrable) :
   - Story de code : tests unitaires + intégration verts en CI
   - Story de doc : relecture pair-à-pair
   - Story de KPI : dashboard à jour
5. **Démontrable en Sprint Review** : le owner doit pouvoir montrer le résultat à un
   stakeholder
6. **Pas de régression** sur les indicateurs qualité du tableau de bord (couverture
   tests, défauts, accessibilité)

## Quality Gates par jalon

Au-delà des DoR/DoD au niveau story, chaque jalon a son **Go/No-Go**.

### M+1 (Fondations)

- Architecture publiée et validée en revue (DSI Archi)
- CI/CD opérationnelle (pipeline vert sur main)
- 3 environnements (dev / staging / prod) accessibles
- 4 spikes terminés avec ADRs publiées

**Statut M+2,5** : ✅ Validé en CoPil M+1.

### M+2 (SSO)

- Parcours SSO end-to-end fonctionnel sur staging
- Single Log-Out testé
- RBAC 4 rôles opérationnel
- Couverture tests ≥ 60 %
- 0 vulnérabilité critique sur module auth (SAST)

**Statut M+2,5** : ✅ Validé en Sprint Review S3 + démo sponsor.

### M+3 (Facturation)

- API Factures fonctionnelle
- PDF généré conforme (revue compta validée)
- Paiement stub opérationnel + idempotence testée
- Couverture tests ≥ 65 %

### M+4 (MEP)

Liste exhaustive du Go/No-Go (cf. KAN-45) :

- Tests E2E parcours critiques : 100 % verts
- Pentest tiers : 0 vulnérabilité critique/élevée non corrigée
- Accessibilité WCAG 2.1 AA : 0 erreur critique axe-core
- Performance k6 : p95 API ≤ 200 ms
- Runbook + dry-run incident réalisés
- Formation support N1 (quiz ≥ 80 %)
- Documentation partenaires FR/EN publiée
- Plan de bascule + procédure rollback validés
- Conformité RGPD validée par DPO
- Couverture tests ≥ 70 %

## Politique de PR review

Toute Pull Request passe par :

1. **CI automatique** : lint, types, tests unitaires, SAST, SCA, build → tous au vert
2. **Au moins 1 reviewer ≠ auteur** (politique de la branche `main` protégée)
3. **Checklist review** :
   - Lisibilité (nommage, structure)
   - Tests (couverture suffisante, edge cases couverts)
   - Sécurité (validation inputs, pas de leak, pas de hard-coded secrets)
   - Performance (pas de N+1 query, pagination respectée)
   - Accessibilité (si front)
4. **Commentaires** consignés dans la PR
5. **Merge** : squash + message conventionnel (`feat:`, `fix:`, `chore:`)

**Métrique review time médian** suivie : cible < 24 h. À M+2,5 = 8 h médian
(amélioration continue depuis 18 h en S1).

## Couverture des tests

| Niveau | Tech | Cible | Mesuré S3 |
|---|---|---|---|
| Unitaire | Vitest | ≥ 70 % | 68 % |
| Intégration API | Supertest | ≥ 80 % parcours critiques | 75 % |
| E2E | Playwright | 100 % parcours critiques | 60 % (S2-S3 OK, S4 en cours) |
| Charge | k6 | Scénarios pic 100 users concurrents | À faire S6 |

## Sécurité dans le cycle de dev

| Étape | Outil | Bloquant ? |
|---|---|---|
| Pre-commit | Husky + lint-staged | Lint + types |
| PR opening | GitHub Actions | Lint, types, tests, SAST (Semgrep) |
| Daily | OWASP ZAP sur staging | Alertes Slack |
| Hebdo | Trivy scan images | Alertes Slack |
| Mensuel | Snyk scan dépendances | Alertes Slack |
| Pré-MEP | Pentest tiers boîte grise | Bloquant si critique/élevée |

## Accessibilité dans le cycle de dev

| Étape | Outil | Bloquant ? |
|---|---|---|
| CI | axe-core sur pages clés | Bloquant si critique/sérieux |
| Mensuel | Audit manuel (lecteur d'écran) | Plan d'action |
| Pré-MEP | Audit RGAA externe (optionnel) | Avis consultatif |

## RGPD dans le cycle de dev

- Privacy by design : audit du data flow à chaque nouvelle feature avec PII
- Registre des traitements tenu à jour (Confluence)
- Endpoints "Droit d'accès" et "Droit à l'effacement" testés systématiquement
- DPO consulté avant toute évolution data structurante

## Tableau de bord qualité

Toutes ces métriques alimentent un **tableau de bord qualité Grafana** consulté en
Daily du lundi par toute l'équipe. Cf. `pilotage/kpi-tableau-de-bord.md`.
