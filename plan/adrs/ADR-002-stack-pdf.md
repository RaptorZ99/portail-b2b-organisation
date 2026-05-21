# ADR-002 — Stack de génération PDF facture

**Statut** : Accepted
**Date** : 2026-06-12 (fin S1, post SPIKE-02)
**Auteur principal** : Dev 3
**Consulté** : Comptabilité (informellement à ce moment-là, formellement en S5)

## Contexte

Le module facturation doit produire des PDFs conformes aux mentions légales FR
(article 289 CGI) en moins de 3 secondes p95. Plusieurs approches sont envisageables.

## Options examinées (SPIKE-02, 1 j)

Bench réalisé sur 100 PDFs représentatifs :

1. **Puppeteer (HTML → PDF via Chromium headless)** — perf : 1,2 s/PDF (médian)
2. **PDFKit (programmatique impératif)** — perf : 0,4 s/PDF mais code lourd à
   maintenir
3. **WeasyPrint (CSS Paged Media, runtime Python)** — perf : 1,8 s/PDF + ajout d'un
   runtime Python à maintenir
4. **API SaaS (DocRaptor, PDFShift)** — perf : ~2 s + dépendance externe + coût

## Décision

**Puppeteer (HTML → PDF)** avec template HTML/CSS dédié.

**Pourquoi** :

- **Performance** : 1,2 s médian → bien sous le SLO 3 s p95.
- **Maintenabilité** : le template est du HTML/CSS, modifiable par le front-end
  Dev 1 sans changer de stack.
- **Conformité** : permet d'utiliser tous les éléments visuels nécessaires (logo,
  signature, QR code paiement, tampon "PAYÉ", filigrane "DUPLICATA").
- **Stack uniforme** : Node.js partout, pas besoin d'ajouter Python.
- **Coût** : aucun coût additionnel (open source).

**Pourquoi pas PDFKit** : code impératif lourd, modifier le template est complexe,
moins de flexibilité.

**Pourquoi pas WeasyPrint** : ajoute une stack Python à maintenir, perf moins bonne.

**Pourquoi pas SaaS** : dépendance externe non négociée, coût récurrent, exfiltration
de données financières chez un tiers (RGPD).

## Conséquences positives

- Template HTML/CSS modifiable rapidement (changement de mentions légales, ajout de
  visuels)
- Stack uniforme (Node.js, déjà connue de l'équipe)
- Tests possibles via snapshots (Playwright sur le rendu PDF→PNG)

## Conséquences négatives

- Chromium embarqué consomme de la RAM (~150 Mo par worker) → besoin de tuning
  cluster k8s
- Génération longue (1,2 s) → mise en cache S3 indispensable (FR-027)
- Risque de divergence rendu si on upgrade Chromium → tests visuels en CI

## Mesures de mitigation

- Pool de workers Puppeteer (BullMQ + N workers, scaling)
- Cache PDF en S3 avec signed URL réutilisée 24 h (FR-027)
- Snapshot test du rendu HTML→PDF en CI (Playwright)
- Versionnement des mentions légales (`Invoice.legal_mentions_version`)

## Sources consultées

- DGFiP — "Mentions obligatoires des factures B2B" (FR) — bofip.impots.gouv.fr
- Article 289 du Code Général des Impôts (FR) — Légifrance
- Puppeteer documentation (EN) — puppeteer.dev
- PDFKit documentation (EN) — pdfkit.org
- WeasyPrint documentation (EN) — weasyprint.org
- Benchmark interne SPIKE-02 (100 PDFs, mesures p50/p95/p99)

## Tickets Jira associés

- KAN-57 (SPIKE-02)
- KAN-35 (API Factures + PDF)
- AT-02 (Atelier Facturation B2B & légal — S4, animé Dev 3)

## Évolution post-décision

**Note S5** : la décision sur la stack a tenu, mais l'incident I-02 a révélé qu'il
manquait des mentions légales (auto-liquidation TVA UE art. 289-VIII CGI). Pas un
problème de stack — un problème de scope sur les règles métier. Voir
`pilotage/incidents/I-02-glissement-facturation.md`.
