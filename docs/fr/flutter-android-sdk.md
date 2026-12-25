---
id: flutter-android-sdk
title: "FLUTTER ET ANDROID SDK"
group: sdks
lang: fr
source: https://docs.feexpay.me/?section=flutter-android-sdk&version=v2
updated_at: 2026-12-25T12:09:29.536Z
---

# FLUTTER ET ANDROID SDK

Suivez ces quelques étapes très simples pour intégrer FeexPay dans votre application développée avec Flutter et Android (Flutter).

### 1\. Ajouter le plugin

Avec Dart

```bash
dart pub add feexpay_flutter_v2
```

Avec Flutter

```bash
flutter pub add feexpay_flutter_v2
```

### 2\. Importer le package

```dart
import 'package:feexpay_flutter_v2/feexpay_flutter_sdk.dart';
// Requis pour le paramètre locale (AppLocale n'est pas exporté par feexpay_flutter_sdk.dart)
import 'package:feexpay_flutter_v2/l10n/app_translations.dart' show AppLocale;
```

### 3\. Utiliser le bouton de paiement

```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => ChoicePage(
      token: 'votre_api_key',
      id: 'votre_shop_id',
      amount: '1500',
      redirecturl: '/success',
      errorredirecturl: '/error',
      reference: 'CMD-2026-001',
      callback_info: {
        'orderId': '1042',
        'userId': 'usr_abc',
      },
      onPaymentResult: (PaymentResult result) {
        if (result.isSuccess) {
          final txRef = result.reference;
          // Confirmer la commande côté serveur
        } else if (result.isFailed) {
          print('Échec: ${result.message}');
        }
      },
    ),
  ),
);
```

### Paramètres

-   `token` : Votre clé d'API.
-   `id` : Identifiant de votre boutique.
-   `amount` : Montant à payer.
-   `redirecturl` : Route ou URL de redirection après paiement réussi.
-   `errorredirecturl` : Route ou URL de redirection après paiement échoué.
-   `reference` : Référence personnalisée de la transaction (idempotence).
-   `locale` : Langue de l'interface : `AppLocale.fr` / `AppLocale.en`
-   `hide_identity_form` : Masque le formulaire d'identité (nom / email) si déjà connu.
-   `name_shop` : Nom de la boutique affiché dans la modale.
-   `trans_key` : Chaîne de 15 caractères aléatoires.
-   `callback_info` : Données additionnelles (Map) renvoyées par le webhook.
-   `onPaymentResult` : Callback appelé après le paiement. Reçoit un PaymentResult avec : status, reference, message, isSuccess, isFailed.

### 4\. Configurer les routes dans MaterialApp

```dart
MaterialApp(
  title: 'Mon App',
  routes: {
    '/success': (context) => const SuccessPage(),
    '/error': (context) => const EndErrorPage(),
  },
)
```

Les redirections externes (URLs http/https) sont également supportées.

### 🇳🇬 Nigeria (NGN)

Le Nigeria figure dans la liste des pays du Mobile Money, comme les autres pays. Quand le client le choisit, le montant est payé **en nairas (NGN), sans conversion**, et aucun numéro de téléphone n'est demandé : le client choisit le mode de paiement bancaire.

| Mode | Réseau | Montant | Parcours du client |
| --- | --- | --- | --- |
| Virement bancaire | BANK TRANSFER NG | 100 – 10 000 000 NGN | Un compte bancaire temporaire s'affiche (banque, numéro, nom, heure d'expiration). Le client y vire le montant total depuis sa banque avant l'expiration (≈ 30 min). Le statut est vérifié pendant 30 min. |
| Pay with Bank | PAY WITH BANK NG | 200 – 10 000 000 NGN | Le client choisit sa banque (ex. Opay, PalmPay) et valide le paiement sur la page de sa banque, puis revient sur le site. Le statut est vérifié pendant 10 min. |

Disponible à partir de `feexpay_flutter_v2` 1.4.0. La page de la banque (Pay with Bank) s'ouvre dans l'application ; `redirecturl` sert d'URL de retour. `onPaymentResult` est appelé comme pour les autres moyens de paiement.

Les frais sont calculés par l'API, comme pour les autres réseaux. Le Nigeria doit être activé sur votre compte FeexPay.

Le montant n'est jamais converti : un paiement de 5 000 NGN ne règle pas une commande de 5 000 XOF. Avant de livrer, vérifiez côté serveur le statut de la transaction, y compris le champ `currency` renvoyé par l'API.

 [Précédent

PHP SDK]  [Suivant

WordPress]
