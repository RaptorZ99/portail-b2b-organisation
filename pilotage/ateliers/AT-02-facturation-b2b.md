# AT-02 — Atelier "Facturation B2B & conformité légale FR"

**Date prévue** : jeudi 30 juillet 2026, 14h00 — 15h30 (premier jour du sprint S5)
**Durée** : 90 minutes
**Animateur** : Dev 3
**Participants attendus** : Dev 3 (animateur), Dev 2, Dev 1, **invitée : Resp. Comptabilité**
**Ticket Jira** : [KAN-67](https://projet-num.atlassian.net/browse/KAN-67) (Task AT-02) · parent [KAN-49](https://projet-num.atlassian.net/browse/KAN-49) (Story 4 ateliers)
**Statut** : ⏳ **Planifié cette semaine** (anticipé suite à I-02)

## Pourquoi maintenant

Cet atelier était initialement prévu à mi-S5 (mi-août) mais a été **anticipé d'environ 2 semaines au tout début S5** (jeudi 30/07, jour de démarrage du sprint S5) suite à l'incident I-02 (cf. [`pilotage/incidents/I-02-glissement-facturation.md`](../incidents/I-02-glissement-facturation.md)).

Constat post-I-02 : avant de coder la facturation en S5, l'équipe doit **maîtriser les mentions légales** et le pattern *"moteur de règles"* qui décide quelle mention afficher selon le contexte.

## Objectifs de l'atelier

À la fin de l'atelier, chaque participant doit être capable :

1. D'énumérer **les 11 mentions légales obligatoires** sur une facture B2B française (8 initialement dans le scope + 3 découvertes via I-02).
2. De comprendre les **cas particuliers** (auto-liquidation TVA UE, mentions spécifiques fournisseur, micro-entreprise).
3. De comprendre le **pattern "moteur de règles légales"** à implémenter sur KAN-35.
4. De connaître les **sources officielles** (DGFiP, BOFiP, Légifrance) à consulter pour les évolutions.

## Programme

### 1. Théorie (30 min) — animé par Dev 3 + intervention compta

**Mentions obligatoires "de base"** (toutes factures B2B FR) :

- N° SIRET + forme juridique + capital social
- N° TVA intracommunautaire
- Date d'émission + n° facture séquentiel
- Nom + adresse + SIRET client
- Description précise des prestations / produits
- Total HT, TVA, total TTC
- Pénalités de retard + indemnité forfaitaire 40 € (Décret 2012-1115)
- CGV *"disponibles sur demande"*

**Mentions conditionnelles** (selon contexte) :

- Auto-liquidation TVA UE (art. 289-VIII CGI) si client UE assujetti
- Mention *"TVA non applicable, art. 293 B du CGI"* si fournisseur micro-entreprise
- Mention spécifique secteur (bâtiment, autoliquidation TVA art. 283-2 nonies)

**Pénalités en cas de non-conformité** : amende de 15 € par mention manquante, plafonnée à 25 % du montant facturé (art. 1737 CGI).

### 2. Hands-on (45 min)

- **Cas pratique 1** : facture client FR PME — quelles mentions ?
- **Cas pratique 2** : facture client BE soumis à autoliquidation — quelles mentions ?
- **Cas pratique 3** : revue d'une facture réelle (anonymisée) émise par la comptabilité — vérification collective de la conformité
- **Spike collectif** : esquisse du moteur de règles `legal_mentions_engine` en pseudo-code (entrée : client + transaction, sortie : liste de mentions)

### 3. Q/R + quiz (15 min)

- 8 questions QCM sur les mentions obligatoires
- 2 questions cas pratique
- Discussion ouverte avec la compta

## Préparatifs (S3 sem 2 → 30/07)

- [x] Compta confirme sa disponibilité (réponse mercredi 15/07, jour CoPil M+2)
- [x] Dev 3 consolide les sources : DGFiP, BOFiP, Légifrance, Décret 2012-1115
- [x] Dev 3 prépare 3 exemples réels (anonymisés) avec la compta
- [ ] Dev 3 finalise les slides (deadline mercredi 29/07 soir)
- [ ] Compta apporte 1 facture *"modèle"* déjà émise pour analyse collective
- [ ] Quiz rédigé (10 questions, format AT-01) — deadline mercredi 29/07

## Sources de référence

### FR (officielles)

- **DGFiP** — *Mentions obligatoires des factures B2B* — bofip.impots.gouv.fr
- **Article 289 du CGI** (Code Général des Impôts) — légifrance.gouv.fr
- **Article 289-VIII CGI** (auto-liquidation TVA UE) — légifrance.gouv.fr
- **Décret 2012-1115** (pénalités de retard + indemnité forfaitaire) — légifrance
- **Article 1737 CGI** (sanctions non-conformité)
- **CCI France** — Guides pratiques B2B

### EN (complémentaire)

- *European VAT Compliance* — KPMG Global (EN)
- VATBox documentation (EN)

## Critères de succès

- **Présence ≥ 80 %** (cible : 4/4 personnes — 3 équipe + compta)
- **Quiz moyen ≥ 80 %** post-atelier
- **Sortie de l'atelier** : moteur de règles esquissé, sources documentées, compta engagée pour revue S5

## Impact attendu sur les compétences

| Membre | Compétence "Facturation B2B / FR" | Niveau avant | Niveau cible post-atelier |
|---|---|---|---|
| Dev 3 | – | 1 | **3** (expert MEP) |
| Dev 2 | – | 0 | 1 |
| Dev 1 | – | 1 | 2 |

## Suivi post-atelier (à effectuer après le 30/07)

- Compte-rendu publié sur Confluence
- Quiz : score par participant + identification des points à clarifier
- Mise à jour matrice compétences
- Document *"Mentions légales applicables au Portail B2B v1"* produit (input pour KAN-35 S5)

## Impact processus

Cet atelier illustre l'amélioration continue de l'équipe : l'incident I-02 n'est pas subi mais transformé en opportunité de montée en compétence. La compta, jadis "oubliée" du processus, devient désormais membre du dispositif d'apprentissage projet.
