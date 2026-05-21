# Spécification — Refonte du Portail B2B

Ce dossier répond à la question : **QUOI livrer, pour qui, pourquoi**.

## Lecture séquentielle

| # | Fichier | Ce qu'il contient | À lire par |
|---|---|---|---|
| 01 | `01-contexte.md` | Pourquoi le projet existe, problématique sponsor, état actuel | Tout le monde |
| 02 | `02-vision-objectifs.md` | Vision produit + objectifs SMART chiffrés | Sponsor, PM |
| 03 | `03-parties-prenantes.md` | Cartographie pouvoir × intérêt, stratégie d'engagement | Sponsor, PM |
| 04 | `04-perimetre.md` | In-scope vs Out-of-scope v1, périmètre v1.1+ | Tous |
| 05 | `05-hypotheses-contraintes.md` | Hypothèses de cadrage, contraintes budgétaires/temporelles/légales | PM, Tech Lead |
| 06 | `06-user-stories.md` | 9 user stories priorisées (P1/P2/P3) avec critères d'acceptation | Tous |
| 07 | `07-exigences-fonctionnelles.md` | 61 FR documentés (auth, commandes, support, factures, paiement, notif, i18n, API, observabilité) | Dev, Tech Lead |
| 08 | `08-exigences-non-fonctionnelles.md` | 8 NFR (perf, dispo, sécurité, accessibilité, RGPD…) | Tech Lead, RSSI |
| 09 | `09-criteres-de-succes.md` | 17 SC mesurables (business, usage, qualité, projet) | Sponsor, PM |
| 10 | `10-modele-de-donnees.md` | 7 entités principales, relations, vue conceptuelle | Tech Lead |
| 11 | `11-edge-cases.md` | Cas limites prévus (IdP down, doubles paiements, lecteur d'écran…) | Dev, QA |

## Statut

Spec v1.0 figée en CoPil M+0 (2026-06-03, fin S0). Toute modification passe par un Change
Request formel (cf. plan `06-gouvernance-rituels.md`).

Un seul Change Request a été activé à ce jour : **CR-001 (post-incident I-02)** —
report de US6 "Dashboard partenaire" de Could-v1 à Won't-v1 pour libérer de la charge
sur la facturation. Validé en CoPil M+2.
