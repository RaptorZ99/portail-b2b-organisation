# User stories

Nous avons priorisé nos user stories par valeur métier, en utilisant MoSCoW (Must,
Should, Could, Won't). Chaque story est **indépendamment testable** : si elle est
livrée seule, elle produit une valeur démontrable.

Les niveaux P1, P2, P3 correspondent respectivement à Must, Should, Could.

## Vue d'ensemble

| ID | Titre | Priorité | Statut M+2,5 | Sprint | Owner principal | Ticket Jira |
|---|---|---|---|---|---|---|
| US1 | Authentification unique (SSO) | **P1 / Must** | ✅ Terminé | S2 | Dev 2 | KAN-27 |
| US2 | Consultation commandes + demande support | **P1 / Must** | 🔄 En cours | S3–S4 | Dev 3 | KAN-32 ✅, KAN-33 *(en revue)*, KAN-34 |
| US3 | Consultation & téléchargement factures | **P1 / Must** | ⏳ À venir | S5 | Dev 3 | KAN-35 |
| US4 | Paiement marketplace (stub v1) | **P2 / Should** | ⏳ À venir | S5 | Dev 3 | KAN-36 |
| US5 | Notifications & relances | **P2 / Should** | ⏳ À venir | S6 | *(non assigné — raffinage S5)* | KAN-38 |
| US6 | Tableau de bord partenaire | ~~**P3 / Could**~~ → **Won't v1** | ❌ Reporté v1.1 (CR-001) — backlog | ~~S6~~ | *(non assigné — wont-v1)* | KAN-41 |
| US7 | Self-service profil + utilisateurs délégués | **P3 / Could** | 🔄 En revue | S3 → S4 *(carryover PR)* | Dev 3 | KAN-30 |
| US8 | Export comptable CSV | **P3 / Could** | ⏳ À venir | S5 | Dev 1 *(front)* | KAN-37 |
| US9 | Internationalisation FR/EN | **P2 / Should** | ⏳ À venir | S6 | *(non assigné — raffinage S5)* | KAN-39 |

## Détail par story

### US1 — Authentification unique (SSO) **P1 / Must — TERMINÉ S2**

**En tant que** partenaire B2B avec plusieurs comptes éparpillés,
**je veux** me connecter une seule fois avec mes identifiants corporate (ou compte
partenaire fédéré),
**afin d'**accéder à tous les services sans ressaisie.

**Pourquoi P1** : sans SSO, l'expérience est intenable et on re-crée le problème
actuel. C'est le socle.

**Critères d'acceptation** :

1. Given un partenaire non authentifié, When il accède au portail, Then il est
   redirigé vers l'IdP, s'authentifie, et revient authentifié.
2. Given un partenaire déjà authentifié sur un service fédéré, When il accède au
   portail, Then la session est reprise en < 2 s.
3. Given un partenaire avec identifiants invalides, When il tente, Then un message
   d'erreur générique s'affiche (no leak).
4. Given une session expirée (≥ 8 h d'inactivité), When il accède à une page
   protégée, Then redirection IdP pour ré-auth.

**État** : ✅ Démontré bout-en-bout lors du CoPil M+2 (mercredi 15 juillet 2026, fin S3), validé par sponsor + RSSI.

---

### US2 — Consultation commandes + demande support **P1 / Must — EN COURS S3–S4**

**En tant que** partenaire,
**je veux** consulter mes commandes (statut, historique) et soumettre/relancer une
demande de support,
**afin de** réduire d'au moins 20 % mon délai de traitement (KPI sponsor O-01).

**Pourquoi P1** : c'est l'Epic qui porte l'objectif contractuel.

**Critères d'acceptation** :

1. Given un partenaire connecté, When il accède à "Mes commandes", Then la liste
   s'affiche en < 1,5 s (p95) pour 50 commandes.
2. Given une commande en cours, When il clique "Détails", Then statut, jalons,
   contacts, historique d'événements affichés.
3. Given un besoin de support, When il soumet une demande, Then elle est créée en
   < 2 s, ticket généré, confirmation email + portail.
4. Given une demande sans réponse depuis ≥ 48 h, When il clique "Relancer", Then
   événement de relance journalisé et notifié au gestionnaire.

**État** :

- KAN-32 (API Commandes lecture) : ✅ **Terminé** (PR review Dev 2 OK, mergée lundi 27/07 sem 2 S4)
- KAN-33 (API Support CRUD) : 🔄 **En cours de revue** (PR ouverte lundi soir 27/07, review Dev 2 + Dev 1)
- KAN-34 (Front Commandes + workflow Support) : **À faire** sprint S4 (Dev 1)
- KPI instrumentation : déployée S3 (event sourcing demande → réponse)

---

### US3 — Consultation & téléchargement factures **P1 / Must — À VENIR S5**

**En tant que** partenaire,
**je veux** consulter mes factures, leur statut de paiement, et télécharger le PDF,
**afin de** réduire la friction administrative.

**Critères d'acceptation** :

1. Given un partenaire connecté, When il accède à "Factures", Then la liste paginée
   s'affiche, triée par date décroissante.
2. Given une facture émise, When il clique "Télécharger PDF", Then PDF conforme
   (mentions légales art. 289 CGI, n° TVA, total HT/TTC) téléchargeable en < 3 s.
3. Given une facture impayée à échéance dépassée, When elle est affichée, Then
   indicateur visuel "En retard" présent.

**Risque associé** : R-08 (PDF non conforme légalement) — mitigé par SPIKE-02
(terminé) + revue compta S5 + ADR-002.

---

### US4 — Paiement marketplace (stub v1) **P2 / Should — À VENIR S5**

**En tant que** partenaire,
**je veux** régler une facture en ligne via carte ou virement initié,
**afin de** réduire mon délai administratif.

**Pourquoi P2** : forte valeur métier mais nécessite intégration PSP réelle hors
scope v1. Le stub v1 permet d'avoir le parcours complet UI + workflow états facture.

**Critères d'acceptation** : double-clic idempotent ; états facture cohérents ; 3
scénarios testés (succès, échec, timeout).

---

### US5 — Notifications & relances **P2 / Should — À VENIR S6**

**En tant que** partenaire,
**je veux** recevoir des notifications in-app + email sur événements clés (commande,
support, facture),
**afin de** ne pas avoir à surveiller le portail.

Préférences configurables par partenaire dans le profil.

---

### US6 — Tableau de bord partenaire ~~P3 / Could~~ → **REPORTÉ v1.1 (CR-001)**

**En tant que** partenaire,
**je veux** un tableau de bord synthétique en accueil,
**afin de** voir mes priorités en un coup d'œil.

**Reporté en v1.1** suite Change Request CR-001 validé en CoPil M+2 (cf.
`pilotage/incidents/I-02-glissement-facturation.md`). La libération de la charge a
permis de sécuriser la conformité légale facturation (US3).

---

### US7 — Self-service profil + utilisateurs délégués **P3 / Could — EN REVUE S3**

**En tant que** partenaire admin,
**je veux** inviter/révoquer des utilisateurs et gérer leurs rôles (viewer,
orders_manager, billing_manager, admin),
**afin de** déléguer sans intervention support.

**État** : KAN-30 en revue (PR ouverte par Dev 3 en S3 sem 2). PR non mergée à clôture S3 → carryover dans S4 actif (review terminée prévue mi-S4).

---

### US8 — Export comptable CSV **P3 / Could — À VENIR S5**

**En tant que** comptable du partenaire,
**je veux** exporter mes factures en CSV (FEC en v1.1+),
**afin de** les importer dans mon outil comptable.

---

### US9 — Internationalisation FR/EN **P2 / Should — À VENIR S6**

**En tant que** partenaire international (2 sur 5 du panel test),
**je veux** consulter le portail en français ou en anglais,
**afin de** ne pas dépendre du français seul.

Détection automatique (préférence profil > Accept-Language). Sélecteur dans le
header.
