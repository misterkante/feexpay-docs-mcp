---
id: services-payout-method
title: "Feex Method"
group: services
lang: en
source: https://docs.feexpay.me/?section=services-payout-method&version=v2
updated_at: 2026-12-25T12:09:29.536Z
---

# Feex Method

### Creating a FeexLink payment link via API

Follow these very simple steps to create a FeexLink payment link via API:

1.  Create a FeexPay account. If you already have an account, proceed to the next step.
2.  The POST request URL is:`https://api-v2.feexpay.me/api/feexlinks/generate`

Authorization header required

In your request headers, add Authorization: Bearer <your private API key> (available in the Developer menu of your FeexPay account). Without this header, the request is rejected (401).

The api-create route is not supported

The api-create route does not exist in the current system: stop using it. Only /api/feexlinks/generate creates a link through the API.

#### Request body

| Parameter | Status | Description | Example |
| --- | --- | --- | --- |
| shop | Required | Shop ID (Developer menu on FeexPay) | Ayg9lkjkhurIvNp |
| amount | Required | Transaction amount (minimum 50 XOF) | 100 |
| description | Required | Link description: letters, digits, spaces, \_ and - only (no other special characters). It must be unique within your shop. | FeexPay |
| paymentMethod | Required | Payment method (MOBILE, CARD, ALL) | MOBILE |
| range | Required | Maximum number of successful payments (0 = unlimited) | 2 |
| expireIn | Required | How long the link stays valid, in days (minimum 1) | 2 |
| currency | Optional | Currency code of the link (XOF by default). An unsupported currency is rejected (code CURRENCY\_NOT\_SUPPORTED). | XOF |
| callback\_url | Optional | Redirect URL after successful payment | https://app-v2.feexpay.me/feexmethod/success |
| callback\_error | Optional | Redirect URL after failed payment | https://app-v2.feexpay.me/feexmethod/error |

paymentMethod: use MOBILE for Mobile Money only, CARD for bank cards only, or ALL to accept both payment methods.

One description per link in a shop

The description is how you find the link again with the status route. A description already used in your shop is rejected at creation with the code DUPLICATE\_DESCRIPTION.

#### Response (example)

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

Keep reference: it is the link's identifier at FeexPay.

### FeexLink status

To get the state of a link created through the API and its list of transactions, send a GET request with the description you gave to /generate and your shop's public\_id:

```http
GET https://api-v2.feexpay.me/api/feexlinks/status/{description}?shop=<SHOP_PUBLIC_ID>
Authorization: Bearer <API_KEY>
```

Authorization header and shop parameter required

This route also requires Authorization: Bearer <your private API key>, plus the shop parameter (your shop's public\_id, Developer menu) in the URL. The shop parameter limits the search to your shop's links: without it, two merchants using the same description could see each other's information.

#### Parameters

| Parameter | Status | Description |
| --- | --- | --- |
| description | Required | Description given when the link was created (in the URL path) |
| shop | Required | Your shop's public\_id (query string) |

#### Response (example)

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

#### Response fields

-   `status` : Link state: VALIDATE (active) or EXPIRED (expired). There is no "disabled" status at this time.
-   `expireIn` : How long the link stays valid, in days (the same value you sent to /generate)
-   `expires_at` : Date and time the link expires
-   `isExpired` : true once the expiry date has passed
-   `isExhausted` : true once the number of successful payments has reached the range limit set at creation
-   `utilisation` : Maximum number of successful payments, or "unlimited"
-   `uses_log_count` : Number of transactions on the link (equal to the length of uses\_log)
-   `uses_log` : Transactions on the link: successful, failed or pending. Each one gives its reference, amount, status and, when there is one, its reason.

### FeexMarket

With FeexMarket, quickly and securely manage payments for multiple items or products at once by creating your online store.

Are you interested? [Try here](https://app-v2.feexpay.me/feexmarket).

### FeexLink

**FeexLink** FeexLink allows you to securely create payment links that you can send to your customers by email or any other channel of your choice. You can use it for:

-   Direct item sale.
-   Service payment.
-   Bill payment.
-   Ticket payment.

Are you interested? [Try here](https://app-v2.feexpay.me/feexLinks).

### QuickLink

**QuickLink** QuickLink is a variant of FeexLink that allows you to quickly generate payment links and QR codes without defining an amount in advance. The customer enters the amount themselves at the time of payment, which is ideal for:

-   Free collection in store or at counter.
-   Payments where the amount varies from one customer to another.
-   Donations, contributions, collections, etc.

The customer can either scan the QR code or click on the QuickLink link to access the payment page and enter the desired amount.

### FeexCorporate

FeexCorporate makes life easier by making mass payments to your employees, customers, suppliers, etc.

Are you interested? [Try here](https://app-v2.feexpay.me/feexcorporate).

### FeexPage

With FeexPage, customize your payment pages and offer a better experience to your customers.

Are you interested? [Click here](https://app-v2.feexpay.me/feexpage).
