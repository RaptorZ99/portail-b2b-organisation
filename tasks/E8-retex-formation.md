# Epic E8 — RETEX & Montée en compétences

**Ticket Jira parent** : [KAN-15](https://projet-num.atlassian.net/browse/KAN-15)
**Owner** : Dev 1
**Sprints** : continu S0 → S8
**Estimation totale** : ~50 points
**Statut M+2,5** : 🔄 **EN COURS** (continu)

## Objectif

Organiser les **RETEX par sprint**, les **ateliers techniques mensuels**, les
**revues de code croisées**, le **plan de formation individuel**, le **journal
d'incidents**, ainsi que la **clôture projet** (rapport final v2 post-MEP, bilan
KPI projet, capitalisation et playbook équipe). Mesurer l'impact de la
collaboration sur les indicateurs qualité.

## Stories

| Ticket | Titre | Statut | Notes |
|---|---|---|---|
| [KAN-48](https://projet-num.atlassian.net/browse/KAN-48) | RETEX par sprint (Start/Stop/Continue) | 🔄 En cours | 3 RETEX réalisés (S1, S2, S3) |
| [KAN-49](https://projet-num.atlassian.net/browse/KAN-49) | 4 ateliers techniques mensuels | 🔄 En cours | AT-01 fait, AT-02 cette semaine |
| [KAN-50](https://projet-num.atlassian.net/browse/KAN-50) | Matrice compétences + plan formation | 🔄 En cours | Mise à jour mensuelle au CoPil |
| [KAN-51](https://projet-num.atlassian.net/browse/KAN-51) | Journal d'incidents (≥ 1 tech + ≥ 1 projet) | 🔄 En cours | I-01 et I-02 journalisés (objectif déjà atteint) |
| [KAN-52](https://projet-num.atlassian.net/browse/KAN-52) | RETEX projet final + Rapport collectif v2 | ⏳ À faire | S8 (M+5) |
| [KAN-53](https://projet-num.atlassian.net/browse/KAN-53) | Bilan KPI projet & analyse des écarts globaux | ⏳ À faire | S8 — Dev 1 |
| [KAN-54](https://projet-num.atlassian.net/browse/KAN-54) | Capitalisation apprentissages & playbook équipe | ⏳ À faire | S8 — Dev 2 |
| [KAN-55](https://projet-num.atlassian.net/browse/KAN-55) | RETEX MEP + clôture hypercare + passation RUN | ⏳ À faire | S8 — Dev 3 |

## Tasks (ateliers et SPIKE)

| Ticket | Titre | Statut | Notes |
|---|---|---|---|
| [KAN-58](https://projet-num.atlassian.net/browse/KAN-58) | AT-01 Atelier *OIDC en pratique* — animé Dev 2 | ✅ Terminé | M+1, présence 100 %, quiz 90 % |
| [KAN-67](https://projet-num.atlassian.net/browse/KAN-67) | AT-02 Atelier *Facturation B2B & légal FR* — animé Dev 3 | ⏳ À faire | Jeudi 30/07 (anticipé suite I-02) |
| [KAN-59](https://projet-num.atlassian.net/browse/KAN-59) | AT-03 Atelier *Accessibilité WCAG 2.1 AA* — animé Dev 1 | ⏳ À faire | M+3 |

## RETEX déjà réalisés

3 RETEX de sprint à M+2,5 :

- **RETEX S1** (17 juin 2026, fin S1) — score apprentissage 4,2 / 5 — focus daily trop long
- **RETEX S2** (1ᵉʳ juillet 2026, fin S2) — score 4,2 / 5 — focus communication compta
- **RETEX S3** (15 juillet 2026, fin S3 ; même jour que CoPil M+2) — score 4,5 / 5 — focus succès SSO + apprentissage I-01 + débriefing I-02 / CR-001

Détails dans `pilotage/retex/`.

## Matrice de compétences

État initial (M+0) vs état actuel (M+2,5) consultable dans
`pilotage/matrice-competences.md`. À mi-parcours : **+1 niveau moyen** sur les
compétences clés (OIDC, accessibilité), grâce aux ateliers et au pairing.

## Score impact

- **Score moyen RETEX "j'ai appris quelque chose ce sprint"** : 4,3 / 5 (cible ≥ 4)
- **Présence ateliers** : 100 % sur AT-01
- **Quiz post-atelier** : 90 % sur AT-01 (cible ≥ 80 %)
- **Plan d'action moyen mis en œuvre au sprint suivant** : 100 % (toutes les actions S1 ont été tenues en S2, idem S2→S3)

## Évolution des indicateurs qualité

| Indicateur | S1 | S2 | S3 | Δ |
|---|---|---|---|---|
| Couverture tests | 45 % | 56 % | **68 %** | +23 pts |
| Défauts critiques ouverts | 6 | 4 | **3** | −50 % |
| Défauts élevés ouverts | 12 | 9 | **7** | −42 % |
| Review time médian | 18 h | 12 h | **8 h** | −56 % |

**Lecture** : les ateliers techniques + RETEX + revues croisées ont un **effet
mesurable et positif** sur la qualité du code.

## Critères d'acceptation Epic

- [ ] 8 RETEX sprints (3/8 réalisés)
- [ ] 4 ateliers tenus (1/4 réalisés)
- [ ] Matrice compétences à jour à chaque CoPil (3/4 mises à jour)
- [ ] ≥ 1 incident technique journalisé (✅ I-01)
- [ ] ≥ 1 incident projet journalisé (✅ I-02)
- [ ] Rapport collectif final v2 livré (M+5)
- [ ] Bilan KPI projet & playbook équipe capitalisés (M+5)
- [ ] RETEX MEP + clôture hypercare formalisée (M+5)
