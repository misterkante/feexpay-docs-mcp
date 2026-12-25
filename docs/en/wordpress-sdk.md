---
id: wordpress-sdk
title: "WordPress (WooCommerce)"
group: sdks
lang: en
source: https://docs.feexpay.me/?section=wordpress-sdk&version=v2
updated_at: 2026-12-25T12:09:29.536Z
---

# WordPress (WooCommerce)

[Download the WordPress plugin](https://wordpress.org/plugins/feexpay/). It is designed to make FeexPay easier to use on your WooCommerce site. Here are a few steps to configure FeexPay on your WordPress site.

### 1\. Download the plugin

[Download here](https://wordpress.org/plugins/feexpay/) and install the plugin on your WordPress site. Make sure you have installed and activated **WooCommerce** beforehand.

### 2\. Upload and activate your plugin

1.  Configure your plugin.
2.  Click **Settings**. You can then configure FeexPay using this form. Check **Enable Feexpay Payment** to activate FeexPay on your site. Fill in the form according to your preferences with a title and a description. You also need to provide your **API key** and your **shop id**.

![WordPress form](https://docs.feexpay.me/sdk/form_wordpress.png)

### 3\. Payment modal

![Payment modal](https://docs.feexpay.me/sdk/sdkjs.png)

### 🇳🇬 Nigeria (NGN)

Nigeria is listed with the other Mobile Money countries. When the customer chooses it, the amount is paid **in naira (NGN), without conversion**, and no phone number is required: the customer chooses a bank payment method.

| Method | Network | Amount | Customer flow |
| --- | --- | --- | --- |
| Bank transfer | BANK TRANSFER NG | 100 – 10 000 000 NGN | A temporary bank account is shown (bank, number, name, expiry time). The customer transfers the total amount to it from their bank before it expires (≈ 30 min). The status is checked for 30 min. |
| Pay with Bank | PAY WITH BANK NG | 200 – 10 000 000 NGN | The customer chooses their bank (e.g. Opay, PalmPay), authorizes the payment on their bank's page, then comes back to the site. The status is checked for 10 min. |

Nigeria appears automatically in the payment form. Since version 1.1.4 of the plugin, stores in naira (NGN) can enable FeexPay, and an order is only validated if the payment is in the order currency.

Fees are computed by the API, as for the other networks. Nigeria must be enabled on your FeexPay account.

The amount is never converted: a 5,000 NGN payment does not pay a 5,000 XOF order. Before delivering, check the transaction status on your server, including the `currency` field returned by the API.

 [Previous

Flutter & Android SDK]
