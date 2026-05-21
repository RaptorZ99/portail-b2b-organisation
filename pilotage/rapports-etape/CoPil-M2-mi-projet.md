# CoPil M+2 — Mi-projet & décision CR-001

**Date** : mercredi 15 juillet 2026, 14h00 — 15h30 (rallongé 30 min, décision CR-001 — fin du sprint S3)
**Lieu** : visio + Métier Partenaires en présentiel
**Statut** : 📜 PV signé par le sponsor le 15 juillet 2026

## Présents

- **Sponsor** : DSI Adjointe
- **Équipe projet** : Dev 1 (PM), Dev 3 (PO rotation S3), Dev 2
- **Invités** : Métier Partenaires, RSSI (sur OIDC)

## Ordre du jour

1. Rapport d'étape M+2 + démo SSO bout-en-bout (20 min)
2. Présentation incident I-01 résolu + RETEX intégré (10 min)
3. **⚠ Présentation incident I-02 (glissement facturation) + Change Request CR-001
   (30 min)**
4. Top 5 risques actualisé (5 min)
5. Préparation jalon M+3 (10 min)
6. Décisions + signatures (15 min)

## Synthèse du rapport d'étape

```
┌────────────────────────────────────────────────────────────┐
│ RAPPORT D'ÉTAPE — M+2 (fin S3, début S4)                   │
├────────────────────────────────────────────────────────────┤
│ Jalons       M+0✓  M+1✓  M+2✓  M+3⏳  M+4⏳   M+5⏳         │
│                                                            │
│ KPI Mgmt     SPI 0,96   CPI 0,96                           │
│              Coût cumulé 124 k€ / budget cumulé 124,8 k€   │
│                                                            │
│ KPI Agile    Vélocité 61 pts (3 derniers : 58/64/61 = ±8%) │
│              Lead time 5 j ✅  Cycle time 2 j ✅           │
│              Taux DoR à entrée sprint 94 % ✅              │
│                                                            │
│ KPI Qualité  Couverture 68 % (cible 70 % à MEP)            │
│              0 vuln. critique/élevée 🟢                    │
│              Score RETEX 4,5/5 ✅                          │
│              Présence ateliers 100 % (AT-01)               │
│                                                            │
│ HIGHLIGHTS                                                 │
│   + SSO bout-en-bout démontré, RSSI rassuré                │
│   + I-01 résolu en 3 j (apprentissage formalisé)           │
│   + Atelier AT-01 OIDC : 100 % présence, 90 % quiz         │
│   + Couverture tests +12 pts en 1 mois                     │
│                                                            │
│ LOW-LIGHTS                                                 │
│   − I-02 glissement facturation matérialisé                │
│   − Mentions légales art. 289-VIII CGI manquaient au scope │
│                                                            │
│ DÉCISIONS DEMANDÉES                                        │
│   1. ⚠ CR-001 : Report US6 "Dashboard partenaire" v1.1    │
│      Libère 8 pts pour sécuriser conformité facturation    │
│                                                            │
│ PROCHAIN JALON   M+3 (Facturation v1, S5)                  │
└────────────────────────────────────────────────────────────┘
```

## Démo SSO bout-en-bout (Dev 2)

Démontré sur staging :

- Connexion partenaire via Keycloak corporate → token reçu en 1,3 s
- Navigation `/me`, `/orders`, `/orders/{id}` avec session active
- Vérification RBAC : un viewer ne peut pas accéder aux endpoints admin
- Single Log-Out : déconnexion propagée à Keycloak
- Test d'erreur : compte désactivé → page "Accès suspendu, contactez support"
- Token JWT clock skew tolérance vérifiée (apprentissage I-01)

**Validation RSSI** : "OK pour ouverture à la béta partenaire en S6, sous réserve
du pentest tiers en S6."

## Présentation incident I-02 + CR-001

Voir [`pilotage/incidents/I-02-glissement-facturation.md`](../incidents/I-02-glissement-facturation.md)
pour le détail complet.

**Résumé** : Lors d'une revue préparatoire avec la comptabilité organisée par
Dev 3 le lundi 13 juillet (en exécution d'une action critique flaguée au
RETEX S2), nous avons découvert que 3 mentions légales obligatoires supplémentaires
(art. 289-VIII CGI auto-liquidation TVA UE) n'étaient pas dans notre scope. Charge
supplémentaire estimée à 8 points sur S5.

**Options examinées** :

1. Ajouter les 3 mentions et reporter US6 "Dashboard partenaire" (Could → Won't v1)
2. Reporter les mentions en v1.1 — **rejeté** (risque légal)
3. Demander délai de MEP — **rejeté** (M+4 figé sponsor)

**Recommandation équipe** : Option 1 (CR-001).

**Décision sponsor** : ✅ **CR-001 approuvé**.

> "L'équipe a anticipé le problème et m'apporte une solution propre. Le dashboard
> partenaire pourra attendre v1.1. La conformité légale est non négociable. Bravo
> pour la transparence." — DSI Adjointe

## Top 5 risques actualisé

| ID | Risque | Crit. initiale | Crit. actuelle | Évolution |
|---|---|---|---|---|
| R-06 | Vulnérabilité critique non détectée avant MEP | 10 | **10** | stable |
| R-10 | Non-conformité RGPD | 10 | **10** | stable |
| R-15 | Bug critique post-MEP | 10 | **10** | stable |
| R-12 | Dégradation perf en charge | 8 | **8** | stable |
| R-05 | Performance API < cible | 10 | **8** | ↓ (POC OK, à reconfirmer post-MEP) |

Sortis du top 5 :

- R-02 (glissement facturation) — réalisé via I-02, désormais à 8 (modérée)
- R-04 (scope creep sponsor) — descendu à 4 (faible), sponsor respecte les CR

## Action items

| Item | Owner | Deadline |
|---|---|---|
| Animer atelier AT-02 Facturation B2B & conformité légale | Dev 3 | jeudi 30/07 (début S5) |
| Inviter la compta au cadrage de tout futur projet de facturation | Dev 1 | continu (process) |
| Sélectionner cabinet pentest (RFP en cours) | Dev 1 | S+2 (avant S6) |
| Réviser le registre des risques avec les conséquences de I-02 | Dev 1 | S+1 |
| Préparer Sprint Planning S5 avec scope mis à jour post CR-001 | Dev 3 (PO S5) | jeudi 30/07 (S5 start) |

## Commentaires du sponsor

> "Je suis très satisfait de la maturité de l'équipe à mi-parcours. La gestion
> d'I-02 a été exemplaire : détection précoce, options claires, décision proposée.
> C'est exactement ce que j'attends. Tenez le M+4 et nous serons gagnants." — DSI
> Adjointe

## Signature

- **Sponsor** : 15 juillet 2026, 15h47
- **Animateur (Dev 1)** : 15 juillet 2026, 15h45

## Référence Jira

- CR-001 tracké en commentaire sur [KAN-41](https://projet-num.atlassian.net/browse/KAN-41) (US6 Dashboard partenaire — désormais labellé `wont-v1`)
- Incident I-02 tracké via [KAN-51](https://projet-num.atlassian.net/browse/KAN-51) (Journal incidents)
