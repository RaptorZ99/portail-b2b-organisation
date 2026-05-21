# Hypothèses & contraintes

## Hypothèses de cadrage

Le plan projet repose sur dix hypothèses formellement validées avec le
sponsor en CoPil M+0. Chacune fait l'objet d'un risque associé (cf.
`plan/09-registre-risques.md`).

| ID | Hypothèse | Statut M+2,5 | Risque associé |
|---|---|---|---|
| H-01 | L'IdP corporate (Keycloak en l'occurrence) est disponible et conforme OIDC | ✅ Vérifiée S1 (SPIKE-01) | R-01 mitigé |
| H-02 | Le CRM et l'ERP exposent des API ou webhooks consommables | ✅ Confirmée S1 (SPIKE-03) | R-09 mitigé |
| H-03 | L'équipe DevOps DSI fournit cluster k8s + DB managée + secret manager | ✅ Opérationnel depuis S1 | R-13 mitigé |
| H-04 | Le panel test partenaire (5 à 10) sera constitué pour la béta M+3 | ✅ 5 partenaires recrutés en S1 | n/a |
| H-05 | Les mentions légales facturation seront fournies par la compta en M+1 | ❌ **Partiellement** — la compta est sortie tardivement (cause I-02) | R-02 réalisé |
| H-06 | Le PSP réel est sélectionné post-v1 (out of scope) | ✅ Confirmé | n/a |
| H-07 | La migration des partenaires existants se fait via SCIM ou CSV initial | ⏳ Planifié S6 | n/a |
| H-08 | L'équipe (3 ETP) est dédiée 100 % pendant 4 mois | ✅ Tenue à ce jour | R-03 mitigé |
| H-09 | Le sponsor est dispo 1 h / mois en CoPil + asynchrone | ✅ Très impliqué | n/a |
| H-10 | Les outils (Jira, Confluence, Git, IDE, CI/CD) sont dispo dès J0 | ✅ OK | n/a |

L'hypothèse H-05 a été **partiellement invalidée** : la comptabilité a transmis les
mentions légales en S5, pas en S2, ce qui a déclenché l'incident I-02.
Apprentissage formalisé (RETEX S5) : inviter systématiquement la compta dès le
cadrage initial sur les projets de facturation.

## Contraintes (figées par le sponsor)

### Contrainte de temps

- **MEP v1 à M+4** — non négociable, conditionne l'engagement contractuel partenaires M+5. Tout glissement implique un Change Request formel CoPil avec proposition de réduction de scope (MoSCoW).

### Contrainte de budget

- **Budget cible 284 k€** sur 4 mois (3 ETP × 4 mois × 20 k€ + infra + outils + pentest + provision 10 %)
- **CPI ≥ 0,95** attendu, seuil d'alerte 0,90

### Contraintes de conformité

- **RGPD** : droit d'accès, droit à l'effacement, registre traitement, bandeau cookies. Audit DPO avant MEP.
- **OWASP Top 10** : pentest tiers boîte grise avant MEP, 0 vulnérabilité critique / élevée tolérée à la MEP.
- **WCAG 2.1 AA** sur parcours critiques (login, commandes, factures). 0 erreur critique axe-core tolérée.
- **Article 289 CGI** : mentions légales facturation FR (validation comptabilité).

### Contraintes techniques

- **Stack DSI imposée** : Kubernetes (cluster mutualisé), PostgreSQL (DB managée), Redis (cache), S3-compatible (stockage). Choix retenu en accord avec la DSI : Node.js 20 / TypeScript / Fastify côté API, Next.js / React 18 côté front.
- **CI/CD** : GitHub Actions (alignement convention DSI) + Argo CD pour le déploiement k8s.
- **Observabilité** : Grafana + Prometheus + Loki (stack mutualisée DSI).

### Contraintes RH

- **Équipe de 3** seulement. Impose un Scrum dimensionné, avec rotation des rôles (PM / PO / Tech Lead) pour développer la polyvalence et limiter le bus factor (cf. R-03).
- **Calendrier** : pas de période de congés équipe pendant les 4 mois.

### Contraintes externes

- **Calendrier IdP corporate** : déploiement du realm partenaire prévu fin S1 par l'équipe identité (validé). Tout glissement de leur côté impacte le chemin critique (R-01).
- **Calendrier comptabilité** : revue mentions légales en S5 — c'est ce qui a déclenché I-02.
- **Disponibilité cabinet pentest** : RFP léger lancé en S5, sélection prévue S6.
