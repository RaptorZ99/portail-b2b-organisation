# Critères de succès (SC)

Les SC sont **technology-agnostic** et **mesurables**. Ils répondent à : "Comment
saurons-nous que le projet est réussi ?"

## Mesures business

- **SC-001** — Réduction du délai de traitement des demandes partenaires de **≥ 20 %**
 (median demande → réponse mesuré sur 30 demandes panel test post-MEP vs baseline
 pré-projet 4,2 j ouvrés).
 → KPI sponsor principal, objectif O-01.

- **SC-002** — Taux d'utilisation SSO **≥ 95 %** des connexions partenaires à M+5.
 → Objectif O-05.

- **SC-003** — Réduction des tickets support "mot de passe / login" **≥ 60 %** à M+6
 par rapport à la baseline pré-projet.

- **SC-004** — Délai moyen de paiement des factures partenaires réduit de **≥ 15 %**
 à M+6 (effet self-service + relances auto).

## Mesures usage

- **SC-010** — **≥ 70 % des partenaires actifs** ont fait ≥ 1 connexion dans le mois
 suivant la MEP.

- **SC-011** — **≥ 50 %** des factures payables sont consultées via le portail (vs
 email PDF traditionnel).

## Mesures qualité

- **SC-020** — **0 vulnérabilité critique ou élevée** détectée par le pentest tiers
 avant MEP (toutes corrigées si présentes).
 → Objectif O-04.

- **SC-021** — Taux d'erreur 5xx **< 0,5 %** des requêtes API sur 7 jours glissants.

- **SC-022** — p95 latence API **≤ 200 ms** (mesure continue post-MEP).

- **SC-023** — CSAT (Customer Satisfaction) **≥ 4 / 5** sur enquête post-MEP envoyée
 à tous les partenaires actifs.

- **SC-024** — **0 erreur critique axe-core** sur les parcours critiques en
 production.
 → Objectif O-06.

## Mesures projet (gouvernance)

- **SC-030** — **SPI ≥ 0,95** et **CPI ≥ 0,95** à chaque jalon M+1 → M+4.

- **SC-031** — **0 jalon majeur manqué** de plus de 5 jours ouvrés.

- **SC-032** — Taux de "tickets respectant DoR à l'entrée sprint" **≥ 90 %**.

- **SC-033** — Vélocité stabilisée sur les 3 derniers sprints (écart ≤ 15 %).

- **SC-034** — Score moyen RETEX "j'ai appris quelque chose ce sprint" **≥ 4 / 5**.

- **SC-035** — Présence ≥ 80 % sur les ateliers techniques + quiz post-atelier moyen
 ≥ 80 %.

## Synthèse à M+2,5

| Type | SC | Cible | Valeur actuelle | Statut |
|---|---|---|---|---|
| Business | SC-001 délai traitement | −20 % | À mesurer post-MEP (instrumentation OK) | 🟡 |
| Business | SC-002 SSO | ≥ 95 % | À mesurer post-MEP | 🟡 |
| Qualité | SC-020 vuln. pentest | 0 | 0 (à confirmer S6) | 🟢 |
| Qualité | SC-021 5xx | < 0,5 % | 0,1 % (staging) | 🟢 |
| Qualité | SC-022 p95 API | ≤ 200 ms | 178 ms (staging) | 🟢 |
| Projet | SC-030 SPI/CPI | ≥ 0,95 | SPI 0,96 / CPI 0,96 | 🟢 |
| Projet | SC-031 jalons | 0 manqué > 5 j | 0 | 🟢 |
| Projet | SC-032 DoR | ≥ 90 % | 94 % moyenne S1-S3 | 🟢 |
| Projet | SC-033 vélocité | écart ≤ 15 % | écart 8 % (58/64/61 pts) | 🟢 |
| Projet | SC-034 RETEX | ≥ 4 / 5 | 4,3 (moy S1-S3) | 🟢 |
| Projet | SC-035 ateliers | ≥ 80 % | 100 % présence, 90 % quiz (AT-01) | 🟢 |

**Synthèse** à mi-parcours, **aucun critère de succès projet n'est en alerte**.
Les critères business et la moitié des critères qualité sont encore à mesurer
(post-MEP), mais les indicateurs précurseurs (instrumentation, sécurité, perf) sont
au vert.
