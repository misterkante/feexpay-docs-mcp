---
id: php-sdk
title: "PHP"
group: sdks
lang: fr
source: https://docs.feexpay.me/?section=php-sdk&version=v2
updated_at: 2026-12-25T12:09:29.536Z
---

# PHP

Suivez ces quelques étapes très simples pour intégrer FeexPay dans votre application développée avec PHP.

### 1\. Structure recommandée

```bash
src/
vendor/
```

### 2\. Installer avec Composer

```bash
composer require feexpay/feexpay-php:^3.0
```

Version 3 du SDK : PHP ≥ 7.1 avec les extensions `curl` et `json`. Le SDK utilise l'API v2 (`https://api-v2.feexpay.me`) ; les versions antérieures ne fonctionnent plus, mettez à jour.

### 3\. Utilisation via les méthodes du SDK

Pour les réseaux mobiles **MTN, MOOV, CELTIIS BJ, MOOV TG, TOGOCOM TG, MTN CI, MTN CG, MOOV CI, FREE SN**, utilisez `paiementLocal`. Cette méthode déclenche un push USSD côté client.

NB: seuls les réseaux listés ci-dessus sont pris en charge par `paiementLocal`. Un autre réseau renverra une erreur.

```php
$skeleton = new Feexpay\FeexpayPhp\FeexpayClass("shop's id", "token key API", "callback_url", "mode (LIVE, SANDBOX)");

// paiementLocal(amount, phoneNumber, network, fullname, email, callback_info, custom_id, otp = "")
$reference = $skeleton->paiementLocal(
  1000,
  "2290166000000",
  "MTN", // MTN, MOOV, CELTIIS BJ, MOOV TG, TOGOCOM TG, MTN CI, MTN CG, MOOV CI, FREE SN
  "Jon Doe",
  "jondoe@gmail.com",
  json_encode(["order_id" => "1042"]), // callback_info (renvoyé par le webhook)
  "CMD_20260613_001"                    // custom_id : référence unique de votre commande
);

if ($reference === null) {
  // Raison de l'échec renvoyée par l'API
  echo $skeleton->getLastError()["message"];
  exit();
}

$status = $skeleton->getPaiementStatus($reference);

var_dump($status);
```

`paiementLocal` renvoie la référence de la transaction, ou `null` en cas d'échec : la raison est alors disponible via `getLastError()`. La requête attend que le client valide le paiement sur son téléphone.

`getPaiementStatus($reference)` renvoie un tableau `["amount", "clientNum", "status", "reference"]`, où `status` vaut `SUCCESSFUL`, `PENDING` ou `FAILED`.

### 4\. Paiement via URL (redirection)

Pour les réseaux **ORANGE SN, WAVE SN, ORANGE CI, WAVE CI, DJAMO CI**, utilisez `requestToPayWeb`. Cette méthode retourne une URL de paiement vers laquelle rediriger le client.

NB: seuls les réseaux listés sont acceptés par `requestToPayWeb`.

```php
$skeleton = new Feexpay\FeexpayPhp\FeexpayClass("shop's id", "token key API", "callback_url", "LIVE");

// requestToPayWeb(amount, phoneNumber, network, fullname, email, callback_info, custom_id, cancel_url, return_url)
$response = $skeleton->requestToPayWeb(
  1000,
  "22670168713",
  "ORANGE BF", // ORANGE SN, WAVE SN, ORANGE CI, WAVE CI, DJAMO CI
  "Jon Doe",
  "jondoe@gmail.com",
  json_encode(["order_id" => "1042"]), // callback_info
  "CMD_20260613_002",                   // custom_id
  "https://feexpay.me",                 // cancel_url
  "https://app-v2.feexpay.me"                 // return_url
);

if ($response === false) {
  exit("Paiement refusé");
}

$reference = $response["reference"];
$url = $response["payment_url"]; // URL vers laquelle rediriger le client

$status = $skeleton->getPaiementStatus($reference);

var_dump($status);
```

`requestToPayWeb` renvoie `["payment_url", "reference", "order_id"]`, ou `false` si les paramètres sont refusés.

