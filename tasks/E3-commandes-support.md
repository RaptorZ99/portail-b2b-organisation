# Epic E3 — Commandes & Support

**Ticket Jira parent** : [KAN-10](https://projet-num.atlassian.net/browse/KAN-10)
**Owner** : Dev 3
**Sprints** : S3 → S4
**Estimation totale** : ~70 points
**Statut M+2,5** : 🔄 **EN COURS** (sprint S4 en cours, KAN-34 démarré)

## Objectif

Livrer la **consultation des commandes** par les partenaires et le **workflow de
demande de support** (création, suivi, relance). **C'est l'Epic qui porte directement
le KPI sponsor SC-001 (−20 % de délai de traitement).**

Couvre US2 et FR-010 à FR-019.

## Stories

| Ticket | Titre | Statut | Sprint | Notes |
|---|---|---|---|---|
| [KAN-32](https://projet-num.atlassian.net/browse/KAN-32) | API Commandes (lecture, pagination, filtres) | ✅ **Terminé** | S3 → S4 | p95 178 ms ✅ — PR review Dev 2 OK, mergée lundi 27/07 (sem 2 S4) |
| [KAN-33](https://projet-num.atlassian.net/browse/KAN-33) | API Support (CRUD + relances + upload) | 🔄 **En cours de revue** | S4 | PR ouverte lundi soir 27/07, review Dev 2 + Dev 1 — instrumentation KPI O-01 en place |
| [KAN-34](https://projet-num.atlassian.net/browse/KAN-34) | Front Commandes & workflow Support | ⏳ **À faire** | S4 | Démarrage prévu lundi prochain (Dev 1) |

## Critères d'acceptation Epic

- [x] Liste 50 commandes affichée en < 1,5 s p95 (validé bench Dev 3 — 1,1 s)
- [ ] Soumission demande en < 2 s avec ticket + notification (à valider S4)
- [ ] Relance possible J+2 sans réponse (FR-013 — à implémenter S4)
- [ ] Tests E2E Playwright verts (S4)
- [x] KPI "délai de traitement" tracké et exportable (event sourcing en place S3)

**2/5 atteints, 3 en cours sur S4.**

## État détaillé S3 → S4 (board Scrum)

À M+2,5 (lundi 27 juillet 2026, début de la semaine 2 du sprint S4 — Jira S4 = 16/07 → 29/07) :

- **Colonne "Terminé"** : KAN-32 mergée lundi 27/07 après finalisation des derniers commentaires de la review Dev 2 — bascule en Terminé sur Jira le même jour.
- **Colonne "En cours de revue"** : KAN-33 (Dev 3) — PR ouverte lundi soir 27/07 dans la foulée de la merge KAN-32, review Dev 2 + Dev 1 en cours.
- **Colonne "À faire"** (sprint S4 backlog) : KAN-34

**KPI O-01** : la baseline pré-projet est de 4,2 jours ouvrés (mesurée sur 30
demandes). L'instrumentation événementielle (event `created` → event `responded`)
est en place depuis le 06/07 (S3 sem 1). Premières mesures attendues post-MEP.

## Bilan partiel

L'Epic est **en ligne** sur sa trajectoire. Le démarrage S3 a été plus rapide que
prévu grâce à l'OpenAPI déjà écrit en S1 — les développeurs ont pu attaquer
l'implémentation sans hésitation sur le contrat.

Le seul point d'attention est la **charge de S4** (point d'inflexion : 3 stories
front + back en parallèle). Dev 1 (Front) commence KAN-34 cette semaine ;
Dev 3 (Back) a livré KAN-33 en PR review lundi soir 27/07. Dev 2 aide en
peer-review et sur les tests E2E. Capacité estimée pleine sans oversubscription.
