# Matrice RACI

> **R** = Responsable (exécute) · **A** = Accountable (rend des comptes) · **C** = Consulté · **I** = Informé

## RACI exhaustif

| Activité | Dev 3 | Dev 2 | Dev 1 | Sponsor | Métier | DSI Archi | RSSI | Compta | Support |
|---|---|---|---|---|---|---|---|---|---|
| **Cadrage initial** | C | C | **A/R** | C | C | C | I | I | I |
| **Charte projet** | C | C | **A/R** | **A** | C | I | I | I | I |
| **Architecture cible (C4, ADRs)** | C | **A/R** | C | I | I | **A** | C | I | I |
| **Modèle de données** | C | **A/R** | C | I | I | C | I | I | I |
| **Contrats OpenAPI** | **A/R** | C | C | I | C | C | I | I | I |
| **WBS / Planning / Budget** | C | C | **A/R** | **A** | I | I | I | I | I |
| **Registre des risques** | C | C | **A/R** | C | I | C | C | I | I |
| **Backlog & priorisation** | **A/R** (rotation PO) | C | C | C | C | I | I | I | I |
| **Quality Gates (DoR/DoD)** | C | **A/R** | C | I | I | I | I | I | I |
| **Tableau de bord KPI** | C | C | **A/R** | I | I | I | I | I | I |
| **Rapports d'étape & CoPil** | C | C | **A/R** | **A** | I | I | I | I | I |
| **SSO OIDC / RBAC** | C | **A/R** | C | I | I | C | **A** | I | I |
| **API Commandes + Support** | **A/R** | C | C | I | C | I | I | I | I |
| **Front Commandes / Factures** | C | C | **A/R** | I | C | I | I | I | I |
| **Facturation — PDF / Paiement stub** | **A/R** | C | C | I | **C** | I | I | **C** | I |
| **Notifications / i18n** | C | C | **A/R** | I | C | I | I | I | I |
| **Accessibilité WCAG** | C | C | **A/R** | I | I | I | I | I | I |
| **Sécurité (SAST/DAST/SCA)** | C | **A/R** | C | I | I | C | **A** | I | I |
| **Pentest tiers** | C | **A/R** | C | **A** | I | C | **A** | I | I |
| **Tests de charge k6** | C | **A/R** | C | I | I | I | I | I | I |
| **RGPD** | C | C | **A/R** | I | I | C | C | I | I |
| **Runbook & astreinte** | C | **A/R** | C | I | I | C | C | I | **C** |
| **Formation support N1** | I | C | **A/R** | I | I | I | I | I | **A** |
| **MEP M+4 + Hypercare** | **A/R** | C | C | **A** | I | I | I | I | C |
| **Atelier OIDC** | I | **A/R** | C | I | I | I | I | I | I |
| **Atelier Facturation B2B** | **A/R** | I | C | I | C | I | I | **C** | I |
| **Atelier Accessibilité** | I | I | **A/R** | I | I | I | I | I | I |
| **Atelier Observabilité & SRE** | I | **A/R** | C | I | I | I | I | I | I |
| **Revues de code croisées** | **R** | **R** | **R** | I | I | I | I | I | I |
| **RETEX sprints (animation)** | **R** S2,5 | **R** S3,6 | **A/R** S1,4,7 | I | I | I | I | I | I |
| **Rapport collectif final + bilan KPI** | C | C | **A/R** | **A** | I | I | I | I | I |
| **Capitalisation & playbook équipe** | **R** | **R** | **A/R** | I | I | C | I | I | I |

## Rôles tournants par sprint

Bien que l'équipe soit petite (3), nous formalisons des rôles tournants par sprint
pour développer la polyvalence et limiter le bus factor (R-03 mitigé).

| Rôle | S0 | S1 | S2 | S3 | S4 | S5 | S6 | S7 |
|---|---|---|---|---|---|---|---|---|
| **Scrum Lead / PM** | Dev 1 | Dev 1 | Dev 3 | Dev 2 | Dev 1 | Dev 3 | Dev 2 | Dev 1 |
| **Product Owner** | Dev 1 | Dev 3 | Dev 2 | Dev 1 | Dev 3 | Dev 2 | Dev 1 | Dev 3 |
| **Tech Lead / Architecte** | Dev 2 | Dev 2 | Dev 1 | Dev 3 | Dev 2 | Dev 1 | Dev 3 | Dev 2 |

Note : S0 a une configuration spéciale (Dev 1 cumule Scrum Lead + PO) pour
permettre à l'équipe de poser solidement la gouvernance.

## Principes structurants

- **Personne n'est jamais seul** sur une activité majeure : chaque ligne a au moins un Accountable + un Responsable + au moins un Consulté.
- **La rotation des rôles** matérialise la polyvalence et le développement personnel de chaque membre.
- **Le sponsor est Accountable** sur les activités contractuelles (charte, budget, rapports, pentest, MEP) — il décide, l'équipe propose.
- **Le RSSI est Accountable** sur SSO et pentest — il a un droit de veto sécurité.
- **La compta est Consultée** sur facturation — apprentissage de I-02 : elle aurait dû être Consultée dès le cadrage, pas seulement en S5.
