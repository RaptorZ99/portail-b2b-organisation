# Incident I-02 — Glissement périmètre facturation

**Date détection** : lundi 13 juillet 2026, 11h00 (S3 semaine 2, anticipation revue compta)
**Date résolution (décision)** : mercredi 15 juillet 2026 (CoPil M+2, fin S3)
**Type** : Projet
**Sévérité** : 2 (élevée — risque sur jalon M+3 et MEP M+4)
**Owner** : Dev 1 (PM)
**Risque associé** : R-02 (glissement charge facturation) + R-08 (PDF non conforme)
**Ticket Jira de suivi** : commentaire sur [KAN-35](https://projet-num.atlassian.net/browse/KAN-35) + Change Request CR-001 sur [KAN-41](https://projet-num.atlassian.net/browse/KAN-41)
**Référence journal** : [KAN-51](https://projet-num.atlassian.net/browse/KAN-51)

## Contexte

L'action critique "inviter la compta au cadrage facturation S5" flaguée au RETEX S2 (1er juillet) est restée en file d'attente sans owner explicite pendant la première semaine de S3. Dev 3 a finalement pris l'initiative en milieu de S3 et a organisé une session préparatoire avec la responsable comptabilité le **lundi 13 juillet à 11h** (S3 semaine 2). Objectif : valider le template PDF de facture et la stratégie sur les mentions légales.

La revue a révélé que **3 mentions légales obligatoires manquaient au scope** :

1. **Auto-liquidation TVA UE** (article 289-VIII CGI) — obligatoire pour les partenaires UE soumis à autoliquidation.
2. **Pénalités de retard + indemnité forfaitaire 40 €** (Décret 2012-1115) — obligatoire B2B France.
3. **"Conditions Générales de Vente disponibles sur demande"** — obligatoire B2B.

L'estimation initiale (5 pts pour la story PDF facture) ne couvre que les mentions de base. Inclure ces 3 mentions ajoute un **moteur de règles métier** qui décide quelle mention afficher selon le pays + statut TVA + nature de la transaction.

**Charge supplémentaire estimée** : 8 points sur le sprint S5, qui était déjà à capacité.

## Symptômes observés

- Revue compta lundi 13/07 : 3 mentions manquantes identifiées
- Estimation rapide Dev 3 : +8 pts sur S5 (déjà à 60 pts capacité)
- Risque de débordement sur S6 → glissement potentiel MEP M+4

## Impact

Si rien n'est fait :

- Soit **émission de factures non conformes légalement** (risque amende + image)
- Soit **débordement sur S6** qui compromet les autres livrables S6 (notifications, i18n, accessibilité, pentest)
- Soit **glissement de la MEP M+4** (inacceptable, engagement contractuel partenaires M+5)

Aucune des trois options brutes n'est acceptable.

## Options examinées

### Option A — Ajouter les 3 mentions au sprint S5 et reporter une story en v1.1 (CR-001)

- **Sources (FR)** : DGFiP "Mentions obligatoires des factures B2B" — bofip.impots.gouv.fr
- **Sources (FR)** : Article 289 CGI + Décret 2012-1115 — légifrance.gouv.fr
- **Pour** : conformité légale assurée, MEP M+4 tenue, mécanisme MoSCoW (Could → Won't) utilisé proprement, levier accepté dès le cadrage
- **Contre** : "Dashboard partenaire" (US6 Could-v1) est reporté en v1.1 — perte côté UX
- **Recommandation équipe** : ✅

### Option B — Reporter les mentions en v1.1 (post-MEP)

- **Pour** : libère immédiatement la charge S5
- **Contre** : **risque légal et réputationnel inacceptable** — émettre des factures non conformes pendant 1-2 mois post-MEP
- **Décision** : **rejeté immédiatement**

### Option C — Demander un délai de MEP (M+4 → M+4,2 ou M+5)

- **Pour** : permet d'inclure tout le scope initial
- **Contre** : engagement contractuel partenaires M+5 compromis, image sponsor affectée, perte de confiance
- **Décision** : **rejeté** — MEP M+4 figée explicitement par sponsor en CoPil M+0

### Option D — Sous-traiter le développement des mentions à un dev externe

- **Pour** : libère l'équipe interne
- **Contre** : coût (~5 k€ non budgétés), lead time (sélection + onboarding ≥ 1 sem.), problème de qualité (mentions légales = sensibilité forte)
- **Décision** : **rejeté** (mauvais ratio coût/bénéfice)

## Décision retenue

**Option A — Change Request CR-001 : Report de US6 "Dashboard partenaire" en v1.1**, libérant 8 pts de marge sur S6 (qui auraient porté cette story). Ces 8 pts sont réalloués au sprint S5 pour intégrer les 3 mentions manquantes.

Décision validée en **CoPil M+2 (mercredi 15 juillet 2026, fin S3)** par le sponsor sans réserve. PV signé le jour même.

## Mise en œuvre

| Action | Owner | Deadline | Statut |
|---|---|---|---|
| Rédiger CR-001 formel (motif, options, impact, recommandation) | Dev 1 | mardi 14/07 18h | ✅ Fait mardi 14h |
| Présenter au CoPil M+2 mercredi 15/07 | Dev 1 | mercredi 15/07 14h | ✅ Validé |
| Labelliser KAN-41 `wont-v1`, déplacer backlog v1.1 | Dev 3 | mercredi 15/07 soir | ✅ Fait |
| Animer atelier AT-02 *Facturation B2B & légal* | Dev 3 | jeudi 30/07 (début S5) | 🔄 Planifié dans 2 semaines |
| Inviter la compta au Sprint Planning S5 | Dev 3 | jeudi 30/07 | ⏳ Planifié |
| Mettre à jour le scope de KAN-35 avec les 3 mentions | Dev 3 | jeudi 30/07 | ⏳ Planifié |
| Communication équipe sur l'apprentissage processus | Dev 1 | lundi 13/07 | ✅ Slack + tableau "Actions critiques RETEX" instauré le jour même |

## Mesures de mitigation préventives

1. **Process** : la compta est désormais Consultée dès le cadrage de toute story facturation (modification RACI, cf. `plan/05-raci.md`).
2. **Tableau "Actions critiques RETEX"** en haut du board Scrum — toute action issue d'un RETEX avec mention "critique" est suivie en Daily, pas seulement listée.
3. **Atelier AT-02** déclenché cette semaine (au lieu d'attendre M+3) — l'équipe est mise au niveau en avance.
4. **Pattern "moteur de règles légales"** documenté dans une note d'architecture pour les futures évolutions (TVA UE, mentions selon pays, etc.).

## RETEX intégré (au CoPil M+2 et au futur RETEX S4)

**Plus** :

- **Détection précoce** (S3 sem 2, 4 semaines avant S5) grâce à l'exécution finalement aboutie de l'action critique RETEX S2 *("inviter la compta en amont")*. Sans cela, ces 3 mentions auraient été découvertes en fin S5, juste avant la MEP.
- **Anticipation Dev 3** : c'est lui qui a organisé la revue en S3 sans attendre une re-flagaison au RETEX S3, faisant preuve d'initiative.
- **Décision MoSCoW utilisée proprement** : le mécanisme prévu au cadrage (Could → Won't) a fonctionné.
- **Transparence sponsor** : sponsor informé immédiatement (un jour avant le CoPil M+2), options claires présentées, décision validée sans friction.

**Delta** :

- **L'action RETEX S2 "Inviter la compta"** est restée 12 jours en file d'attente sans owner explicite (du 01/07 au 13/07). Apprentissage : tableau "Actions critiques RETEX" avec suivi en Daily, instauré le 13/07 (jour de la détection).
- **La compta aurait dû être impliquée dès le cadrage M+0**. Pour ce projet, trop tard. Pour le prochain projet, la matrice RACI est mise à jour.

**Apprentissages formalisés** :

- *"Toute évolution sur la facturation FR doit passer par une revue compta dès le cadrage de la story"* — ajouté à la DoR custom pour les stories Epic E4.
- *"Une action RETEX critique a un owner explicite, une deadline, et un suivi Daily"* — ajouté au process RETEX.
- *"Le mécanisme MoSCoW est notre soupape de sécurité — l'utiliser sans culpabilité quand le scope dérive pour des raisons valables"* — ajouté à la culture équipe.

## Sources consultées (FR + EN)

- **FR** : DGFiP — *Mentions obligatoires des factures B2B* — bofip.impots.gouv.fr
- **FR** : Article 289 + 289-VIII CGI — légifrance.gouv.fr
- **FR** : Décret 2012-1115 — Pénalités de retard
- **FR** : Article 1737 CGI — Sanctions non-conformité
- **FR** : CCI France — Guides pratiques B2B
- **EN** : KPMG Global — *European VAT Compliance*
- **EN** : VATBox documentation — moteur de règles TVA

## Impact final

- **Temps consommé sur la résolution** : ~1 j × 3 ETP (réunions, analyse, CR) = ~2 k€ de charge sur la provision aléas (sur 25,8 k€ disponibles)
- **Périmètre v1 réduit de 8 pts** (US6 Dashboard partenaire reportée v1.1)
- **MEP M+4 préservée**
- **Apprentissage processus pérenne** (compta dans RACI cadrage, tableau Actions critiques RETEX)

**Bilan** : incident projet géré avec maturité. Le sponsor a souligné en CoPil : *"C'est exactement comme ça que je veux que mes équipes gèrent les imprévus."*
