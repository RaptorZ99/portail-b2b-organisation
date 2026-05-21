# Plan de communication

## Principes directeurs

Notre approche de la communication repose sur quatre principes :

1. **Transparence par défaut** : toute information utile circule. Pas de rétention,
   pas de silos.
2. **Asynchrone d'abord, synchrone si besoin** : on respecte le temps de chacun. Les
   décisions structurantes passent par des écrits.
3. **Traçabilité systématique** : chaque décision est consignée. Jira + Confluence
   sont les sources de vérité.
4. **Adaptation à l'audience** : un sponsor n'a pas besoin du même niveau de détail
   qu'un développeur. On adapte le format.

## Matrice par audience

### Sponsor DSI

| Canal | Fréquence | Format | Owner |
|---|---|---|---|
| CoPil mensuel | 1 / mois | Présence physique ou visio 60 min + PV signé | Dev 1 |
| Rapport d'étape | 1 / mois | 1 page synthétique + annexes KPI (PDF) | Dev 1 |
| Alertes critiques | Ad hoc < 48 h | Email + Slack DM avec sponsor | Dev 1 |
| Communication informelle | Continu (peu) | Email asynchrone, réponse < 24 h | Dev 1 |

Le sponsor a explicitement demandé du **synthétique**. Notre rapport tient en
1 page (corps) + N annexes consultables si besoin.

### Équipe projet (interne)

| Canal | Fréquence | Format | Owner |
|---|---|---|---|
| Daily | Quotidien | 15 min visio + Slack | Scrum Lead du sprint |
| Slack `#proj-portail-b2b` | Continu | Threads par sujet | Tous |
| Jira | Continu | Commentaires sur tickets | Tous |
| Confluence | Continu | Pages versionnées | Tous |
| Sprint Planning / Review / RETEX | Bi-hebdomadaire | Visio 90/60/45 min | Variable |

**Règle Slack** : réponse < 4 h en heures ouvrées. Pas d'attente le soir / WE.

### Métier Partenaires

| Canal | Fréquence | Format | Owner |
|---|---|---|---|
| Sprint Review (démo) | Bi-hebdomadaire | Visio 60 min sur staging | Dev 1 |
| Ateliers UX dédiés | À chaque grande feature | 90 min visio | Dev 1 |
| Newsletter projet | 1 / mois | Email 1 page | Dev 1 |

### DSI Architectes

| Canal | Fréquence | Format | Owner |
|---|---|---|---|
| Revue d'architecture | Initiale S1 + ad hoc | Visio + ADRs partagés | Dev 2 |
| Comité Tech (sur invitation) | Bi-mensuel | Visio 45 min | Dev 2 |
| ADRs publiés | Continu | Confluence | Dev 2 |

### RSSI

| Canal | Fréquence | Format | Owner |
|---|---|---|---|
| Revue sécurité formelle | M+2 + pré-pentest M+3 | Visio 90 min | Dev 2 |
| Dashboard sécurité (Grafana) | Continu | Accès lecture | Dev 2 |
| Rapports SAST/DAST/SCA | Hebdomadaire CI | Email auto | Dev 2 |
| Alertes vulnérabilités critiques | Ad hoc < 24 h | Email + Slack | Dev 2 |

### Comptabilité

| Canal | Fréquence | Format | Owner |
|---|---|---|---|
| Atelier AT-02 "Facturation B2B & légal" (KAN-67) | jeudi 30/07 | 90 min hands-on | Dev 3 |
| Revue PDF facture | S5 | Visio + échantillons | Dev 3 |
| Validation mentions légales | Continu post-S5 | Email + Confluence | Dev 3 |

**Apprentissage I-02** : la comptabilité aurait dû être impliquée dès le cadrage, pas
en S5. C'est ajouté à la liste des invités du prochain projet ; pour ce projet, le
décalage est traité par CR-001 et atelier dédié.

### Support N1

| Canal | Fréquence | Format | Owner |
|---|---|---|---|
| Plan de formation | S7 | Document Confluence | Dev 1 |
| Atelier formation | S7 | 2 h hands-on | Dev 1 |
| FAQ vivante | Continu post-MEP | Confluence | Dev 1 |

### DevOps DSI

| Canal | Fréquence | Format | Owner |
|---|---|---|---|
| Convention de service | Signée S1 | Document écrit | Dev 2 |
| Sync hebdo (informel) | 1 / semaine | Slack + visio si besoin | Dev 2 |
| Runbook | S7 | Confluence | Dev 2 |

### DPO / Légal

| Canal | Fréquence | Format | Owner |
|---|---|---|---|
| Revue RGPD | M+2 + S5 + pré-MEP | Visio + document | Dev 1 |
| Registre des traitements | Validé S6 | Document signé | Dev 1 |

### Partenaires B2B (panel test)

| Canal | Fréquence | Format | Owner |
|---|---|---|---|
| Newsletter "Portail B2B" | 1 / mois post-M+2 | Email 1 page + visuels | Dev 1 |
| Béta privée | S6 | Accès + formulaire feedback | Dev 1 |
| Annonce MEP | M+4 | Email + vidéo onboarding 3 min | Dev 1 |

## Modèles de communication écrite

### Rapport d'étape mensuel (sponsor)

```
┌───────────────────────────────────────────────────────────┐
│ RAPPORT D'ÉTAPE — Portail B2B — M+X (Sprint SY)           │
├───────────────────────────────────────────────────────────┤
│ Jalons   M+0✓  M+1✓  M+2✓  M+3⏳  M+4⏳   M+5⏳            │
│                                                           │
│ KPI      SPI 0,XX  CPI 0,XX  Vélocité XX pts             │
│          Risques top 5 : ...                              │
│                                                           │
│ HIGHLIGHTS                                                │
│   + ...                                                   │
│                                                           │
│ LOW-LIGHTS                                                │
│   − ...                                                   │
│                                                           │
│ DÉCISIONS DEMANDÉES                                       │
│   1. ...                                                  │
│                                                           │
│ PROCHAINS JALONS                                          │
│   ...                                                     │
└───────────────────────────────────────────────────────────┘
```

### PV de comité (modèle)

- Date, heure, lieu / visio
- Présents / Absents excusés
- Ordre du jour traité (avec résultat de chaque point)
- Décisions actées (avec owner et deadline)
- Action items (avec owner et deadline)
- Annexes
- Signatures (sponsor pour CoPil)

### Annonce de crise / incident

- Sujet : `[INCIDENT SEV-X] [Portail B2B] Symptôme`
- Impact partenaires (estimation)
- Cause connue / hypothèse en cours
- Workaround proposé
- ETA résolution
- Prochain update

## Plan de communication MEP (M+4)

Communication graduée vers les partenaires :

- **J-30** (M+3) : annonce "Nouveau portail B2B arrive le DD/MM" (email)
- **J-15** : invitation béta panel test (5 partenaires)
- **J-7** : email tous partenaires "Voici ce qui change pour vous"
- **J-1** : email tous partenaires "Fenêtre de bascule demain de Hh à Hh"
- **J+0 matin** : Slack interne + Twitter / LinkedIn entreprise
- **J+0 soir** : email "MEP réussie, accès actif"
- **J+1 à J+5** : reporting quotidien sponsor (Hypercare)
- **J+14** : RETEX MEP + clôture hypercare
- **J+30** : enquête CSAT (SC-023)

Tous les emails sortants sont rédigés en FR + EN.
