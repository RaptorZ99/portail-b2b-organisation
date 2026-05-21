# Edge cases

Les cas limites identifiés en cadrage et raffinage, avec la décision retenue.

## Authentification

### IdP corporate indisponible

**Cas** : l'IdP (Keycloak corporate) est en maintenance ou en panne.

**Décision** : bandeau d'erreur clair sur la page de connexion, retry automatique
(3×), puis page de maintenance. **Pas de fallback mot de passe local** (décision
RSSI, validée en revue sécurité S2). Risque R-01 mitigé par mock IdP en dev +
contrat de service IdP négocié.

### Partenaire désactivé pendant la session

**Cas** : le CRM désactive un compte Partner alors qu'un User est connecté.

**Décision** : invalidation de la session à la **prochaine requête API**, redirect
vers une page "Accès suspendu, contactez support". Implémenté via vérification du
statut Partner dans le middleware authorization. Cf. KAN-29.

### Session expirée pendant un upload long

**Cas** : un User uploade une pièce jointe ≥ 5 Mo et sa session expire à mi-upload.

**Décision** : le client (front) détecte l'expiration via réponse 401 et propose une
re-auth transparente, sans perdre le formulaire en cours. Pattern "redirect with
return_to". UX testée en démo S2.

### Tokens compromis / forcés à révoquer

**Cas** : suspicion de compromission de tokens d'un partenaire.

**Décision** : Single Log-Out propagé à l'IdP (FR-002) + invalidation refresh tokens
côté API en < 1 min (FR-042). Procédure d'incident dans le runbook (KAN-46, S7).

## Commandes & support

### Partenaire avec 10 000+ commandes historiques

**Cas** : un grand partenaire historique a 10 000 commandes sur 5 ans.

**Décision** : **pagination obligatoire** côté UI (≤ 50/page) et côté API (FR-074
curseur opaque). Recherche/filtres côté serveur, index DB sur `partner_id +
created_at`. Validé par bench k6 S6.

### Double soumission de demande de support

**Cas** : un User clique 2 fois rapidement sur "Soumettre une demande".

**Décision** : **idempotence applicative** (clé `support.creation_token` côté form
front, vérifiée côté API). UX : bouton disabled pendant la requête + spinner.
Pattern documenté dans `plan/02-architecture.md`.

### Pièce jointe trop lourde ou type non autorisé

**Cas** : un User tente d'uploader un fichier > 10 Mo ou un .exe.

**Décision** : validation côté UI (feedback immédiat) **ET** côté API (allowlist
MIME + taille). Antivirus scan sur S3 (ClamAV en lambda) avant validation finale.
Si infecté : suppression silencieuse + notification interne. Cf. FR-012.

## Facturation

### Génération PDF qui échoue

**Cas** : le template PDF est corrompu, le service Puppeteer down, ou un caractère
spécial inattendu.

**Décision** : erreur loggée (Loki) + alerte sur tableau de bord interne + message
utilisateur "Téléchargement temporairement indisponible, ré-essayez dans quelques
minutes". Retry automatique en background (queue BullMQ). Le PDF est marqué comme
"à régénérer" dans la base. SLA fix : 4 h.

### Mention légale obligatoire non remplie

**Cas** : une facture est émise pour un partenaire UE soumis à auto-liquidation TVA,
mais la mention art. 289-VIII CGI n'est pas applicable.

**Décision** : **validation à l'émission** par règle métier (`legal_mentions_engine`)
selon le pays + le statut TVA du Partner. Bloque l'émission si la combinaison
attendue n'est pas trouvée. Cause racine de l'incident I-02 — appris en S5.

### Facture en litige

**Cas** : un partenaire conteste une facture émise.

**Décision** : statut spécifique `disputed` (FR-023) qui bloque toute relance
automatique de paiement. Workflow manuel gérée par la comptabilité (out of scope
v1 côté UI, juste la consultation du statut).

## Paiement

### Double-clic sur "Payer"

**Cas** : un User clique rapidement 2× sur le bouton "Payer".

**Décision** : **idempotence via clé fonctionnelle** (FR-031). Le second appel
retourne le résultat du premier. Côté UI : bouton désactivé après le premier clic
+ spinner. Pattern testé en E2E (KAN-36).

### Paiement initié, partenaire abandonne avant le retour PSP

**Cas** : le partenaire initie un paiement (statut `paying`) puis ferme l'onglet
avant la confirmation PSP.

**Décision** : le PSP envoie un webhook async qui finalise. En v1 (stub), le statut
reste `paying` 24 h puis bascule en `to_pay` automatiquement (CRON nettoyage). En
v1.1 (PSP réel), le webhook fait foi.

### Paiement partiel ?

**Cas** : le partenaire veut payer 500 € sur une facture de 1 000 €.

**Décision** : **non supporté en v1**. Seul le paiement total (montant exact) est
autorisé (validation côté API). Les paiements partiels passent par la comptabilité
manuelle. Reporté v2.

## Accessibilité

### Lecteur d'écran (NVDA / VoiceOver)

**Décision** : navigation 100 % au clavier, ARIA roles complets, labels explicites
sur tous les champs, `aria-live="polite"` sur les notifications, focus visible. Test
manuel mensuel (Dev 1). Cf. NFR-005.

### Daltonisme

**Décision** : pas d'information transmise uniquement par la couleur. Le statut
"En retard" d'une facture combine **badge coloré + icône + texte**. Validation
contraste AA via axe-core.

## RGPD

### Demande de droit à l'effacement

**Cas** : un partenaire demande la suppression de toutes ses données.

**Décision** : endpoint `DELETE /me` (FR sécurité) + workflow asynchrone qui
anonymise les données dans la base (préserve les obligations comptables : factures
légales conservées 10 ans avec partenaire anonymisé). Validé DPO. Cf. KAN-44.

### Données analytiques cookies

**Décision** : bandeau cookies conforme CNIL, opt-in explicite, aucun cookie tiers
sans consentement. Outil de gestion (Axeptio ou équivalent) en place dès la MEP.
