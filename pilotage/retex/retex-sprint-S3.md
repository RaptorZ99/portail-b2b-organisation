# RETEX Sprint S3

**Date** : mercredi 15 juillet 2026, 16h00 — 16h45 (fin du sprint S3 ; juste après CoPil M+2 du même jour)
**Animateur** : Dev 2 (rotation)
**Participants** : Dev 3, Dev 2, Dev 1 (huis clos)
**Sprint Goal S3** : "Jalon M+2 atteint — SSO complet, RBAC, démo sponsor réussie"

## Sprint Goal atteint ?

✅ **Oui**. Jalon M+2 atteint. SSO bout-en-bout, RBAC, démo CoPil M+2 du 15 juillet
(juste avant ce RETEX, le même jour) — démo réussie, RSSI valide la poursuite béta.

## Bilan chiffré

- **Vélocité** : 61 points livrés / 60 engagés (taux 102 %)
- **Couverture tests** : 68 % (+12 pts depuis S2, +23 pts depuis S1)
- **Défauts ouverts** : 3 critiques (−25 %), 7 élevés (−22 %)
- **Lead time médian** : 5 j (vs 7 j en S2)
- **Score apprentissage** : **4,5 / 5** (meilleur score depuis le début)

## Suivi des actions S2 → S3

- [x] Estimation × 1,5 sur intégration SI — appliqué en S3, plus de mauvaises
  surprises
- [x] Inviter la compta au cadrage facturation — **tenue** : Dev 3 a organisé
  la revue lundi 13/07 (mi-S3). **Action critique enfin exécutée → I-02 détecté
  précocement** (cf. apprentissage)
- [x] ADR léger pour décisions ≥ 3 j d'impact — 2 ADRs publiés en S3 (sur RBAC, sur
  cache PDF)

## START

1. **Pérenniser la pratique "compta consultée dès cadrage" pour S5 Facturation** —
   apprentissage critique post-I-02, intégré à la DoR Epic E4
2. **Créer un onglet "actions critiques RETEX" sur le board Scrum** — pour ne plus
   laisser glisser une action critique entre les RETEX (réaction immédiate à
   l'incident I-02 : l'action S2 est restée 12 j sans owner explicite avant que
   Dev 3 la reprenne en main lundi 13/07)
3. **Faire des démos hebdomadaires en interne** — pas juste la Sprint Review au
   sponsor, mais aussi un "show & tell" interne en milieu de sprint pour partager
   les avancées

## STOP

1. **Penser que "la compta s'organisera"** — c'est notre responsabilité de
   l'inviter explicitement
2. **Reporter à plus tard les actions RETEX non urgentes mais importantes** —
   l'action "compta cadrage" est restée 12 jours en file d'attente (du 01/07
   RETEX S2 au 13/07 exécution Dev 3), et nous avons frôlé le glissement de la
   MEP M+4 — sans ce sursaut, la découverte des 3 mentions légales manquantes
   aurait eu lieu en S5 pleine

## CONTINUE

1. **Atelier mensuel** — AT-01 OIDC a été super (100 % présence, 90 % quiz). Format
   à garder.
2. **Pairing sur incidents** — résolution I-01 en 3 j grâce au pair-programming
   Dev 3 + Dev 2
3. **Time-keeper rotatif** — fonctionne bien depuis S1, à continuer

## Plan d'action S4 (≥ 1 amélioration concrète)

1. **🚨 Préparer AT-02 *Facturation B2B & légal FR* pour le jeudi 30/07 (début S5)
   avec la compta invitée** (Dev 3, deadline mercredi 29/07 18h) — anticipé
   de 2 semaines suite à I-02
2. **Onglet "actions critiques RETEX" instauré sur board Scrum dès le 13/07
   (jour de la détection I-02)** (Dev 1, ✅ déjà en place)
3. **Premier "show & tell" interne mercredi de S1 de S4** (Dev 2, test format)

## Sentiment d'équipe (qualitatif)

> "C'est notre meilleur sprint. On a livré, on a bossé ensemble, on a appris.
> L'atelier OIDC nous a soudés." — Dev 3
>
> "Pour la première fois j'ai vraiment senti qu'on était une équipe, pas 3 personnes
> qui font 3 trucs séparés." — Dev 2
>
> "Je suis fier de la démo CoPil — on a montré qu'on maîtrise. Mais il faut qu'on
> reste vigilants : la facturation s'annonce difficile." — Dev 1

## Score apprentissage individuel

| Membre | Score | Commentaire |
|---|---|---|
| Dev 3 | 4,5 | "L'atelier OIDC m'a fait passer expert. J'ai joué un rôle de PO solide." |
| Dev 2 | 4,5 | "Animer l'atelier OIDC m'a forcé à structurer mes connaissances. Très formateur." |
| Dev 1 | 4,5 | "Le RBAC côté front m'a appris des patterns sécurité que je ne connaissais pas." |
| **Moyenne** | **4,5 / 5** | ✅ Meilleur score depuis le début |

## Référence Jira

Tracké sur [KAN-48](https://projet-num.atlassian.net/browse/KAN-48).

## Note CR-001

Ce RETEX du 15/07 a lieu **le même jour que le CoPil M+2** (et à peine 2 jours
après la détection de I-02 du 13/07). Il a permis de **débriefer collectivement
l'incident et de pérenniser les apprentissages** : tableau "Actions critiques
RETEX" instauré dès le 13/07, DoR Epic E4 amendée pour rendre la compta
consultée dès le cadrage des stories facturation, atelier AT-02 anticipé au début
S5 (30/07). C'est l'effet vertueux des RETEX systématiques — l'apprentissage est
formalisé immédiatement plutôt que d'attendre un autre cycle.
