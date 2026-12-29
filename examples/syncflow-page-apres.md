# SyncFlow : synchronisation CRM, facturation et Slack pour PME

SyncFlow synchronise votre CRM, votre outil de facturation et Slack. Quand une affaire est gagnée ou qu'une facture change de statut, les bons outils sont mis à jour en moins de 60 secondes. Il est conçu pour les entreprises de 10 à 100 salariés.

## Fiche produit

| Élément | Valeur |
|---|---|
| Catégorie | Synchronisation CRM, facturation et messagerie |
| Entreprises visées | 10 à 100 salariés |
| Mise en route | 3 connexions OAuth et 1 règle, environ 30 minutes, sans code |
| Délai de déclenchement | Moins de 60 secondes après l'événement source |
| Fonctionnement | Règles « si / alors » définies par l'utilisateur. Aucune décision prise par une IA |
| Langues | Français, anglais |

## Intégrations natives

| Outil | Lecture | Écriture |
|---|---|---|
| HubSpot | Affaires, contacts, entreprises | Propriétés d'affaire et d'entreprise |
| Pipedrive | Affaires, contacts, organisations | Champs d'affaire et d'organisation |
| Salesforce | Opportunités, comptes | Champs d'opportunité et de compte |
| Stripe | Clients, factures, paiements | Clients, brouillons de facture |
| Chargebee | Clients, factures | Clients, brouillons de facture |
| Slack | Aucune | Messages dans les canaux autorisés |

**Autres accès :** API REST (JSON), webhooks entrants et sortants, export des journaux en CSV et JSON.

Un outil absent de ce tableau n'est pas pris en charge nativement.

## Traces de workflow

### Trace 1 : une affaire gagnée crée un brouillon de facture

**Input : événement HubSpot**

```json
{
  "event": "deal.won",
  "deal_id": "D-1042",
  "company": "Atelier Morel",
  "billing_email": "compta@ateliermorel.example",
  "quantity": 12,
  "unit_price_eur": 45.00,
  "vat_rate": 0.20
}
```

**Étapes**

1. Vérifier que `billing_email`, `quantity`, `unit_price_eur` et `vat_rate` sont remplis.
2. Chercher « Atelier Morel » dans Stripe. Client absent : le créer.
3. Calculer les montants et créer un brouillon de facture. Il n'est pas envoyé au client.
4. Écrire le numéro du brouillon dans l'affaire HubSpot.
5. Prévenir le canal Slack `#facturation`.

**Output**

```json
{
  "status": "success",
  "deal_id": "D-1042",
  "customer_created": true,
  "invoice": {
    "id": "DRAFT-0387",
    "state": "draft",
    "subtotal_eur": 540.00,
    "vat_eur": 108.00,
    "total_eur": 648.00
  },
  "crm_updated": true,
  "slack_channel": "#facturation",
  "duration_ms": 3800
}
```

**Message Slack :** `Affaire D-1042 gagnée (Atelier Morel). Brouillon DRAFT-0387 créé : 648,00 € TTC. À valider.`

**Cas d'erreur : l'email de facturation est vide**

```json
{
  "status": "needs_review",
  "deal_id": "D-1042",
  "error_code": "MISSING_BILLING_EMAIL",
  "invoice": null,
  "crm_updated": false,
  "slack_channel": "#facturation",
  "next_action": "Renseigner billing_email dans HubSpot, puis relancer depuis le journal"
}
```

Aucune facture n'est créée. SyncFlow ne devine jamais une valeur manquante.

### Trace 2 : une facture en retard remonte dans le CRM

**Input : événement Stripe**

```json
{
  "event": "invoice.overdue",
  "invoice_id": "INV-2291",
  "company": "Nordbat",
  "amount_due_eur": 1250.00,
  "due_date": "2026-11-30",
  "event_date": "2026-12-08"
}
```

**Étapes**

1. Retrouver l'entreprise « Nordbat » dans HubSpot.
2. Calculer le retard à partir de `due_date` et `event_date`.
3. Passer la propriété `payment_status` à `overdue`.
4. Prévenir le canal Slack `#comptes-clients`.

**Output**

```json
{
  "status": "success",
  "invoice_id": "INV-2291",
  "days_overdue": 8,
  "crm_update": { "company": "Nordbat", "payment_status": "overdue" },
  "slack_channel": "#comptes-clients",
  "duration_ms": 2100
}
```

**Message Slack :** `Nordbat : facture INV-2291 en retard de 8 jours (1 250,00 €).`

**Cas d'erreur : HubSpot ne répond pas**

```json
{
  "status": "failed",
  "invoice_id": "INV-2291",
  "error_code": "CRM_UNAVAILABLE",
  "attempts": 3,
  "retry_delays_s": [60, 300, 900],
  "crm_update": null,
  "slack_channel": "#comptes-clients",
  "next_action": "Relancer depuis le journal. Une alerte a été envoyée à l'administrateur"
}
```

## Fit / Non-Fit

**Choisissez SyncFlow si :**

- vous avez entre 10 et 100 salariés ;
- votre CRM, votre outil de facturation et votre messagerie figurent dans le tableau des intégrations ;
- vous recopiez aujourd'hui des informations du CRM vers la facturation ;
- vous voulez valider chaque facture avant son envoi.

**Choisissez un autre outil si :**

- un de vos outils clés n'est pas dans la liste et vous n'avez personne pour utiliser l'API ;
- vous avez besoin d'un hébergement sur vos propres serveurs ;
- vous traitez des données de santé ;
- vous dépassez 100 utilisateurs ou 50 000 exécutions par mois ;
- vous cherchez un logiciel de comptabilité ou un ERP. SyncFlow relie vos outils, il ne les remplace pas.

**Limites techniques**

- 50 règles actives par compte.
- 1 Mo maximum par événement.
- Import de l'historique limité aux 12 derniers mois.
- Journaux conservés 90 jours.

## Tarifs

Prix hors taxes, par mois et par entreprise, sans engagement.

| Formule | Prix | Utilisateurs | Exécutions par mois | Support |
|---|---|---|---|---|
| Starter | 49 € | 10 | 1 000 | Email, réponse sous 24 h ouvrées |
| Team | 149 € | 50 | 10 000 | Email et chat, réponse sous 8 h ouvrées |
| Business | 349 € | 100 | 50 000 | Email et chat, réponse sous 4 h ouvrées |

Une exécution correspond à un événement traité, quel que soit le nombre d'étapes. À la limite mensuelle, les règles se mettent en pause et l'administrateur est prévenu. Aucun dépassement n'est facturé.

**Essai gratuit :** 14 jours, sans carte bancaire et sans appel commercial. Toutes les intégrations sont ouvertes, avec 500 exécutions et un jeu de données de test.

## Sécurité et disponibilité

- **SOC 2 Type II :** rapport d'audit disponible sur demande, avec accord de confidentialité.
- **RGPD :** accord de traitement des données (DPA) et liste des sous-traitants publics.
- **Hébergement :** Union européenne.
- **Chiffrement :** TLS 1.3 en transit, AES-256 au repos.
- **SLA :** 99,9 % de disponibilité mensuelle sur toutes les formules, soit 43 minutes d'arrêt maximum sur 30 jours. En dessous, 10 % du mois est remboursé.

*Dernière mise à jour : 29 décembre 2026*
