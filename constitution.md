# Constitution équipe — Refonte du Portail B2B

> **Équipe** : Dev 3 · Dev 2 · Dev 1
> **Version** : 1.0.0 · **Ratifiée** : 2026-05-19 (atelier préparatoire pré-S0) · **Dernière revue** : 2026-07-15 (CoPil M+2, fin S3)

Cette constitution **prévaut sur toute autre pratique** au sein du projet. Elle structure
la manière dont l'équipe cadre, planifie, coordonne, pilote, apprend et livre.

L'équipe l'a signée en CoPil M+0 et la passe en revue à chaque CoPil mensuel. À ce
jour (M+2), aucun amendement n'a été nécessaire ; la version reste 1.0.0.

---

## Principes fondamentaux

### I. Scrum avec phase-gate macro (NON NÉGOCIABLE)

Notre méthodologie marie un **squelette en jalons forts** (M+0 cadrage → M+1 fondations
→ M+2 SSO → M+3 facturation → **M+4 MEP**) à un **moteur Scrum natif Jira** à
l'intérieur de chaque jalon (sprints de 2 semaines, limite WIP = 2 tickets par
membre, backlog priorisé MoSCoW, Story Points en Fibonacci).

**Règles non négociables :**

- Les jalons macro et le chemin critique sont **figés** ; tout glissement passe en
 Comité de Pilotage avec analyse d'impact (coût, délai, qualité, risque).
- Limite WIP = **2 tickets par membre** en colonne "En cours". Au-delà, on termine
 avant de tirer.
- Aucun sprint ne se clôt sans **Sprint Review + RETEX**.
- Story Points dans le champ Jira natif (1/2/3/5/8/13), pas dans la description.

**Pourquoi** : le contexte (sponsor exigeant, MEP M+4 figée, budget cible) impose un
cadre prévisible. La nature itérative des composants (API, SSO, facturation) impose
de l'adaptabilité interne. La discipline Scrum native (Sprint Goal, burndown,
vélocité) donne au sponsor des indicateurs lisibles.

---

### II. Transparence & traçabilité totale (NON NÉGOCIABLE)

**Toute décision, toute action, tout écart est tracé** :

