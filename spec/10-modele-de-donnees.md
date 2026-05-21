# Modèle de données (conceptuel)

Vue d'ensemble des entités principales et de leurs relations. Le détail technique
(types, contraintes, index, FK) sera dans le repo applicatif sous
`backend/src/db/migrations/`.

## Diagramme conceptuel

```
                   Partner ────< User
                      │           │
                      │           ├──< Notification
                      │           │
                      │           └── Preferences
                      │
                      ├──< Order ────< OrderItem
                      │      │
                      │      └──< SupportRequest ──< SupportEvent
                      │
                      └──< Invoice ────< InvoiceItem
                             │
                             └──< Payment ──< PaymentAttempt
```

## Entités

### Partner

Représente une **entreprise partenaire** B2B avec laquelle nous travaillons.

Attributs principaux :
- `id` (UUID)
- `legal_name` (raison sociale)
- `siret`
- `vat_number` (n° TVA intracommunautaire)
- `country` (FR par défaut)
- `status` (actif / suspendu / archivé)
- `entry_date`
- `contact_primary` (relation N-1 vers User)

Relation : 1-N **User**, 1-N **Order**, 1-N **Invoice**.

### User

Représente un **individu accédant au portail** au nom d'un Partner.

Attributs :
- `id` (UUID), `partner_id` (FK Partner)
- `email`, `display_name`
- `roles` (`viewer`, `orders_manager`, `billing_manager`, `admin` — voir FR-041)
- `language` (`fr` / `en`)
- `last_login_at`
- `status` (actif / révoqué)

Relation : N-1 **Partner**, 1-N **Notification**, 1-1 **Preferences**.

### Order

Représente une **commande** passée par un Partner.

Attributs :
- `id`, `partner_id`, `reference` (lisible)
- `created_at`, `expected_delivery_at`
- `status` (créée / confirmée / en préparation / expédiée / livrée / annulée)
- `total_amount_ht`, `total_amount_ttc`, `currency`
- `contact_billing`, `contact_shipping`

Relation : N-1 **Partner**, 1-N **OrderItem**, 1-N **SupportRequest**.

### SupportRequest

Représente une **demande de support** (incident, question, escalade) ouverte par un
User sur une Order ou de manière transverse.

Attributs :
- `id`, `partner_id`, `user_id` (créateur), `order_id` (nullable)
- `type` (incident / question / escalation)
- `priority` (low / normal / high / critical)
- `subject`, `description`
- `status` (open / in_progress / waiting_customer / resolved / closed)
- `created_at`, `first_response_at` *(← instrument KPI O-01)*, `resolved_at`
- `attachments[]` (URLs S3)

Relation : N-1 **Order**, 1-N **SupportEvent**.

### SupportEvent

Représente un **événement journalisé** sur une demande (création, réponse, relance,
changement de statut). Utilisé pour event sourcing du KPI sponsor.

Attributs :
- `id`, `support_request_id`, `actor_user_id`
- `event_type` (`created`, `responded`, `reminded`, `status_changed`, `resolved`)
- `payload` (JSON)
- `created_at`

### Invoice

Représente une **facture émise** par notre entreprise vers le Partner.

Attributs :
- `id`, `partner_id`, `invoice_number` (séquentiel)
- `issue_date`, `due_date`
- `amount_ht`, `amount_vat`, `amount_ttc`, `currency`
- `status` (`issued`, `to_pay`, `paying`, `paid`, `overdue`, `disputed`)
- `pdf_cache_url` (S3 signed URL si déjà généré)
- `legal_mentions_version` (référence à la version des mentions appliquées)

Relation : N-1 **Partner**, 1-N **InvoiceItem**, 1-N **Payment**.

### Payment

Représente une **tentative de paiement** sur une Invoice (succès ou échec).

Attributs :
- `id`, `invoice_id`
- `method` (`card`, `wire_transfer`, `sepa`)
- `amount`, `currency`
- `status` (`initiated`, `succeeded`, `failed`)
- `idempotency_key` (fonctionnelle : `invoice_id + amount + method`)
- `external_reference` (PSP en v1.1, stub en v1)
- `initiated_at`, `completed_at`, `error_code` (si failed)

Relation : N-1 **Invoice**, 1-N **PaymentAttempt** (journal détaillé).

### Notification

Représente une **notification envoyée** (ou en file d'attente) à un User.

Attributs :
- `id`, `user_id`
- `channel` (`in_app`, `email`, `sms` (v1.1+))
- `event_type` (cf. catalogue des triggers)
- `subject`, `body`
- `status` (`queued`, `sent`, `delivered`, `failed`)
- `idempotency_key` (par événement métier)

### Preferences

Représente les **préférences** d'un User.

Attributs :
- `user_id` (PK), `language`, `timezone`, `notification_channels[]`,
  `notification_frequency`

## Choix de design importants

### Event sourcing partiel

Sur le périmètre Support, nous appliquons un **event sourcing partiel** :
`SupportEvent` est la **source de vérité** pour mesurer le KPI sponsor (délai
demande → réponse). Cette décision est documentée dans **ADR-006** (à rédiger en S5).

### Idempotence

Toutes les opérations financières (Payment) sont idempotentes via une clé technique
(header `Idempotency-Key`) **ET** une clé fonctionnelle composite. Cf. FR-031.

### Audit log

Les opérations sensibles (login, logout, création/révocation User, changement rôle,
paiement) sont journalisées dans une table dédiée `audit_log` à rétention 12 mois.

### Versionnement des mentions légales

`Invoice.legal_mentions_version` permet de regénérer un PDF historique avec les
mentions qui étaient en vigueur **au moment de l'émission**, garantissant la
conformité légale rétroactive.

## État à M+2,5

- Schéma conceptuel **figé** et publié dans Confluence (S1, KAN-23 Terminé)
- Schéma logique **figé** côté Auth et Commandes (S2-S3)
- Schéma logique facturation **en cours de finalisation** (S5, post atelier AT-02)
- Migrations Prisma jouées sur dev et staging (KAN-25 Terminé)
