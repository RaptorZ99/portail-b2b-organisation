# Choix méthodologique : Scrum avec phase-gate macro

## La décision

Nous avons choisi un **modèle Scrum hybridé d'un phase-gate macro** : un **squelette en jalons forts** pour cadrer le temps et l'exigence sponsor, et un **moteur Scrum standard** (sprints, rôles, rituels, artefacts) à l'intérieur de chaque jalon. Les sprints sont natifs Jira (vue *Backlog*, sprint actif, burndown, vélocité), pas simulés par des labels.

Concrètement :

- **Macro** : jalons figés M+0 (Cadrage) → M+1 (Fondations) → M+2 (SSO) → M+3 (Facturation) → **M+4 (MEP)** → M+5 (RETEX & Capitalisation).
- **Micro** : sprints Scrum de **2 semaines** (S0 à S7 + S8 RETEX/Capitalisation), board Scrum avec **limite WIP = 2 par membre** dans la colonne *En cours*, backlog priorisé MoSCoW, rituels Scrum standard (Daily, Planning, Refinement, Review, Retrospective).

## Pourquoi (preuves de prise en compte des spécificités)

Notre choix méthodologique n'est pas un dogme : c'est une décision argumentée contre les spécificités du contexte. Voici la matrice de décision construite en CoPil M+0 qui justifie chaque élément du choix.

| Spécificité projet | Implication méthodologique | Mécanisme retenu |
|---|---|---|
| **MEP M+4 figée** par le sponsor | Besoin de prévisibilité forte sur le temps | Jalons fixes, scope variable (MoSCoW) ; Change Request en CoPil pour tout glissement |
| **6 macro-périmètres** indépendants (auth, commandes, support, facturation, notif, UX/i18n) | Découpage en epics autonomes | Slicing vertical : chaque US livre une valeur démontrable de bout en bout |
| **Équipe de 3** (petit effectif) | Rituels Scrum à dimensionner | Daily 15' + 4 cérémonies essentielles + limite WIP=2 par membre |
| **Risque SSO** (dépendance IdP corporate) | Spike précoce indispensable | SPIKE-01 décidé en CoPil M+0, lancé dès le démarrage S1 (avant tout engagement applicatif) |
| **Risque PDF facturation** (conformité légale) | Vérification métier précoce | SPIKE-02 + revue compta en S2 *(✗ non tenue, cause I-02)* |
| **Pic de charge prévisible** (mois 1 post-MEP) | Tests de charge anticipés | k6 dès S6, monitoring continu |
| **Capitalisation post-MEP** (playbook équipe pour futurs projets DSI) | Clôture rigoureuse, transmission active | S8 dédié RETEX/Capitalisation + KAN-53/54/55 cadrés |
| **Conformité accessibilité** (WCAG 2.1 AA non négociable) | Pas négociable, ne peut pas être ajouté à la fin | axe-core en CI dès S1, atelier équipe S6 |
| **Sécurité forte** (B2B + paiement + RGPD) | OWASP Top 10 + pentest tiers obligatoires | SAST/DAST/SCA dès S2 + pentest S6 |

## Alternatives écartées (et pourquoi)

Voici les alternatives envisagées et écartées :

**Scrum pur sans phase-gate** — bon cadre itératif mais ne donne pas au sponsor de jalons macro de validation contractuelle. Sans M+0/M+1/M+2/M+3/M+4 figés, le suivi sponsor devient moins lisible et l'engagement MEP M+4 plus difficile à tenir.

**Kanban pur** — pas assez de cadrage temporel pour tenir M+4. Sans sprints, sans trajectoire (burnup), le risque de glissement scope est trop élevé. Et le sponsor attend des points d'étape réguliers, pas un flux continu opaque.

**Waterfall (cycle en V)** — incompatible avec l'incertitude technique (SSO, conformité légale PDF). Nous avons besoin d'apprendre en marchant, pas de tout spécifier en amont et découvrir au moment des tests qu'on s'est trompé.

**SAFe (Scaled Agile Framework)** — démesurément lourd pour 3 personnes. SAFe est conçu pour des trains de 50 à 125 personnes. Mauvaise échelle.

## Comment ça se traduit en pratique

Voici comment notre méthodologie se manifeste concrètement sur le terrain :

**Au démarrage de chaque sprint (lundi matin S1)** — Sprint Planning de 90 minutes : revue du sprint backlog candidat, validation capacité, engagement de l'équipe sur les stories qui entrent dans le sprint actif Jira. Sprint Goal écrit en une phrase.

**Pendant le sprint** — Daily à 09h30 (15 min stricts), board Scrum Jira consulté en direct (vue Sprint actif), mise à jour temps réel des statuts. WIP = 2/membre, jamais dépassé. Backlog Refinement le mercredi (60 min) : raffinage des stories des 1-2 prochains sprints, estimation Story Points en planning poker.

**À la fin du sprint (vendredi S2)** — Sprint Review (60 min) : démo aux stakeholders sur staging, feedback consigné. Puis RETEX en huis-clos équipe (45 min) : Start/Stop/Continue + plan d'action ≥ 1 amélioration intégrée au sprint suivant. **C'est ce rituel qui matérialise le mieux notre apprentissage continu.**

**À la fin de chaque jalon (mensuel)** — CoPil sponsor (60 min) : rapport d'étape 1 page synthétique + annexes KPI envoyé J-1, présentation, décisions, signature du PV.

**En continu** — Comité Risques le lundi (15 min), tableau de bord KPI mis à jour J+1 ouvré, alertes automatiques sur seuils.

## Artefacts Scrum mobilisés

| Artefact | Implémentation | Référence |
|---|---|---|
| **Product Backlog** | Liste hiérarchique Epic → Story → Task dans Jira (vue *Backlog*) | Jira `KAN` |
| **Sprint Backlog** | Sprint actif Jira (S4 — Commandes à M+2,5) | Jira sprint actif |
| **Story Points** | Champ natif Jira `Story point estimate`, échelle Fibonacci (1/2/3/5/8/13) | – |
| **Sprint Goal** | Écrit dans chaque sprint Jira (champ goal) | 9 sprints documentés (S0-S8) |
| **DoR / DoD** | Quality Gates non négociables sur chaque story | `plan/08-plan-qualite.md` |
| **Incrément** | Démontrable en Sprint Review sur staging | Sprint Reviews bi-hebdo |
| **Burndown / Vélocité** | Graphes générés automatiquement par Jira à la clôture sprint | Reports Jira |

## Synthèse

Nous avons construit une méthodologie qui **honore deux contraintes contradictoires à première vue** : la rigidité du calendrier sponsor (MEP M+4 non négociable) et l'incertitude inhérente aux choix techniques (intégration SSO, conformité légale, performance). Le squelette en jalons donne au sponsor la prévisibilité qu'il exige ; le moteur Scrum donne à l'équipe l'agilité dont elle a besoin pour apprendre et s'adapter.

Cette décision a tenu : à M+2,5, nous avons absorbé un incident projet majeur (I-02 — glissement facturation) **sans glisser sur la MEP**, en utilisant le levier MoSCoW (report de US6 en v1.1) prévu dès le cadrage. Les 4 sprints S0 à S3 sont clos avec leur burndown final, le sprint S4 est actif, et S5 à S7 sont déjà planifiés dans le backlog Jira.