- **Jira** pour le backlog et les tickets (statut, owner, sprint, estimation,
 critères d'acceptation)
- **Confluence** pour la documentation, les PV, le runbook, les ADRs, les supports
 ateliers
- **Git** pour les artefacts versionnés (constitution, spec, plan, tasks)
- **Slack** `#proj-portail-b2b` pour la communication synchrone légère
- **Drive horodaté** pour les livrables projet

**Règles :**

- Aucune décision "off" : tout passe par un PV de réunion (modèle Confluence) ou un
 commentaire Jira horodaté.
- Chaque ticket Jira contient au minimum : description, critères d'acceptation,
 **Story Points** (champ Fibonacci natif), **priorité MoSCoW**, assignee (ou non
 — voir principe VII), epic parent, **sprint Scrum** assigné, labels.
- Tout livrable franchit un versionnement explicite (v0.1 draft, v1.0 figé, vX.Y
 amendement majeur).

**Pourquoi** : sans traçabilité, pas d'audit possible des écarts, pas de RETEX
honnête.

---

### III. Quality Gates DoR/DoD (NON NÉGOCIABLE)

Chaque story franchit deux portes formelles :

**Definition of Ready** (avant entrée sprint) :

1. Besoin formulé en user story
2. ≥ 1 critère d'acceptation (Gherkin)
3. Estimation Fibonacci (1/2/3/5/8/13)
4. Dépendances identifiées (Jira links)
5. Assignable (compétence présente ou plan de formation déclenché)
6. Petite (≤ 8 points ; sinon découpage)

**Definition of Done** (passage en "Terminé") :

1. Critères d'acceptation validés
2. Documentation à jour
3. Peer review effectuée (≥ 1 relecteur ≠ owner)
4. Tests passants (selon la nature du livrable)
5. Démontrable en Sprint Review
6. Pas de régression sur les indicateurs qualité

**Pourquoi** : pas de dette cachée, pas de "fait à 80 %".

---

### IV. Pilotage par indicateurs SPI/CPI/Agile

Nous pilotons **par la donnée**, pas par le ressenti.

**Indicateurs tenus à jour J+1 ouvré** :

- **Management** : SPI (Schedule Performance Index), CPI (Cost Performance Index),
 variance coût/délai, risques ouverts top 5.
- **Agile** : burndown sprint, burnup release, vélocité moyenne sur 3 sprints, lead
 time, cycle time, throughput.
- **Qualité** : couverture Quality Gates, défauts ouverts, score RETEX,
 couverture tests, indicateurs accessibilité, indicateurs sécurité.

**Seuils d'alerte non négociables** :

- SPI < 0,90 ou CPI < 0,90 → **alerte CoPil sous 48 h** + plan d'action correctif
 sous 5 jours ouvrés.
- Burndown au-dessus de la trajectoire idéale > 20 % en milieu de sprint → revue de
 scope immédiate.
- Risque qui bascule "élevé" (P × I ≥ 12) → plan de réponse activé sous 24 h.

**Pourquoi** : sans pilotage par la donnée, les écarts ne sont pas vus à temps.

---

### V. Apprentissage continu mesuré

L'équipe est traitée comme un système qui apprend.

**Rituels obligatoires** :

- **RETEX de sprint** (45 min, fin de chaque sprint) — format Start/Stop/Continue.
 Au moins une amélioration concrète intégrée au sprint suivant.
- **Atelier technique** mensuel (≥ 1) — animé par un membre, présence ≥ 80 %, quiz
 post-atelier cible ≥ 80 %.
- **Revue de code croisée** systématique (cf. DoD).
- **Matrice compétences × membres** mise à jour mensuellement.

**Pourquoi** : la performance collective dépend de la montée en compétence de chacun.

---

### VI. Gestion proactive des risques

Le **registre des risques** est un livrable vivant, pas un document mort.

- Grille d'évaluation **5 × 5** (Probabilité × Impact = Criticité).
- Mise à jour **hebdomadaire** lors du Comité Risques (lundi 15 min).
- **Top 5** discuté en CoPil mensuel.
- Tout risque ≥ 12 a un **plan de réponse explicite** (4 stratégies : Éviter / Réduire
 / Transférer / Accepter) et un **propriétaire**.
- Tout incident matérialisé est **journalisé** (contexte, options examinées en FR/EN,
 décision, mitigation, RETEX) — cf. `pilotage/incidents/`.

**À ce jour (M+2,5)** : 16 risques actifs au registre, 2 incidents matérialisés et
résolus (I-01 et I-02).

---

### VII. Inclusion & accessibilité

- **Accessibilité** : tout livrable de présentation passe un check accessibilité
 (contraste AA WCAG 2.1, alt-texts, structure de titres). Le portail vise WCAG 2.1
 AA sur les parcours critiques.
- **Inclusion** : aménagements possibles pour membres en situation de handicap
 (temps additionnel, environnement adapté, alternatives à l'oral).
- **Communication** : un canal asynchrone (Slack) garantit que personne n'est pénalisé
 par une exigence de synchronicité.

---

## Procédure d'amendement

Tout amendement passe par :

1. Ticket Jira `[CONST]` rédigé par un membre (motif, principe(s) impacté(s),
 version cible, impact sur les livrables).
2. Débat en CoPil ou session extraordinaire.
3. Décision à la **majorité de l'équipe** (2/3).
4. Versionning sémantique :
 - **MAJOR** : redéfinition d'un principe non négociable
 - **MINOR** : ajout d'un principe ou expansion matérielle
 - **PATCH** : clarifications, typos

À ce jour, aucun amendement actif. Le dernier point de revue (CoPil M+2, 2026-07-15)
a confirmé la pertinence de la constitution sans modification.
