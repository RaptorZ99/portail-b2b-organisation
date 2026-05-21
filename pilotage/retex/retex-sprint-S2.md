# RETEX Sprint S2

**Date** : mercredi 1ᵉʳ juillet 2026, 16h00 — 16h45 (fin du sprint S2)
**Animateur** : Dev 3 (rotation)
**Participants** : Dev 3, Dev 2, Dev 1 (huis clos)
**Sprint Goal S2** : "OIDC bout-en-bout fonctionnel, /me + /orders en lecture"

## Sprint Goal atteint ?

✅ **Oui**. OIDC + PKCE implémenté, Single Log-Out fonctionnel, /me + /orders lecture
livrés. Démo réussie en Sprint Review (DSI Architecte impressionné par la qualité
de l'implémentation).

## Bilan chiffré

- **Vélocité** : 64 points livrés / 62 engagés (taux de réalisation 103 %, légère
  oversubscription absorbée)
- **Couverture tests** : 56 % (+11 pts en 1 sprint)
- **Défauts ouverts** : 4 critiques (−33 %), 9 élevés (−25 %)
- **Score apprentissage** : **4,2 / 5**

## Suivi des actions S1 → S2

- [x] Time-keeper rotatif Daily : Dev 1 a tenu, Daily reste à 15 min strict
- [x] Parking lot Slack : créé, utilisé 4 fois en S2
- [x] DoR à 95 % à l'entrée S2 (vs 88 % en S1)

## Incident matérialisé pendant S2

**I-01 — JWT validation intermittente** détecté mardi de la S1 de S2, résolu jeudi
de la S2 de S2. Pas de débordement de sprint, plan d'action S3 intégré (cf.
`pilotage/incidents/I-01-jwt-clock-skew.md`).

## START

1. **Inviter le RSSI dès le démarrage de chaque story sécurité** — la revue tardive
   en fin de S2 a généré du back-and-forth. Pour S3, on l'invite dès le Sprint
   Planning des stories sécurité.
2. **Documenter les décisions techniques dans des ADRs courts** — on a tendance à
   documenter dans les PR comments, mais ça se perd. Format ADR léger pour les
   décisions structurantes.
3. **Inviter la compta au cadrage des stories facturation** — sujet remonté plusieurs
   fois, jamais déclenché. *Action prioritaire pour ne pas se faire surprendre.*

## STOP

1. **Sous-estimer les stories d'intégration SI** — KAN-32 (API Commandes) a pris
   1 j de plus que prévu sur l'intégration ERP. À l'avenir, multiplier les stories
   d'intégration par 1,5 dans l'estimation.

## CONTINUE

1. **Spikes courts** — SPIKE-03 et SPIKE-04 terminés à temps.
2. **Pairing intentionnel** — Dev 2 + Dev 3 sur OIDC, Dev 1 + Dev 2 sur tests
   E2E. Ça monte le niveau visible (cf. matrice compétences).
3. **PR review < 12 h** — review time médian descendu à 12 h en S2 (vs 18 h en S1).
   À garder.

## Plan d'action S3 (≥ 1 amélioration concrète)

1. **Multiplier l'estimation des stories d'intégration SI par 1,5** (Dev 3,
   responsable estimation S3 en PO)
2. **Inviter la compta au cadrage des stories facturation S4–S5** (Dev 3 — à
   faire *pendant S3* avant Sprint Planning S5) ← **action critique**, *exécutée
   tardivement le 13/07 (S3 sem 2), déclenchera la détection précoce de
   l'incident I-02*
3. **ADR léger pour toute décision technique** ≥ 3 j d'impact (équipe entière)

## Score apprentissage individuel

| Membre | Score | Commentaire |
|---|---|---|
| Dev 3 | 4,0 | "J'ai bossé l'animation RETEX, c'est nouveau pour moi mais utile" |
| Dev 2 | 4,5 | "L'incident I-01 m'a appris à utiliser les outils de debugging réseau" |
| Dev 1 | 4,0 | "J'ai progressé sur la revue de code sécurité côté front" |
| **Moyenne** | **4,2 / 5** | ✅ |

## Référence Jira

Tracké sur [KAN-48](https://projet-num.atlassian.net/browse/KAN-48).

## Note rétrospective (M+2,5)

L'action "Inviter la compta au cadrage facturation S4–S5" **a été exécutée
tardivement par Dev 3 le 13 juillet** (12 jours après ce RETEX S2). Cette
exécution finalement aboutie a déclenché la **détection précoce de l'incident
I-02** (3 mentions légales manquantes). Apprentissage formalisé en RETEX S3 :
"Quand un RETEX flagge une action critique, il faut un owner explicite et un
suivi en Daily, pas seulement un point dans le doc." Action de processus ajoutée :
tableau "Actions critiques RETEX" en haut du board Scrum, instauré le 13 juillet
(jour de la détection I-02).
