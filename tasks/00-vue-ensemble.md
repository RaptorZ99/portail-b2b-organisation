# WBS — Vue d'ensemble

Le Work Breakdown Structure est instancié dans **Jira** (projet `projet-num`, clé
`KAN`). Ce dossier en présente la version narrative : un fichier par Epic,
expliquant son périmètre, son owner, ses stories principales, son état
d'avancement à M+2,5.

## URL backlog Jira

https://projet-num.atlassian.net/jira/software/projects/KAN/boards/1

## Synthèse des 9 Epics

| Epic | Titre | Owner | Sprints | Estimation | Statut M+2,5 |
|---|---|---|---|---|---|
| **E0** | Cadrage, Gouvernance & Pilotage | Dev 1 | S0 + continu | ~80 pts | 🔄 En cours (continu) |
| **E1** | Fondations Architecture & DevOps | Dev 2 | S1 | ~50 pts | ✅ Terminé |
| **E2** | Authentification SSO & RBAC | Dev 2 | S1–S3 | ~60 pts | ✅ Terminé |
| **E3** | Commandes & Support (API + Front) | Dev 3 | S3–S4 | ~70 pts | 🔄 En cours |
| **E4** | Facturation (lecture, PDF, paiement stub) | Dev 3 | S5 | ~65 pts | ⏳ À venir (S5) |
| **E5** | Notifications, i18n & UX/Accessibilité | Dev 1 | S6 | ~45 pts | ⏳ À venir (S6) |
| **E6** | Qualité, Sécurité & Performance | Dev 2 | S1–S7 (continu) | ~55 pts | 🔄 En cours |
| **E7** | Stabilisation, MEP & Hypercare | Dev 3 | S7 | ~40 pts | ⏳ À venir (S7) |
| **E8** | RETEX & Montée en compétences | Dev 1 | continu | ~50 pts | 🔄 En cours (continu) |

**Charge totale** : ≈ 515 points · **Capacité totale** : ~600 points (3 × 25 pts/sprint × 8 sprints delivery S0-S7 ; S8 réservé clôture/RETEX) · **Marge** : ~15 %

## Répartition équitable et thématique

L'équipe de 3 a réparti les 9 Epics par **3 Epics chacun**, selon le profil
dominant. Cette répartition a tenu à M+2,5.

| Membre | Profil dominant | Epics owner | Stories en propre |
|---|---|---|---|
| **Dev 3** | Backend / API / Métier / E2E | E3 (Commandes), E4 (Facturation), E7 (MEP/Hypercare) | ~14 |
| **Dev 2** | Architecture / DevOps / Sécurité / SRE | E1 (Fondations), E2 (SSO/RBAC), E6 (Qualité/Sécu) | ~12 |
| **Dev 1** | PM / Pilotage / UX / Animation | E0 (Cadrage), E5 (Notif/UX/A11Y), E8 (RETEX & Formation) | ~16 |

Note : les développeurs sont désignés Dev 1 / Dev 2 / Dev 3 dans
l'ensemble des artefacts du projet (rapport, dossier `organisation/`,
backlog Jira) — la nomenclature est uniforme. Les comptes Jira techniques
sont mappés aux mêmes identifiants.

## État global du backlog Jira à M+2,5

| Statut | Nombre de tickets | % | Notes |
|---|---|---|---|
| **À faire** | 22 | 36 % | Sprint S4 planifié + stories S5-S7 + KAN-41 reporté (wont-v1) |
| **En cours** | 11 | 18 % | Transverses E0/E6/E8 dans S4 actif + 4 epics actives |
| **En cours de revue** | 2 | 3 % | PR KAN-30 (Délégués) prolongée S3→S4 + PR KAN-33 (API Support) ouverte lundi soir 27/07 |
| **Terminé** | 26 | 42 % | Stories S0-S3 + KAN-32 API Commandes mergée lundi sem 2 S4 + ateliers + CR-001 + 3 PV CoPil |

> Les **chiffres exacts** sont consultables en temps réel sur Jira via le board
> Scrum filtré par statut.

## Notes de lecture

- Chaque fichier Epic ci-dessous reprend les **stories majeures** et leur état.
- Le ticket Jira est référencé par sa **clé KAN-X** pour traçabilité directe.
- Les tickets **désassignés** (sans owner) sont marqués `(unassigned)` — il s'agit de stories des sprints futurs (S5+) non encore attribuées en Sprint Planning.

## Fichiers détaillés par Epic

- `E0-cadrage-gouvernance.md`
- `E1-fondations-architecture.md`
- `E2-sso-rbac.md`
- `E3-commandes-support.md`
- `E4-facturation.md`
- `E5-notifications-ux.md`
- `E6-qualite-securite.md`
- `E7-mep-hypercare.md`
- `E8-retex-formation.md`
