---
id: php-sdk
title: "PHP"
group: sdks
lang: en
source: https://docs.feexpay.me/?section=php-sdk&version=v2
updated_at: 2026-12-25T12:09:29.536Z
---

# PHP

Follow these very simple steps to integrate FeexPay into your PHP application.

### 1\. Recommended structure

```bash
src/
vendor/
```

### 2\. Install with Composer

```bash
composer require feexpay/feexpay-php:^3.0
```

SDK version 3: PHP ≥ 7.1 with the `curl` and `json` extensions. The SDK uses API v2 (`https://api-v2.feexpay.me`); earlier versions no longer work, please upgrade.

### 3\. Using SDK methods

For mobile networks **MTN, MOOV, CELTIIS BJ, MOOV TG, TOGOCOM TG, MTN CI, MTN CG, MOOV CI, FREE SN**, use `paiementLocal`. This method triggers a USSD push on the customer side.

Note: only the networks listed above are supported by `paiementLocal`. Any other network will return an error.

```php
$skeleton = new Feexpay\FeexpayPhp\FeexpayClass("shop's id", "token key API", "callback_url", "mode (LIVE, SANDBOX)");

// paiementLocal(amount, phoneNumber, network, fullname, email, callback_info, custom_id, otp = "")
$reference = $skeleton->paiementLocal(
  1000,
  "2290166000000",
  "MTN", // MTN, MOOV, CELTIIS BJ, MOOV TG, TOGOCOM TG, MTN CI, MTN CG, MOOV CI, FREE SN
  "Jon Doe",
  "jondoe@gmail.com",
  json_encode(["order_id" => "1042"]), // callback_info (sent back by the webhook)
  "CMD_20260613_001"                    // custom_id: unique reference of your order
);

if ($reference === null) {
  // Failure reason returned by the API
  echo $skeleton->getLastError()["message"];
  exit();
}

$status = $skeleton->getPaiementStatus($reference);

var_dump($status);
```

`paiementLocal` returns the transaction reference, or `null` on failure: the reason is then available through `getLastError()`. The request waits for the customer to approve the payment on their phone.

`getPaiementStatus($reference)` returns an array `["amount", "clientNum", "status", "reference"]`, where `status` is `SUCCESSFUL`, `PENDING` or `FAILED`.

### 4\. Payment via URL (redirect)

For networks **ORANGE SN, WAVE SN, ORANGE CI, WAVE CI, DJAMO CI**, use `requestToPayWeb`. This method returns a payment URL to which you should redirect the customer.

Note: only the listed networks are accepted by `requestToPayWeb`.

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
  exit("Payment refused");
}

$reference = $response["reference"];
$url = $response["payment_url"]; // URL to redirect the customer to

$status = $skeleton->getPaiementStatus($reference);

var_dump($status);
```

`requestToPayWeb` returns `["payment_url", "reference", "order_id"]`, or `false` if the parameters are rejected.

### 5\. Djamo payment (Côte d'Ivoire)

`paiementDjamo` creates a **Djamo** payment request and returns the Djamo page (`payment_url`) to redirect the customer to. They approve the payment in their Djamo app, then come back to `return_url`.

```php
// paiementDjamo(amount, phoneNumber, firstName = "", lastName = "", email = "", description = "",
//               callback_info = "", return_url = "", cancel_url = "")
$djamo = $skeleton->paiementDjamo(
  1000,
  "2250700000000",  // 225 + 10 digits
  "Jon",
  "Doe",
  "jondoe@gmail.com",
  "Commande 123"
);

if ($djamo === null) {
  echo $skeleton->getLastError()["message"];
  exit();
}

$reference = $djamo["reference"]; // keep it to check the payment
header("Location: " . $djamo["payment_url"]);
exit();
```

By default, `return_url` and `cancel_url` are the constructor's `callback_url` and `error_callback_url`. On `return_url`, always confirm the payment server-side with `isPaymentSuccessful($reference, $amount)` before delivering. Without payment within 1 hour, the request expires.

### 6\. Payment in Nigeria (NGN)

Two methods, amounts in **NGN**: **bank transfer** (100 to 10,000,000 NGN) returns a temporary account to show to the customer; **Pay with Bank** (200 to 10,000,000 NGN) returns the customer's bank page, to redirect them to.

```php
// 1. Bank transfer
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

