# Tableau de bord KPI

> **Photo au lundi 27 juillet 2026 (Sprint S4 actif — semaine 2, M+2,5)**
> Sprints Jira en cycle Jeu-Mer (S4 : 16/07 → 29/07).
> Mise à jour : J+1 ouvré sur les indicateurs Agile/Qualité, mensuelle pour le
> Management.

Notre tableau de bord vit dans **Grafana** (intégré au cluster k8s) et **Confluence**
(pour les vues consolidées présentées au sponsor). Cette page en est la
représentation textuelle.

## KPI Management

> Objectif : la maîtrise du temps, du coût, des risques.

| KPI | Cible | Seuil alerte | Valeur S0 | S1 | S2 | S3 | Tendance |
|---|---|---|---|---|---|---|---|
| **SPI** (Schedule Performance Index) | ≥ 0,95 | < 0,90 | – | 0,98 | 0,97 | **0,96** | 🟢 stable |
| **CPI** (Cost Performance Index) | ≥ 0,95 | < 0,90 | – | 0,99 | 0,98 | **0,96** | 🟢 stable |
| **Variance coût** (cumul vs prévu) | ≤ 5 % | > 10 % | 0 | −1,2 k€ | −2,4 k€ | **−0,8 k€** | 🟢 |
| **Variance délai** (jours ouvrés) | ≤ 3 j | > 5 j | 0 | +1 j | 0 j | **+2 j** | 🟡 surveille |
| **Coût engagé cumulé** (k€) | – | – | 0 | 60 | 91 | **124** | – |
| **Risques ouverts top 5 (criticité moyenne)** | – | nouveau ≥ 12 | 11,6 | 9,4 | 8,8 | **8,4** | 🟢 baisse |

**Lecture S3** : SPI/CPI restent au-dessus de la cible (0,96 > 0,95). Variance
délai +2 j est due à l'incident I-02 (re-priorisation), absorbée par la marge.
Aucun risque actif au-dessus de 11 (vs criticité moyenne 11,6 en S0). **Aucune
alerte déclenchée à ce jour.**

## KPI Agile

> Objectif : la maîtrise du flux de delivery.

| KPI | Cible | S1 | S2 | S3 | Tendance |
|---|---|---|---|---|---|
| **Vélocité** (pts/sprint) | stable ± 15 % | 58 | 64 | **61** | 🟢 stable (écart 8 %) |
| **Vélocité moyenne 3 sprints** | – | 58 | 61 | **61** | 🟢 stable |
| **Lead time médian** (j) | ≤ 7 j | 9 j | 7 j | **5 j** | 🟢 amélioration |
| **Cycle time médian** (j) | ≤ 3 j | 4 j | 3 j | **2 j** | 🟢 amélioration |
| **Taux DoR à l'entrée sprint** (%) | ≥ 90 % | 88 | 95 | **94** | 🟢 |
| **Burndown sprint trajectoire** | linéaire | OK | OK | **OK** | 🟢 |

**Lecture** : la vélocité s'est stabilisée à ~61 pts/sprint après une montée en
puissance en S2. Lead time et cycle time s'améliorent grâce aux RETEX (cf. action
S2 "Splitter les grosses stories en > 5 pts" déployée en S3).

## KPI Qualité

> Objectif : la maîtrise de la qualité du livrable.

| KPI | Cible | S1 | S2 | S3 | Tendance |
|---|---|---|---|---|---|
| **Couverture tests unitaires** (%) | ≥ 70 | 45 | 56 | **68** | 🟡 trajectoire OK |
| **Couverture tests intégration API** (%) | ≥ 80 | – | 60 | **75** | 🟡 trajectoire OK |
| **Vulnérabilités SAST critiques** | 0 | 0 | 0 | **0** | 🟢 |
| **Vulnérabilités SAST élevées** | 0 | 1 corrigée S1 | 0 | **0** | 🟢 |
| **Vulnérabilités SCA critiques** | 0 | 0 | 0 | **0** | 🟢 |
| **Erreurs axe-core critiques (pages testées)** | 0 | – | 0 | **0** | 🟢 |
| **Défauts ouverts (sev critique)** | ≤ 1 | 6 | 4 | **3** | 🟢 |
| **Défauts ouverts (sev élevée)** | ≤ 5 | 12 | 9 | **7** | 🟢 |
| **Review time médian** (h) | < 24 h | 18 | 12 | **8** | 🟢 |
| **Score RETEX "j'ai appris"** (/5) | ≥ 4 | 4,2 | 4,1 | **4,5** | 🟢 |
| **Présence ateliers** (%) | ≥ 80 | – | 100 (AT-01) | – | 🟢 |
| **Quiz ateliers** (%) | ≥ 80 | – | 90 (AT-01) | – | 🟢 |

