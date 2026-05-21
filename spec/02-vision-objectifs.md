# Vision & objectifs

## Vision produit

> **« Offrir aux partenaires B2B un point d'accès unique, sécurisé et rapide à
> l'ensemble des services (commandes, support, facturation), aligné avec les SI
> internes et opérable à coût maîtrisé. »**

Cette vision a été co-construite avec le sponsor lors de l'atelier de cadrage du
26 mai 2026 (semaine 1 du sprint S0 ; cf. PV `pilotage/rapports-etape/CoPil-M0-cadrage.md`).
Elle se traduit en six objectifs SMART, chacun assorti d'une métrique observable
et d'une échéance.

## Objectifs SMART

| ID | Objectif | Mesure | Cible | Échéance | Owner |
|---|---|---|---|---|---|
| **O-01** | Réduire le délai de traitement des demandes partenaires | Median demande → première réponse (panel test, 30 demandes) | **−20 %** | M+5 | Dev 1 (KPI) · Dev 3 (delivery) |
| **O-02** | Réussir la première mise en production | Date effective vs date cible | **M+4** | M+4 | Dev 3 |
| **O-03** | Tenir le budget cible | CPI mensuel | **≥ 0,95** | continu | Dev 1 |
| **O-04** | Atteindre une posture sécurité saine | Vulnérabilités critiques / élevées au pentest tiers boîte grise | **0** | M+4 | Dev 2 |
| **O-05** | Faire adopter le SSO | Taux de connexions via SSO / total | **≥ 95 %** | M+5 | Dev 1 |
| **O-06** | Garantir l'accessibilité | Erreurs critiques axe-core sur parcours critiques | **0** | M+4 | Dev 1 |

## Pourquoi ces six objectifs

**O-01** est l'objectif contractuel du sponsor. Sans lui, le projet n'a pas de valeur
métier. Il est porté techniquement par l'Epic E3 (Commandes & Support) et mesuré par
event sourcing sur le cycle "demande créée → première réponse".

**O-02** est la contrainte de temps. Sans tenir M+4, on perd la fenêtre commerciale
avec les deux grands partenaires en M+5.

**O-03** matérialise la **maîtrise économique**. Le CPI sera reporté à chaque CoPil
mensuel. Seuil d'alerte fixé à 0,90 (cf. constitution §IV).

**O-04** matérialise la **maîtrise sécurité**. Notre obligation envers le RSSI et la
condition pour la MEP.

**O-05** matérialise l'**adoption métier**. Un SSO techniquement bon mais non utilisé
n'a aucune valeur. Mesure post-MEP, mais préparation amont (FAQ, accompagnement).

**O-06** matérialise l'**inclusion** et l'accessibilité conformément à la constitution §VII.

## État d'avancement à M+2,5

État des six objectifs à mi-parcours :

| Objectif | État | Commentaire |
|---|---|---|
| O-01 (−20 % délai) | 🟡 **À mesurer post-MEP** | Instrumentation event sourcing en place depuis S3 (cf. KAN-33) |
| O-02 (MEP M+4) | 🟢 **En ligne** | M+1, M+2 tenus. Plan de bascule rédigé pour S7 |
| O-03 (CPI ≥ 0,95) | 🟢 **Tenu** | CPI 0,96 au CoPil M+2 |
| O-04 (0 vuln critique) | 🟡 **En cours** | SAST/DAST/SCA en CI depuis S2 (0 critique à ce jour) — pentest tiers prévu S6 |
| O-05 (95 % SSO) | 🟡 **À mesurer post-MEP** | Adoption-friendly : FAQ EN/FR en préparation pour S6 |
| O-06 (0 erreur a11y critique) | 🟡 **En cours** | axe-core bloquant en CI depuis S2 ; audit manuel S6 |

Le détail des KPI est dans `pilotage/kpi-tableau-de-bord.md`.