### 5\. Paiement Djamo (Côte d'Ivoire)

`paiementDjamo` crée une demande de paiement **Djamo** et renvoie la page Djamo (`payment_url`) vers laquelle rediriger le client. Il valide le paiement dans son application Djamo, puis revient sur `return_url`.

```php
// paiementDjamo(amount, phoneNumber, firstName = "", lastName = "", email = "", description = "",
//               callback_info = "", return_url = "", cancel_url = "")
$djamo = $skeleton->paiementDjamo(
  1000,
  "2250700000000",  // 225 + 10 chiffres
  "Jon",
  "Doe",
  "jondoe@gmail.com",
  "Commande 123"
);

if ($djamo === null) {
  echo $skeleton->getLastError()["message"];
  exit();
}

$reference = $djamo["reference"]; // à conserver pour vérifier le paiement
header("Location: " . $djamo["payment_url"]);
exit();
```

Par défaut, `return_url` et `cancel_url` valent le `callback_url` et le `error_callback_url` du constructeur. Sur `return_url`, confirmez toujours le paiement côté serveur avec `isPaymentSuccessful($reference, $montant)` avant de livrer. Sans paiement sous 1 heure, la demande expire.

### 6\. Paiement au Nigeria (NGN)

Deux méthodes, montants en **NGN** : le **virement bancaire** (100 à 10 000 000 NGN) renvoie un compte temporaire à afficher au client ; **Pay with Bank** (200 à 10 000 000 NGN) renvoie la page de la banque du client, vers laquelle le rediriger.

```php
// 1. Virement bancaire
// paiementBankTransferNg(amount, firstName = "", lastName = "", email = "",
//                        description = "", callback_info = "")
$transfer = $skeleton->paiementBankTransferNg(
  5000,
  "Jon",
  "Doe",
  "jondoe@gmail.com",
  "Commande 123"
);

if ($transfer === null) {
  echo $skeleton->getLastError()["message"];
  exit();
}

// Conservez la référence pour vérifier le paiement
$reference = $transfer["reference"];

// À afficher au client : il vire ce montant sur ce compte
$account = $transfer["bank_account"];
echo $transfer["amount_expected"] . " NGN";
echo $account["bank_name"];       // ex. Wema Bank
echo $account["account_number"];
echo $account["account_name"];
echo $account["expires_at"];      // ISO 8601 (UTC)

// 2. Pay with Bank
// Liste des banques pour Pay with Bank : [['code' => ..., 'name' => ...], ...]
$banks = $skeleton->getPayWithBankNgBanks();

// paiementPayWithBankNg(amount, bankCode, firstName = "", lastName = "", email = "",
//                       description = "", callback_info = "", redirect_url = "")
$payWithBank = $skeleton->paiementPayWithBankNg(
  5000,
  $banks[0]["code"], // Banque choisie par le client
  "Jon",
  "Doe",
  "jondoe@gmail.com",
  "Commande 123"
);

if ($payWithBank === null) {
  echo $skeleton->getLastError()["message"];
  exit();
}

header("Location: " . $payWithBank["payment_url"]);
exit();
```

Le paiement reste `PENDING` jusqu'à sa réception. Vérifiez-le côté serveur (webhook ou `isPaymentSuccessful`) avant de livrer.

| Mode | Réseau | Montant | Parcours du client |
| --- | --- | --- | --- |
| Virement bancaire | BANK TRANSFER NG | 100 – 10 000 000 NGN | Un compte bancaire temporaire s'affiche (banque, numéro, nom, heure d'expiration). Le client y vire le montant total depuis sa banque avant l'expiration (≈ 30 min). Le statut est vérifié pendant 30 min. |
| Pay with Bank | PAY WITH BANK NG | 200 – 10 000 000 NGN | Le client choisit sa banque (ex. Opay, PalmPay) et valide le paiement sur la page de sa banque, puis revient sur le site. Le statut est vérifié pendant 10 min. |

Les frais sont calculés par l'API, comme pour les autres réseaux. Le Nigeria doit être activé sur votre compte FeexPay.

