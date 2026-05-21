# Modèle de journal d'incident

Tout incident matérialisé (technique ou projet) est journalisé selon ce modèle. Le journal est versionné dans Confluence et référencé depuis Jira.

## Pourquoi un format formel

Nous avons quatre raisons de standardiser le format :

1. **Traçabilité** : un auditeur ou un futur membre de l'équipe peut lire l'historique et comprendre.
2. **Apprentissage** : la section RETEX force à expliciter ce qu'on a appris.
3. **Recherche FR/EN** : la section "Options examinées" oblige à documenter les sources externes consultées.
4. **Mesures préventives** : la section "Mitigation future" empêche de répéter le même problème.

## Le modèle

```markdown
# Incident I-XX — [Titre court explicite]

**Date détection** : YYYY-MM-DD HH:MM
**Date résolution** : YYYY-MM-DD HH:MM (durée : N j ouvrés)
**Type** : Technique / Projet
**Sévérité** : 1 (critique) / 2 (élevée) / 3 (modérée)
**Owner** : [Nom]
**Risque associé (si pertinent)** : R-XX (registre des risques)
**Ticket Jira** : KAN-XX

## Contexte
[Description neutre, faits, contexte temporel. Pas de blâme.]

## Symptômes observés
- [Symptôme 1]
- [Symptôme 2]

## Impact
[Impact concret sur le projet : retard, coût, qualité, satisfaction sponsor]

## Options examinées

### Option A — [Titre]
- **Sources (FR)** : [URL ou référence, titre, auteur]
- **Sources (EN)** : [URL ou référence, titre, auteur]
- **Pour** : ...
- **Contre** : ...

### Option B — [Titre]
- ...

### Option C — [Titre]
- ...

## Décision retenue
[Option X, par raison Y. Argumentation explicite.]

## Mise en œuvre

| Action | Owner | Deadline | Statut |
|---|---|---|---|
| ... | ... | ... | ... |

## Mesures de mitigation (préventif futur)
[Comment empêcher que ce type d'incident se reproduise]

## RETEX intégré
- **Plus** (ce qui a bien marché dans la résolution)
- **Delta** (ce qui aurait pu être mieux)
- **Apprentissages formalisés**

## Sources consultées (FR + EN)
Liste exhaustive avec lien et auteur, en distinguant les sources francophones et anglophones.
```

## Bibliographie utile pour les incidents techniques

Sources de référence à explorer en priorité lors d'un incident :

| Domaine | Sources FR | Sources EN |
|---|---|---|
| Auth / OIDC | – | RFC 6749, RFC 7519, RFC 7636, RFC 8252 ; OWASP ASVS 4.0 ; Keycloak docs ; Auth0 blog |
| Sécurité | CNIL, ANSSI guides | OWASP Top 10, OWASP SAMM, NIST SP 800 series |
| Performance | – | Google SRE Book, *Site Reliability Engineering* (O'Reilly), Brendan Gregg performance tools |
| Facturation B2B FR | DGFiP, Légifrance, BOFiP | – |
| Accessibilité | RGAA 4.1 (DINUM) | WCAG 2.1 (W3C), MDN ARIA, *Inclusive Components* (Heydon Pickering) |
| Observabilité | – | OpenTelemetry docs, *Distributed Systems Observability* (Cindy Sridharan, O'Reilly) |
| RGPD | CNIL guides | – |

## Incidents archivés

À M+2,5, deux incidents sont matérialisés :

- **I-01** — JWT validation intermittente (technique, S2) — résolu
- **I-02** — Glissement périmètre facturation (projet, anticipé en S3 sem 2 le 13/07, avant S5) — résolu via CR-001 au CoPil M+2 du 15/07

Voir les fichiers détaillés dans ce dossier.
