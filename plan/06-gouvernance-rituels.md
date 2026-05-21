# Gouvernance & rituels

## Trois comités structurants

### Comité de Pilotage (CoPil) — mensuel

**Fréquence** : 1 fois par mois (M+0, M+1, M+2, M+3, M+4, M+5).
**Durée** : 60 minutes.
**Participants** : Sponsor DSI, équipe complète (3), invités au besoin (DSI Archi,
RSSI selon sujet).
**Animation** : Dev 1 (PM principal).
**Output** : PV signé sponsor publié dans Confluence sous 48 h.

**Ordre du jour type** :

1. Rappel des objectifs du mois (5 min)
2. Présentation rapport d'étape 1 page (15 min)
3. Décisions et arbitrages demandés au sponsor (15 min)
4. Top 5 risques + plans de réponse (10 min)
5. Préparation du jalon suivant (10 min)
6. Tour de table & questions (5 min)

**Pouvoir décisionnel** : le sponsor décide sur les CR (Change Request), les
arbitrages MoSCoW, le périmètre, le budget. L'équipe propose.

### Comité Technique (Comité Tech) — bi-mensuel

**Fréquence** : 1 fois toutes les 2 semaines (donc 1 par sprint).
**Durée** : 45 minutes.
**Participants** : Équipe (3), DSI Architecte (invité).
**Animation** : Tech Lead du sprint (rotation).
**Output** : décisions techniques actées + mise à jour des ADRs si pertinent.

**Ordre du jour type** :

1. Revue des ADRs en cours
2. Choix techniques nouveaux à arbitrer
3. Dette technique identifiée + plan de réduction
4. Indicateurs qualité code (couverture, défauts, duplications)

### Comité Risques — hebdomadaire

**Fréquence** : tous les lundis (avant Daily).
**Durée** : 15 minutes strict.
**Participants** : Équipe (3).
**Animation** : Dev 1.
**Output** : registre des risques mis à jour, top 5 publié dans le canal Slack.

**Ordre du jour type** :

1. Revue P × I des risques en cours (changement de criticité ?)
2. Avancement plans de réponse pour risques ≥ 12
3. Nouveaux risques identifiés cette semaine
4. Escalade au CoPil si nécessaire

## Rituels Scrum

### Daily Standup — quotidien

**Fréquence** : tous les jours ouvrés à 09h30.
**Durée** : 15 minutes strict (time-keeper rotatif).
**Format** : visio + canal Slack #proj-portail-b2b en parallèle.
**Output** : Jira mis à jour, blocages identifiés.

**Format des prises de parole** (15 min / 3 = 5 min par personne max) :

- Ce que j'ai fait hier
- Ce que je vais faire aujourd'hui
- Bloqué par quoi ?
- Help me ?

**Règle apprise au RETEX S1** : les discussions techniques longues partent en
*parking lot* (Slack thread ou Comité Tech). Le Daily reste un check rapide.

### Sprint Planning — début de sprint

**Fréquence** : 1 jeudi sur 2 (jour 1 du sprint en cycle Jeu→Mer), 09h45 (juste après Daily).
**Durée** : 90 minutes.
**Participants** : Équipe (3).
**Animation** : PO du sprint.
**Output** : Sprint Goal écrit + Sprint Backlog figé dans Jira.

**Format** :

1. Rappel Sprint Goal proposé (5 min)
2. Capacité du sprint (vérification des absences, congés) (5 min)
3. Revue des stories candidates (40 min) : critères d'acceptation, dépendances, estimation Fibonacci (planning poker rapide à 3)
4. Engagement de l'équipe (10 min) : on commit ou pas ?
5. Décomposition en tasks opérationnelles (20 min) si nécessaire
6. Sprint Goal final écrit (10 min)

**Règle DoR** : aucune story n'entre en sprint si elle ne passe pas tous les
critères DoR (cf. constitution §III).

### Backlog Refinement — milieu de sprint