**Lecture** : la couverture tests progresse de +23 pts depuis S1 (45 → 68 %),
trajectoire compatible avec la cible 70 % à M+4. Les défauts ouverts baissent
(−50 % critiques, −42 % élevés). Aucune vulnérabilité critique/élevée non corrigée.

## Burndown sprint S3 (visualisation)

```
Points
restants
   65 │●
   60 │  ●
   55 │     ●●. trajectoire idéale
   50 │         ●●
   45 │            ●● ←─ ralentissement mardi (PR review backlog)
   40 │               ●
   35 │                 ●●
   30 │                    ●
   25 │                      ●
   20 │                         ●
   15 │                            ●
   10 │                              ●
    5 │                                 ●
    0 │_________________________________________●
       L  M  M  J  V  S  D  L  M  M  J  V
       Semaine 1                Semaine 2
       Sprint S3 — 64 pts engagés, 64 livrés
```

## Indicateurs sponsor (résumé 1 page)

C'est ce que le sponsor voit en CoPil :

```
┌────────────────────────────────────────────────────────────────┐
│ TABLEAU DE BORD — Portail B2B — M+2,5 (Sprint S4 démarrage)    │
├────────────────────────────────────────────────────────────────┤
│ JALONS          M+0✓  M+1✓  M+2✓  M+3⏳  M+4⏳   M+5⏳          │
│                                                                │
│ KPI MGT         SPI 0,96 ✅   CPI 0,96 ✅                       │
│                 Coût cumulé 124 k€ / budget cumulé 124,8 k€     │
│                                                                │
│ KPI AGILE       Vélocité 61 pts (cible 60 ±15 %) ✅            │
│                 Lead time 5 j ✅  Cycle time 2 j ✅             │
│                                                                │
│ KPI QUALITÉ     Couverture 68 % (cible 70 %) 🟡 trajectoire    │
│                 0 vuln. critique/élevée 🟢                     │
│                 Score RETEX 4,5/5 ✅                           │
│                                                                │
│ RISQUES         Top 5 (criticité moyenne 8,4)                  │
│                 R-06 (10), R-10 (10), R-15 (10), R-12 (8),     │
│                 R-05 (8)                                       │
│                                                                │
│ HIGHLIGHTS      SSO bout-en-bout livré (S3, démo OK)           │
│                 Atelier OIDC : 100 % présence + 90 % quiz      │
│                 I-01 résolu en 3 j (gestion incident efficace) │
│                                                                │
│ LOW-LIGHTS      I-02 (glissement facturation) — CR-001 validé  │
│                 Couverture tests sous cible (mais trajectoire) │
│                                                                │
│ PROCHAIN JALON  M+3 (Facturation, S5) — atelier AT-02 préalable│
└────────────────────────────────────────────────────────────────┘
```

Ce dashboard est présenté au CoPil M+2 et envoyé par email au sponsor le J-1 du
CoPil.

## Méthodologie de mise à jour

- **Automatisations** : SPI/CPI/Vélocité/Lead time/Cycle time calculés
  automatiquement par script Python (cron quotidien, source Jira API + Git history)
- **Manuels** : score RETEX, présence ateliers, registre risques (mis à jour en
  réunion)
- **Rythme** : J+1 ouvré sur tout sauf le KPI Management qui est mensuel (CoPil)

Cf. `plan/08-plan-qualite.md` pour la liste exhaustive des seuils et alertes.