Le montant n'est jamais converti : un paiement de 5 000 NGN ne règle pas une commande de 5 000 XOF. Avant de livrer, vérifiez côté serveur le statut de la transaction, y compris le champ `currency` renvoyé par l'API.

### 7\. Vérifier un paiement avant de livrer

`isPaymentSuccessful($reference, $montant, $devise)` vérifie que le paiement est réussi, couvre le montant, est dans la devise de la commande et appartient à votre boutique. Sans devise, seuls les paiements en XOF ou XAF sont acceptés.

```php
if ($skeleton->isPaymentSuccessful($reference, 5000, "NGN")) {
  // Réussi, montant couvert, en NGN, sur votre boutique : livrer la commande
} else {
  echo $skeleton->getLastError()["message"];
}
```

### 8\. Paiement par cartes (VISA / MASTERCARD)

```php
// paiementCard(amount, currency, firstName, lastName, email, phoneNumber, city, zip, country)
$responseCard = $skeleton->paiementCard(
  1000,
  "XOF",          // XOF, USD, EUR
  "Jon",
  "Doe",
  "jondoe@gmail.com",
  "22966000000",  // indicatif + numéro
  "Cotonou",      // ville
  "00229",        // code postal
  "BJ"            // pays : code ISO à 2 lettres
);

if ($responseCard === null) {
  echo $skeleton->getLastError()["message"];
  exit();
}

$reference = $responseCard["reference"];
$redirectUrl = $responseCard["url"];

header("Location: $redirectUrl");
exit();
```

Attention : respectez l'ordre exact des paramètres. Pour `paiementCard`, tous les arguments sont obligatoires et `country` est un code ISO à 2 lettres (`BJ`, `CI`, `SN`…). La méthode renvoie `["url", "payment_url", "reference"]`, ou `null` en cas d'échec (raison via `getLastError()`).

### 9\. Bouton de paiement côté interface (ex: Laravel)

Ajoutez un bouton et initialisez le SDK pour afficher la modale de paiement.

```html
<div id='button_payee'></div>
@php
    $price = 50;
    $id= "shop's id";
    $token= "token key api";
    $callback_url= 'https://www.google.com';
    $mode='LIVE';
    $feexpayclass = new Feexpay\FeexpayPhp\FeexpayClass($id, $token, $callback_url, $mode);
    $result = $feexpayclass->init($price, "button_payee")
@endphp
```

#### Explication des paramètres

-   `$price` : Montant de la transaction
-   `$id` : Identifiant de votre boutique FeexPay
-   `$token` : Clé d'API liée à votre compte FeexPay
-   `$callback_url` : URL de redirection après paiement réussi
-   `$mode` : SANDBOX (test) ou LIVE (production)
-   `$error_callback_url` : (Optionnel, 5e argument du constructeur) URL de redirection après un paiement échoué

`init()` insère lui-même le script du SDK JavaScript : inutile de l'ajouter dans le `&lt;head&gt;`.

Pour utiliser un bouton personnalisé :

```html
<div id='button_payee'></div>
<button id="custom_button">Payer</button>

@php
    $price = 50;
    $id= "shop's id";
    $token= "token key api";
    $callback_url= 'https://www.google.com';
    $mode='LIVE';
    $error_callback_url = 'https://feexpay.me/error';
    $feexpayclass = new Feexpay\FeexpayPhp\FeexpayClass($id, $token, $callback_url, $mode, $error_callback_url);
    // init($amount, $componentId, $use_custom_button, $custom_button_id, $description, $callback_info)
    $result = $feexpayclass->init($price, "button_payee", true, "custom_button", "Commande 001")
@endphp
```

**Note:**

-   `true` : utiliser un bouton personnalisé
-   `custom_button` : identifiant (id) du bouton HTML
-   `"Commande 001"` : description de la transaction (optionnel, 40 caractères maximum)

### 7\. Modal de paiement

![Modal de paiement](https://docs.feexpay.me/sdk/sdkjs.png)

 [Précédent

React SDK]  [Suivant

Flutter & Android SDK]