**Fréquence** : tous les mercredis (semaine 1 + semaine 2 du sprint).
**Durée** : 60 minutes.
**Output** : stories des 1-2 prochains sprints raffinées et prêtes DoR.

### Sprint Review (Démo) — fin de sprint

**Fréquence** : mercredi clôturant le sprint (jour 14, dernier jour Jeu→Mer), 14h00.
**Durée** : 60 minutes.
**Participants** : Équipe + sponsor + stakeholders invités (Métier, RSSI selon
sujet).
**Animation** : Scrum Lead.
**Output** : démo sur staging, feedback consigné dans Confluence.

**Format** :

1. Rappel Sprint Goal (2 min)
2. Démo stories Done (30-40 min, environ 5 min par story)
3. KPI agile du sprint (burndown, vélocité, lead time) (5 min)
4. Feedback stakeholders (10 min)
5. Aperçu prochain sprint (5 min)

### Sprint RETEX — fin de sprint, huis clos

**Fréquence** : mercredi clôturant le sprint, juste après la Sprint Review (16h00).
**Durée** : 45 minutes.
**Participants** : Équipe uniquement (huis clos pour permettre la franchise).
**Animation** : tournante (Dev 1 S1/S4/S7, Dev 3 S2/S5, Dev 2 S3/S6).
**Output** : plan d'action ≥ 1 amélioration intégrée au sprint suivant, publié
dans `pilotage/retex/retex-sprint-SX.md`.

**Format Start / Stop / Continue + plan d'action** :

1. Revue du plan d'action du sprint précédent (5 min) — actions effectivement réalisées ou pas ?
2. **START** : qu'est-ce qui devrait commencer ? (10 min)
3. **STOP** : qu'est-ce qui devrait s'arrêter ? (10 min)
4. **CONTINUE** : qu'est-ce qui est gardé ? (10 min)
5. Vote sur les 1-3 actions prioritaires pour le sprint suivant (5 min)
6. Score *"j'ai appris quelque chose ce sprint"* (1-5) (5 min)

**Règle** : pas de blame, focus sur les processus, pas sur les personnes.

## Change Request

Un CR formel est créé via un ticket Jira de type Task labellé `change-request`, et
contient :

- Motif (pourquoi changer)
- Impact (coût, délai, qualité, risque)
- Options examinées
- Recommandation de l'équipe
- Validation demandée au CoPil

**CR enregistrés à ce jour** : 1 (CR-001 — report Dashboard partenaire en v1.1,
validé en CoPil M+2 le 15 juillet 2026, fin S3, cf. PV).

## Process décisionnel

| Type de décision | Décideur | Comité | Délai |
|---|---|---|---|
| Périmètre / scope | Sponsor (proposé par équipe) | CoPil | Mensuel ou ad hoc |
| Budget significatif > 5 k€ | Sponsor | CoPil | Mensuel ou ad hoc |
| Architecture / ADR | Équipe (Tech Lead) + DSI Archi consulté | Comité Tech | Bi-mensuel |
| Priorisation backlog | PO du sprint | Sprint Planning | Bi-hebdomadaire |
| Sécurité / RGPD | RSSI + équipe | Ad hoc | < 5 j ouvrés |
| Production incident sévère | PM + Tech Lead | Ad hoc | < 1 h |
| Pratique d'équipe / amélioration | Équipe | RETEX | Bi-hebdomadaire |

## Calendrier consolidé (vue agenda hebdomadaire type)

```
              Lun         Mar         Mer         Jeu         Ven
09:30-09:45   Daily       Daily       Daily       Daily       Daily
09:45-10:00   ComRisques
10:00-11:30                          Refinement   Planning**
14:00-15:00   ComTech*                Review***
15:00-16:00                           RETEX***

* Comité Tech, 1 par sprint
** Sprint Planning : jeudi jour 1 du sprint, 09h45-11:15 (Jeu→Mer)
*** Sprint Review (14h00-15h00) + RETEX (15h00-15h45) : mercredi jour 14 du sprint
```