// Keep the reference to check the payment
$reference = $transfer["reference"];

// Show to the customer: they transfer this amount to this account
$account = $transfer["bank_account"];
echo $transfer["amount_expected"] . " NGN";
echo $account["bank_name"];       // ex. Wema Bank
echo $account["account_number"];
echo $account["account_name"];
echo $account["expires_at"];      // ISO 8601 (UTC)

// 2. Pay with Bank
// Banks for Pay with Bank: [['code' => ..., 'name' => ...], ...]
$banks = $skeleton->getPayWithBankNgBanks();

// paiementPayWithBankNg(amount, bankCode, firstName = "", lastName = "", email = "",
//                       description = "", callback_info = "", redirect_url = "")
$payWithBank = $skeleton->paiementPayWithBankNg(
  5000,
  $banks[0]["code"], // Bank chosen by the customer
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

The payment stays `PENDING` until it is received. Check it on your server (webhook or `isPaymentSuccessful`) before delivering.

| Method | Network | Amount | Customer flow |
| --- | --- | --- | --- |
| Bank transfer | BANK TRANSFER NG | 100 – 10 000 000 NGN | A temporary bank account is shown (bank, number, name, expiry time). The customer transfers the total amount to it from their bank before it expires (≈ 30 min). The status is checked for 30 min. |
| Pay with Bank | PAY WITH BANK NG | 200 – 10 000 000 NGN | The customer chooses their bank (e.g. Opay, PalmPay), authorizes the payment on their bank's page, then comes back to the site. The status is checked for 10 min. |

Fees are computed by the API, as for the other networks. Nigeria must be enabled on your FeexPay account.

The amount is never converted: a 5,000 NGN payment does not pay a 5,000 XOF order. Before delivering, check the transaction status on your server, including the `currency` field returned by the API.

### 7\. Check a payment before delivering

`isPaymentSuccessful($reference, $amount, $currency)` checks that the payment is successful, covers the amount, is in the order currency and belongs to your shop. Without a currency, only XOF or XAF payments are accepted.

```php
if ($skeleton->isPaymentSuccessful($reference, 5000, "NGN")) {
  // Successful, amount covered, in NGN, on your shop: deliver the order
} else {
  echo $skeleton->getLastError()["message"];
}
```

### 8\. Card payment (VISA / MASTERCARD)

```php
// paiementCard(amount, currency, firstName, lastName, email, phoneNumber, city, zip, country)
$responseCard = $skeleton->paiementCard(
  1000,
  "XOF",          // XOF, USD, EUR
  "Jon",
  "Doe",
  "jondoe@gmail.com",
  "22966000000",  // country code + number
  "Cotonou",      // city
  "00229",        // postal code
  "BJ"            // country: 2-letter ISO code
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

Warning: keep the exact parameter order. For `paiementCard`, all arguments are required and `country` is a 2-letter ISO code (`BJ`, `CI`, `SN`…). The method returns `["url", "payment_url", "reference"]`, or `null` on failure (reason via `getLastError()`).

### 9\. Payment button in the UI (e.g. Laravel)

Add a button and initialize the SDK to display the payment modal.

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

#### Parameter explanation

-   `$price` : Transaction amount
-   `$id` : Your FeexPay shop identifier
-   `$token` : API key linked to your FeexPay account
-   `$callback_url` : Redirect URL after successful payment
-   `$mode` : SANDBOX (test) or LIVE (production)
-   `$error_callback_url` : (Optional, 5th constructor argument) Redirect URL after a failed payment

`init()` injects the JavaScript SDK script itself: no need to add it to the `&lt;head&gt;`.

To use a custom button:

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
    $result = $feexpayclass->init($price, "button_payee", true, "custom_button", "Order 001")
@endphp
```

**Note:**

-   `true` : use a custom button
-   `custom_button` : HTML button identifier (id)
-   `"Order 001"` : transaction description (optional, 40 characters maximum)

### 7\. Payment modal

![Payment modal](https://docs.feexpay.me/sdk/sdkjs.png)

 [Previous

React SDK]  [Next

Flutter & Android SDK]
