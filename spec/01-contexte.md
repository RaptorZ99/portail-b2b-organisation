# Contexte

## Le commanditaire

Une **DSI** d'entreprise B2B (~ 1 200 partenaires actifs, 50 000 commandes/an, 100 000 factures/an) lance la **refonte de son portail partenaires**. C'est le sponsor du projet.

## La problématique

Le portail actuel souffre de plusieurs maux qui se renforcent mutuellement :

**Délais de traitement excessifs.** Une demande partenaire — création de commande, suivi, escalade — prend en médiane 4,2 jours ouvrés du dépôt à la première réponse. Le sponsor a chiffré l'irritation : l'objectif est de **réduire ce délai de 20 %** au M+5 post-mise-en-production. C'est la métrique contractuelle.

**Authentification fragmentée.** Chaque service du portail historique (commandes, factures, documents) a son propre compte. Les partenaires doivent retenir 3 à 5 mots de passe distincts, le support croule sous les demandes de réinitialisation, et le RSSI signale un risque sécurité élevé (réutilisation, partage entre collègues).

**Facturation en silos.** Les factures sont aujourd'hui générées par l'ERP et diffusées par email. Pas de visibilité côté partenaire, pas de paiement en ligne, pas d'export comptable. La comptabilité subit en retour des relances et des réclamations.

**Stack legacy.** Le portail actuel repose sur une architecture monolithique âgée de 8 ans, difficile à maintenir et à intégrer aux nouveaux SI internes (CRM moderne, ERP cloud).

## La contrainte de temps

Le sponsor exige une **première mise en production à M+4**. Cette date n'est pas négociable : elle conditionne l'engagement contractuel renouvelé avec deux grands partenaires en M+5. Toute la méthodologie est calibrée autour de cette contrainte.

## La contrainte de budget

Le sponsor demande la **tenue d'un budget cible** (CPI ≥ 0,95 attendu en revue mensuelle). L'estimation initiale, validée en CoPil M+0, est de **284 000 €** sur 4 mois (cf. `plan/04-budget.md`).

## La contrainte de conformité

Trois conformités non négociables : **RGPD** (consentement, droit d'accès, droit à l'effacement), **OWASP Top 10** (validé par pentest tiers avant MEP), **WCAG 2.1 AA** sur les parcours critiques. Et côté facturation, **article 289 CGI** (mentions légales obligatoires des factures B2B en France).

## Pourquoi ce projet

Le sujet combine quatre exigences difficiles à satisfaire simultanément : business (KPI sponsor de réduction délai), temps (jalon M+4 figé), qualité (sécurité + accessibilité + conformité), équipe (3 ETP seulement). Cette combinaison est ce qui justifie le dispositif méthodologique mis en place.
