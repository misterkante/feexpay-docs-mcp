---
id: services-payout-method
title: "Feex Methode"
group: services
lang: fr
source: https://docs.feexpay.me/?section=services-payout-method&version=v2
updated_at: 2026-12-25T12:09:29.536Z
---

# Feex Methode

### Création d'un lien de paiement FeexLink par API

Suivez ces quelques étapes très simples pour créer un lien de paiement FeexLink par API :

1.  Créer un compte FeexPay. Si vous avez déjà un compte, passez à l'étape suivante.
2.  L'URL de la requête de type POST est :`https://api-v2.feexpay.me/api/feexlinks/generate`

Entête Authorization obligatoire

Dans l'entête de votre requête (headers), ajoutez Authorization: Bearer <votre clé API privée> (récupérable dans le menu Développeur de votre compte FeexPay). Sans cet entête, la requête est refusée (401).

Route api-create non prise en charge

La route api-create n'existe pas dans le système actuel : ne l'utilisez plus. Seule la route /api/feexlinks/generate permet de créer un lien par API.

#### Corps de la requête

| Paramètre | Statut | Description | Exemple |
| --- | --- | --- | --- |
| shop | Obligatoire | Id de la boutique (menu Développeur sur FeexPay) | Ayg9lkjkhurIvNp |
| amount | Obligatoire | Montant de la transaction (minimum 50 XOF) | 100 |
| description | Obligatoire | Description du lien : lettres, chiffres, espaces, \_ et - uniquement (aucun autre caractère spécial). Elle doit être unique dans votre boutique. | FeexPay |
| paymentMethod | Obligatoire | Moyen de paiement (MOBILE, CARD, ALL) | MOBILE |
| range | Obligatoire | Nombre maximal de paiements réussis (0 = illimité) | 2 |
| expireIn | Obligatoire | Durée de validité du lien, en jours (minimum 1) | 2 |
| currency | Optionnel | Code de la devise du lien (XOF par défaut). Une devise non prise en charge est refusée (code CURRENCY\_NOT\_SUPPORTED). | XOF |
| callback\_url | Optionnel | URL de redirection après un paiement réussi | https://app-v2.feexpay.me/feexmethod/success |
| callback\_error | Optionnel | URL de redirection après un paiement échoué | https://app-v2.feexpay.me/feexmethod/error |

paymentMethod : utilisez MOBILE pour Mobile Money uniquement, CARD pour cartes bancaires uniquement, ou ALL pour accepter les deux modes de paiement.

Description unique par boutique

La description sert à retrouver le lien avec la route de statut. Une description déjà utilisée dans votre boutique est refusée à la création, avec le code DUPLICATE\_DESCRIPTION.

#### Réponse (exemple)

```json
{
  "message": "Link created",
  "reference": "aB3xK9zW",
  "urlPay": "https://link.feexpay.me/aB3xK9zW/paiement_formation",
  "url": "https://link.feexpay.me/aB3xK9zW/paiement_formation",
  "qrcode_url": "https://cdn.feexpay.me/qrcodes/aB3xK9zW.png",
  "description": "Paiement formation",
  "callback_url": "https://myshop.com/thank-you",
  "callback_error": "https://myshop.com/error",
  "amount": 5000,
  "created_at": 1713168000000,
  "qrcode_hash": "aB3xK9zW"
}
```

Conservez reference : c'est l'identifiant du lien chez FeexPay.

### Statut d'un lien FeexLink

Pour connaître l'état d'un lien créé par API et la liste de ses transactions, envoyez une requête GET avec la description fournie à /generate et le public\_id de votre boutique :

```http
GET https://api-v2.feexpay.me/api/feexlinks/status/{description}?shop=<SHOP_PUBLIC_ID>
Authorization: Bearer <API_KEY>
```

Entête Authorization et paramètre shop obligatoires

Cette route demande elle aussi Authorization: Bearer <votre clé API privée>, ainsi que le paramètre shop (public\_id de votre boutique, menu Développeur) dans l'URL. Le paramètre shop limite la recherche aux liens de votre boutique : sans lui, deux marchands utilisant la même description pourraient voir les informations l'un de l'autre.

#### Paramètres

