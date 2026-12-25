---
id: wordpress-sdk
title: "WordPress (WooCommerce)"
group: sdks
lang: fr
source: https://docs.feexpay.me/?section=wordpress-sdk&version=v2
updated_at: 2026-12-25T12:09:29.536Z
---

# WordPress (WooCommerce)

[Télécharger le plugin WordPress](https://wordpress.org/plugins/feexpay/). Il est conçu afin de faciliter l'utilisation de FeexPay sur votre site WooCommerce. Voici quelques étapes pour la configuration de FeexPay sur votre site WordPress.

### 1\. Télécharger le plugin

[Télécharger ici](https://wordpress.org/plugins/feexpay/) et installer le plugin sur votre site WordPress. Assurez‑vous d'avoir installé et activé **WooCommerce** au préalable.

### 2\. Uploader puis activer votre plugin

1.  Paramétrer votre plugin.
2.  Cliquer sur **Settings**. Vous pouvez alors configurer FeexPay grâce à ce formulaire. Cocher la case **Activer Feexpay Paiement** pour activer FeexPay sur votre site. Remplissez le formulaire selon vos préférences avec un titre et une description. Vous devez aussi fournir votre **clée d'api** et votre **id de magasin**

![Formulaire WordPress](https://docs.feexpay.me/sdk/form_wordpress.png)

### 3\. Modal de paiement

![Modal de paiement](https://docs.feexpay.me/sdk/sdkjs.png)

### 🇳🇬 Nigeria (NGN)

Le Nigeria figure dans la liste des pays du Mobile Money, comme les autres pays. Quand le client le choisit, le montant est payé **en nairas (NGN), sans conversion**, et aucun numéro de téléphone n'est demandé : le client choisit le mode de paiement bancaire.

| Mode | Réseau | Montant | Parcours du client |
| --- | --- | --- | --- |
| Virement bancaire | BANK TRANSFER NG | 100 – 10 000 000 NGN | Un compte bancaire temporaire s'affiche (banque, numéro, nom, heure d'expiration). Le client y vire le montant total depuis sa banque avant l'expiration (≈ 30 min). Le statut est vérifié pendant 30 min. |
| Pay with Bank | PAY WITH BANK NG | 200 – 10 000 000 NGN | Le client choisit sa banque (ex. Opay, PalmPay) et valide le paiement sur la page de sa banque, puis revient sur le site. Le statut est vérifié pendant 10 min. |

Le Nigeria apparaît automatiquement dans le formulaire de paiement. Depuis la version 1.1.4 du plugin, les boutiques en naira (NGN) peuvent activer FeexPay, et une commande n'est validée que si le paiement est dans la devise de la commande.

Les frais sont calculés par l'API, comme pour les autres réseaux. Le Nigeria doit être activé sur votre compte FeexPay.

Le montant n'est jamais converti : un paiement de 5 000 NGN ne règle pas une commande de 5 000 XOF. Avant de livrer, vérifiez côté serveur le statut de la transaction, y compris le champ `currency` renvoyé par l'API.

 [Précédent

Flutter & Android SDK]
