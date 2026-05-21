# Tasks — WBS exhaustif

Ce dossier présente le **Work Breakdown Structure** sous une forme narrative,
fichier par Epic. La source de vérité opérationnelle reste **Jira** (projet
`projet-num`, clé `KAN`).

## Lecture recommandée

1. Commencer par `00-vue-ensemble.md` — synthèse, répartition équitable, état
   global du backlog
2. Lire les Epics dans l'ordre des sprints (E0, E1, E2…) ou dans l'ordre du temps
   restant à courir (E5, E4, E7 prioritaires pour la MEP M+4)
3. Chaque Epic référence ses **tickets Jira** par leur clé (KAN-X) — cliquer pour
   voir l'état temps réel sur le board

## Vue par sprint à M+2,5

```
Sprint   Epic principal      Statut Epic        Statut activités
─────────────────────────────────────────────────────────────────
S0       E0 Cadrage          ✅ Cadrage clos    Toutes stories ✅
S1       E1 Fondations       ✅ Terminé        Toutes stories ✅
S2       E2 SSO 1ère moitié  ✅ Terminé        OIDC, SLO, refresh ✅
S3       E2 SSO complet      ✅ Terminé        RBAC ✅, Users en revue
   ↑ NOUS SOMMES ICI ↑
S4       E3 Commandes        🔄 En cours       KAN-32 ✅ mergée, KAN-33 en revue, KAN-34 à venir
S5       E4 Facturation      ⏳ À venir         Préparatifs : atelier AT-02, revue compta
S6       E5 Notif/UX/A11Y    ⏳ À venir         CR-001 : −1 story
S7       E7 MEP              ⏳ À venir         Préparatifs : RFP pentest, plan bascule
S8       E8 RETEX projet     ⏳ À venir         RETEX projet · Rapport final v2 · Bilan KPI · Capitalisation & playbook
```

## Vue par membre à M+2,5

### Dev 3

- Epic owner : E3 (Commandes/Support), E4 (Facturation), E7 (MEP)
- En cours actuel : PR KAN-33 (API Support) ouverte lundi soir 27/07, review Dev 2 + Dev 1
- Prochains : KAN-37 + préparation Facturation S5
- Clôture S8 : KAN-55 — RETEX MEP + clôture hypercare + passation RUN DSI

### Dev 2

- Epic owner : E1 (Fondations) ✅, E2 (SSO) ✅, E6 (Qualité — continu)
- En cours actuel : KAN-42 (SAST/DAST/SCA), plan k6 S6, RFP pentest, KAN-51 journal d'incidents
- Prochains : pentest tiers S6, runbook S7
- Clôture S8 : KAN-54 — Capitalisation apprentissages & playbook équipe

### Dev 1

- Epic owner : E0 (Cadrage — continu), E5 (Notif/UX), E8 (RETEX — continu)
- En cours actuel : KPI dashboard, registre risques, préparation S4 front (KAN-34)
- Prochains : ateliers AT-02 (animation compta soutien Dev 3), AT-03 (animateur)
- Clôture S8 : KAN-53 — Bilan KPI projet & analyse des écarts globaux
