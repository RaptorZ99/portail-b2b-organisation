# Epic E5 — Notifications, i18n & UX/Accessibilité

**Ticket Jira parent** : [KAN-12](https://projet-num.atlassian.net/browse/KAN-12)
**Owner** : Dev 1
**Sprints** : S6
**Estimation totale** : ~45 points (− 8 pts post CR-001, US6 reportée v1.1)
**Statut M+2,5** : ⏳ **À VENIR** (S6, dans 5 semaines)

## Objectif

Livrer les **notifications** (in-app + email), l'**internationalisation FR/EN**, et
le **polish UX + conformité accessibilité WCAG 2.1 AA**. Couvre US5, US9 et FR-050
à FR-060.

## Stories planifiées

| Ticket | Titre | Statut | Sprint | Owner | Notes |
|---|---|---|---|---|---|
| [KAN-38](https://projet-num.atlassian.net/browse/KAN-38) | Service de notifications (queue + workers email/in-app) | ⏳ À faire | S6 | (unassigned) | À raffiner en Sprint Planning S6 |
| [KAN-39](https://projet-num.atlassian.net/browse/KAN-39) | Internationalisation FR/EN + sélecteur de langue | ⏳ À faire | S6 | (unassigned) | À raffiner |
| [KAN-40](https://projet-num.atlassian.net/browse/KAN-40) | Accessibilité WCAG 2.1 AA + audit axe-core | ⏳ À faire | S6 | Dev 1 | Audit manuel mensuel mais audit complet S6 |
| [KAN-41](https://projet-num.atlassian.net/browse/KAN-41) | Tableau de bord partenaire (accueil) + polish UX | ❌ **Reporté v1.1** | ~~S6~~ | – | **CR-001 — Won't v1** (Décision CoPil M+2) |

## Critères d'acceptation Epic

- [ ] Notifications déclenchées sur 3 événements clés (commande, support, facture)
- [ ] Préférences notification persistées et respectées
- [ ] UI fonctionnelle FR et EN (sélecteur, formats date/devise localisés)
- [ ] Conformité WCAG 2.1 AA validée (0 erreur critique axe-core)
- [ ] LCP ≤ 2,5 s, TTI ≤ 3 s

## Préparatifs en cours

- **Atelier AT-03 "Accessibilité WCAG 2.1 AA"** (KAN-59) planifié M+3, animé par Dev 1. C'est un préalable à l'Epic — l'équipe doit être au niveau avant de commencer KAN-40.
- **Audit accessibilité continue** : axe-core en CI depuis S2 a déjà couvert les pages auth et les pages commandes (KAN-32, KAN-34). Pas d'erreur critique remontée.
- **Préférences notification (côté UI)** : design Figma déjà en cours par Dev 1 (anticipation S6).

## Risques

- **R-07** (Adoption SSO faible) — l'i18n joue un rôle ici : sans EN, 2 partenaires internationaux n'utiliseraient pas le portail
- **R-11** (Régression accessibilité) — axe-core bloquant en CI mitige déjà

## Effet du CR-001 sur cet Epic

L'Epic a été **allégé de 8 points** par le report de US6 ("Dashboard partenaire")
en v1.1. Décision actée en CoPil M+2 suite à l'incident I-02 (glissement charge
facturation). Le tableau de bord partenaire reste prévu en v1.1, avec spec déjà
finalisée.
