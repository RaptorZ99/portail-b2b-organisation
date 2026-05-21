# ADR-005 — Stratégie multilingue & i18n

**Statut** : Accepted
**Date** : 2026-06-20 (S2)
**Auteur principal** : Dev 1
**Consulté** : Équipe

## Contexte

Le portail doit supporter FR et EN dès la v1 (FR-060). Trois sujets connexes :

1. **UI front** : textes, formats date/devise/nombre
2. **Emails sortants** : templates et formats
3. **Données métier** (libellés statuts par exemple) : à décider

## Options examinées

### Pour le front

1. **`next-i18next`** (Next.js community) — standard de fait Next.js, intégration
   App Router OK, support ICU messages
2. **`react-intl`** (FormatJS) — plus générique, ICU MessageFormat natif
3. **Solution maison** (objet JSON + fonction `t()`) — minimaliste

### Pour les emails

1. Templates `mjml` + variables i18n via `i18next`
2. Templates `handlebars` + helpers i18n
3. SaaS (Postmark, SendGrid) — out (cf. RGPD pour ne pas exfiltrer données)

## Décision

**Front** : `next-i18next` avec back-end JSON local (fichiers `locales/fr/*.json` et
`locales/en/*.json`).

**Format des messages** : ICU MessageFormat (`{count, plural, one {# élément} other
{# éléments}}`).

**Emails** : MJML + i18next, templates dans `email-templates/{event}/{lang}.mjml`.

**Données métier** : libellés statuts (par exemple `Order.status = 'created'`) restent
en anglais (clés stables), traduction côté UI via clé `order.status.created`.

**Détection langue** :
1. Préférence User (champ `users.language`)
2. Sinon header `Accept-Language` HTTP
3. Sinon défaut `fr`

**Pourquoi** :

- `next-i18next` est le choix communautaire majoritaire sur Next.js (intégration
  App Router native, DX confortable, plugins de pré-render)
- Backend JSON local évite la dépendance à un CDN externe
- ICU permet de gérer pluriels et formats sans ré-écrire la logique métier

## Conséquences positives

- Changement de langue à la volée
- Formats locaux automatiques (`Intl.DateTimeFormat`, `Intl.NumberFormat`)
- Possibilité d'externaliser la traduction plus tard (export JSON vers Crowdin /
  Phrase)
- Pas de runtime additionnel

## Conséquences négatives

- Nécessite une discipline d'équipe : pas de string hardcodée dans le code (lint
  rule à activer)
- 2 fichiers JSON à maintenir (un par locale)
- Risque de drift (clés manquantes dans une langue) → script de validation en CI

## Mesures de mitigation

- Rule ESLint `i18next/no-literal-string` activée
- Script `i18n:check` en CI qui vérifie : pas de clés orphelines, pas de clés
  manquantes en EN si présentes en FR (et vice versa)
- Snapshot tests Playwright sur FR et EN (cf. KAN-39)
- Atelier "Comment ajouter une nouvelle clé i18n" en revue de code

## Conséquences pour d'autres décisions

- Toutes les nouvelles US doivent venir avec leur traduction FR + EN
- DoD : "story livrée en FR ET en EN" (sauf US backend pure)

## Sources consultées

- next-i18next documentation (EN)
- Mozilla ICU MessageFormat documentation (EN)
- "Practical i18n in React" — articles Smashing Magazine (EN)
- RGPD CNIL — précautions pour services SaaS hors UE (FR)

## Tickets Jira associés

- KAN-39 (Internationalisation FR/EN)
- Toutes les stories front (E2-E5) doivent intégrer i18n dans leur DoD
