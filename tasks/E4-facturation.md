# Epic E4 — Facturation (lecture, PDF, paiement stub)

**Ticket Jira parent** : [KAN-11](https://projet-num.atlassian.net/browse/KAN-11)
**Owner** : Dev 3
**Sprints** : S5 (30/07 → 12/08)
**Estimation totale** : ~65 points (re-estimé à ~73 pts post I-02)
**Statut M+2,5** : ⏳ **À VENIR** (sprint S5 démarre jeudi 30/07, dans 3 jours)

## Objectif

Livrer le **module facturation v1** : consultation des factures, génération PDF
conforme aux mentions légales FR, paiement marketplace en stub fonctionnel
(intégration PSP réelle reportée v1.1). Couvre US3, US4, US8 et FR-020 à FR-035.

## Stories planifiées

| Ticket | Titre | Statut | Sprint | Notes |
|---|---|---|---|---|
| [KAN-35](https://projet-num.atlassian.net/browse/KAN-35) | API Factures + génération PDF conforme FR | ⏳ À faire | S5 | Atelier compta AT-02 préalable |
| [KAN-36](https://projet-num.atlassian.net/browse/KAN-36) | Paiement marketplace (stub) — adapter + idempotence | ⏳ À faire | S5 | Pattern adapter pour PSP v1.1 |
| [KAN-37](https://projet-num.atlassian.net/browse/KAN-37) | Front Factures + workflow Paiement + Export CSV | ⏳ À faire | S5 | Dev 1 sur le front |

## Stories à raffiner (sprint S5)

À M+2,5, les stories de l'Epic E4 sont en statut **À faire** mais non encore
raffinées : elles passeront en Sprint Planning S5 (jeudi 30/07, jour de démarrage
du sprint S5) pour finalisation des critères d'acceptation post atelier AT-02 du
même jour et revue compta.

## Critères d'acceptation Epic

- [ ] PDF généré conforme mentions légales FR en < 3 s p95
- [ ] Liste factures filtrable par période / statut / montant
- [ ] Paiement idempotent (clé fonctionnelle)
- [ ] Service comptabilité valide les PDFs
- [ ] Export CSV fonctionnel

## Préparatifs en cours (M+2,5)

L'Epic n'est pas encore actif en delivery, mais **trois préparatifs sont déjà en
cours** :

1. **Atelier AT-02 "Facturation B2B & conformité légale FR"** prévu jeudi prochain (30/07, début S5 — KAN-67), animé par Dev 3. C'est le rattrapage de l'erreur de timing I-02 (mentions légales).

2. **Revue préalable avec la comptabilité** déjà tenue le **lundi 13/07** (qui a déclenché la détection de I-02). Une seconde revue de validation est prévue avant Sprint Planning S5. Objectif : valider en amont les 11 mentions légales obligatoires (au lieu des 8 prévues initialement — cf. I-02).

3. **Spike PDF v2** : Dev 3 profite de la disponibilité S4 (pic activité plutôt sur Dev 1 et Dev 2) pour finaliser le template HTML/CSS de facture. La base du SPIKE-02 est conservée, on enrichit avec les mentions découvertes.

## Risques attachés à cet Epic

- **R-02** (Glissement charge facturation) — partiellement réalisé via I-02, ramené à 🟡 8 après CR-001
- **R-08** (PDF non conforme légalement) — mitigé par revue compta + atelier AT-02
- **R-10** (RGPD) — registre traitements de la facturation à finaliser S6