| Paramètre | Statut | Description |
| --- | --- | --- |
| description | Obligatoire | Description fournie lors de la création du lien (dans le chemin de l'URL) |
| shop | Obligatoire | public\_id de votre boutique (en query string) |

#### Réponse (exemple)

```json
{
  "reference": "aB3xK9zW",
  "qrcode_hash": "aB3xK9zW",
  "status": "VALIDATE",
  "created_at": "2024-04-15T10:00:00.000Z",
  "expireIn": 7,
  "expires_at": "2024-04-22T10:00:00.000Z",
  "isExpired": false,
  "isExhausted": false,
  "utilisation": 10,
  "uses_log_count": 2,
  "uses_log": [
    {
      "reference": "3f6c2a1e-8d4b-4c7a-9e2f-1b5d7a9c0e43",
      "amount": 5000,
      "status": "SUCCESSFUL",
      "phone_number": "22997000000",
      "date": "2024-04-16T09:12:00.000Z",
      "channel_id": "<channel_id>",
      "reason": null
    },
    {
      "reference": "9a1b7c3d-2e4f-4a6b-8c0d-5e7f9a1b3c5d",
      "amount": 5000,
      "status": "FAILED",
      "phone_number": "22997000001",
      "date": "2024-04-15T18:40:00.000Z",
      "channel_id": "<channel_id>",
      "reason": "<motif de l'échec>"
    }
  ],
  "redirection_url": "https://myshop.com/thank-you",
  "qrcodeUrl": "https://cdn.feexpay.me/qrcodes/aB3xK9zW.png"
}
```

#### Champs de la réponse

-   `status` : État du lien : VALIDATE (actif) ou EXPIRED (expiré). Il n'existe pas de statut « désactivé » pour l'instant.
-   `expireIn` : Durée de validité du lien, en jours (la même valeur que celle envoyée à /generate)
-   `expires_at` : Date et heure d'expiration du lien
-   `isExpired` : true si la date d'expiration est dépassée
-   `isExhausted` : true si le nombre de paiements réussis a atteint la limite range fixée à la création
-   `utilisation` : Nombre maximal de paiements réussis, ou "unlimited"
-   `uses_log_count` : Nombre de transactions liées au lien (égal à la taille de uses\_log)
-   `uses_log` : Liste des transactions liées au lien, réussies, échouées ou en cours. Chaque transaction indique sa reference, son amount, son status et, le cas échéant, sa reason.

### FeexMarket

Avec FeexMarket, gérez rapidement et de façon sécurisée les paiements de plusieurs articles ou produits à la fois en créant votre boutique en ligne.

Êtes-vous intéressé ? [Essayer ici](https://app-v2.feexpay.me/feexmarket).

### FeexLink

**FeexLink** FeexLink vous permet de créer des liens de paiement en toute sécurité que vous pouvez envoyer à vos clients par e-mail ou par tout autre canal de votre choix. Vous pouvez l'utiliser pour :

-   Vente directe d'article.
-   Paiement de service.
-   Règlement de facture.
-   Paiement de tickets.

Êtes-vous intéressé ? [Essayer ici](https://app-v2.feexpay.me/feexLinks).

### QuickLink

**QuickLink** QuickLink est une variante de FeexLink qui permet de générer rapidement des liens et des codes QR de paiement sans définir de montant à l'avance. Le client saisit lui-même le montant au moment du paiement, ce qui est idéal pour :

-   Encaissement libre en boutique ou au comptoir.
-   Paiements où le montant varie d'un client à un autre.
-   Donations, contributions, collectes, etc.

Le client peut soit scanner le QR code, soit cliquer sur le lien QuickLink pour accéder à la page de paiement et saisir le montant souhaité.

### FeexCorporate

FeexCorporate facilite la vie en effectuant des paiements en masse vers vos employés, clients, fournisseurs, etc.

Êtes-vous intéressé ? [Essayer ici](https://app-v2.feexpay.me/feexcorporate).

### FeexPage

Avec FeexPage, personnalisez vos pages de paiement et offrez une meilleure expérience à vos clients.

Êtes-vous intéressé ? [Cliquez ici](https://app-v2.feexpay.me/feexpage).
