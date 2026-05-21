# Parties prenantes

Identifier les parties prenantes était la première étape de notre cadrage. Nous
avons consacré la première séance de S0 à une cartographie systématique, puis
positionné chacune sur une matrice pouvoir × intérêt pour calibrer notre stratégie
d'engagement.

## Cartographie

| Partie prenante | Représentant | Pouvoir | Intérêt | Type d'engagement |
|---|---|---|---|---|
| **Sponsor DSI** | DSI Adjointe | Élevé | Élevé | **Gérer de près** — CoPil mensuel, rapport d'étape 1 page, alertes < 48 h |
| **Métier Partenaires** | Responsable Relation Partenaires | Élevé | Élevé | **Gérer de près** — démos Sprint Review, ateliers UX, validation US |
| **DSI / Architectes** | Architecte Solutions | Élevé | Moyen | **Tenir satisfait** — revue d'architecture S1, ADRs partagées |
| **RSSI / Sécurité** | RSSI + équipe AppSec | Élevé | Élevé | **Gérer de près** — revue sécurité S2, pentest S6 |
| **Comptabilité** | Resp. Comptable | Moyen | Élevé | **Tenir informé activement** — revue PDF facture S5, mentions légales |
| **Équipe Support N1** | Lead Support | Moyen | Élevé | **Tenir informé activement** — plan de formation, FAQ, atelier S7 |
| **DevOps DSI** | Lead SRE | Moyen | Moyen | **Tenir informé** — convention de service, runbook |
| **Partenaires B2B (utilisateurs finaux)** | Panel test (5 à 10) | Faible | Élevé | **Tenir informé** — newsletter, béta S6, feedback structuré |
| **DPO / Légal** | DPO | Moyen | Élevé | **Tenir informé activement** — registre traitements, droits RGPD |
| **Direction Générale** | DG | Élevé | Faible | **Tenir satisfait** — reporting trimestriel via sponsor |

## Matrice pouvoir × intérêt

> *Placeholder visuel — produit dans Confluence + insertion dans le livrable final.*

```
              POUVOIR
                ▲
         ÉLEVÉ  │  [Tenir satisfait]              [Gérer de près]
                │  • DSI / Architectes            • Sponsor DSI
                │  • Direction Générale           • Métier Partenaires
                │                                  • RSSI / Sécurité
                │
         MOYEN  │  [Tenir informé]                [Tenir informé activement]
                │  • DevOps DSI                   • Comptabilité
                │                                  • Équipe Support N1
                │                                  • DPO / Légal
                │
         FAIBLE │  [Surveiller]                   [Tenir informé]
                │                                  • Partenaires B2B (panel)
                │
                └────────────┬───────────────┬───────────────┬──── INTÉRÊT ───►
                          FAIBLE          MOYEN           ÉLEVÉ
```

## Stratégie d'engagement détaillée

### Avec le sponsor (DSI Adjointe)

CoPil mensuel (60 min). Rapport d'étape 1 page synthétique + annexes KPI envoyé
24 h avant. Alertes Slack/email sous 48 h en cas d'écart franchi. Disponibilité
asynchrone du sponsor confirmée (réponse < 24 h ouvré). À M+2, le sponsor a validé
sans réserve nos 3 premiers rapports d'étape et signé le Change Request CR-001 sans
discussion grâce à la qualité de la justification (cf. incident I-02).

### Avec le métier partenaires

Démos en Sprint Review (toutes les 2 semaines), atelier UX dédié à chaque grande
feature (auth → S2, commandes → S3, factures → S5). Le métier a co-construit les
critères d'acceptation des US P1.

### Avec le RSSI

Revue sécurité formelle à M+2 (faite, ✅), pentest tiers à M+3 (planifié, KAN-43).
SAST/DAST/SCA en CI depuis S2 (cf. KAN-42), accessible au RSSI via le dashboard
Grafana qualité.

### Avec la comptabilité

Atelier dédié AT-02 "Facturation B2B & conformité légale" prévu jeudi 30/07
(premier jour du sprint S5 — KAN-67, animé par Dev 3, parent KAN-49). Revue
formelle du template PDF en S5 avant délivrabilité. Cette
partie prenante a été **insuffisamment associée au cadrage initial** — c'est l'une
des causes racines de l'incident I-02 (cf. `pilotage/incidents/I-02`).

### Avec le panel test partenaire

5 partenaires volontaires recrutés en S0–S1 (3 entreprises moyennes, 2 grands
comptes). Béta privée prévue S6. Premier feedback positif sur l'UX en démo S3
(cf. PV Sprint Review S3).
