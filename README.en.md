<!-- ── Language switch (EN active) ──────────────────────────────────── -->
<div align="left" style="margin:0 0 14px 0;">

  <span style="display:inline-block;
               padding:.28rem .6rem;
               border:1px solid rgba(0,0,0,.18);
               border-radius:10px 0 0 10px;
               font-weight:400;
               font-size:12px;
               letter-spacing:.06em;
               color:#111827;
               background:linear-gradient(180deg,#ffffff,#e9edf2);
               box-shadow:0 1px 0 rgba(0,0,0,.06);">
    [RU][ru]
  </span><span style="display:inline-block;
               margin-left:-1px;
               padding:.28rem .6rem;
               border:1px solid rgba(0,0,0,.14);
               border-radius:0 10px 10px 0;
               font-weight:400;
               font-size:12px;
               letter-spacing:.06em;
               background:linear-gradient(180deg,#f3f4f6,#ffffff);
               box-shadow:inset 0 2px 6px rgba(0,0,0,.10);">
    EN
  </span>

</div>
<!-- ────────────────────────────────────────────────────────────────── -->

# flutter_rustore_billing

Flutter RuStoreSDK for payment integration

## [RuStore Documentation](https://help.rustore.ru/rustore/for_developers/developer-documentation/sdk_payments/sdk_payments_flutter)

### Contents

- [flutter\_rustore\_billing](#flutter_rustore_billing)
  - [RuStore Documentation](#rustore-documentation)
    - [Contents](#contents)
    - [Preparing Required Parameters](#preparing-required-parameters)
    - [Example Implementation](#example-implementation)
    - [Setting Up the Example App](#setting-up-the-example-app)
    - [Payment Operation Conditions](#payment-operation-conditions)
  - [Integration into Project](#integration-into-project)
    - [Handling Deeplink](#handling-deeplink)
  - [Initialization](#initialization)
  - [Checking Payment Availability](#checking-payment-availability)
  - [Working with Products](#working-with-products)
    - [Retrieving Product List](#retrieving-product-list)
  - [Working with Purchases](#working-with-purchases)
    - [Retrieving Purchase List](#retrieving-purchase-list)
    - [Buying a Product](#buying-a-product)
    - [Consuming (Confirming) a Purchase](#consuming-confirming-a-purchase)
  - [Test Data](#test-data)
  - [Distribution Conditions](#distribution-conditions)
    - [Technical Support](#technical-support)

### Preparing Required Parameters

To correctly set up the example app, you need to prepare:

1. `consoleApplicationId` - app ID from RuStore Developer Console (example: [https://console.rustore.ru/apps/123456](https://console.rustore.ru/apps/123456)), here `consoleApplicationId` = 123456
2. `applicationId` - from the app published in RuStore Developer Console, found in your project's build.gradle file

   ```
    android {
       defaultConfig {
       applicationId = "ru.rustore.sdk.billingexample"
       }
    }
   ```
3. `availableProductIds` - [subscriptions](https://www.rustore.ru/help/developers/monetization/create-app-subscription/) and [one-time purchases](https://www.rustore.ru/help/developers/monetization/create-paid-product-in-application/) available in your app
4. `release.keystore` - signature used to sign the app published in RuStore console.
5. `release.properties` - this file must contain the signing parameters of the app published in RuStore console. [How to work with APK signature keys](https://www.rustore.ru/help/developers/publishing-and-verifying-apps/app-publication/apk-signature/)

### Example Implementation

To learn how to properly integrate payments, it is recommended to review the [example app](https://gitflic.ru/project/rustore/flutter-rustore-billing/file?file=example)

### Payment Operation Conditions

To process payments, the following conditions must be met:

- RuStore must support payment functionality.
- The app must not be blocked in RuStore.
- In-app purchases must be enabled in the RuStore Developer Console.

## Integration into Project

To add the package to your project, run:

```
flutter pub add flutter_rustore_billing
```

This command will add the following line to your pubspec.yaml file:

```
dependencies:
    flutter_rustore_billing: ^10.3.1
```

### Handling Deeplink

For proper operation of payments through third-party apps (SBP or SberPay), you need to correctly implement deeplink handling. For this, specify an intent-filter with your project’s scheme in AndroidManifest.xml:

```
<activity
android:name=".sample.MainActivity">

    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
  
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="yourappscheme" />
    </intent-filter>

</activity>
```

where "yourappscheme" is your deeplink scheme, which can be changed to another one.

This scheme must match the one passed in the `initialize()` method.

## Initialization

Before calling library methods, you must initialize it. Call the `RustoreBillingClient.initialize()` method:

```
RustoreBillingClient.initialize(
    "123456",
    "yourappscheme://iamback",
    ).then((value) {
        print("initialize success: $value");
    }, onError: (err) {
        print("initialize err: $err");
});
```

123456 - app ID from RuStore Developer Console (example: [https://console.rustore.ru/apps/123456](https://console.rustore.ru/apps/123456)).
yourappscheme://iamback - deeplink scheme needed for returning to your app after payment via a third-party app (e.g., SberPay or SBP). The SDK generates its own host for this scheme.
It is important that the deeplink scheme passed in `deeplinkScheme` matches the scheme specified in AndroidManifest.xml under "Handling Deeplink".

## Checking Payment Availability

To check if payments are available, the following conditions must be met:

- RuStore must be installed on the user's device.
- RuStore must support payment functionality.
- The user must be logged into RuStore.
- The user and app must not be blocked in RuStore.
- In-app purchases must be enabled in the RuStore Developer Console.
- This version of the SDK returns a message about payment availability.

```
RustoreBillingClient.available().then((value) {
     value.when(
        available: () => // Process purchases available,
        unknown: () => // Process purchases unknown,
        unavailable: (e) => // Process purchases unavailable,
      );
    }, onError: (err) {
        print("available err: $err");
});
```

## Checking RuStore Installation

The `isRuStoreInstalled` method is used to verify if RuStore is installed on the user's device.
This check is necessary for implementing correct logic for handling products and purchases.

```
RustoreBillingClient.isRustoreInstalled().then((value) {
        print("isRustoreInstalled $value");
    }, onError: (err) {
        print("isRustoreInstalled err: $err");
});
```

The following SDK methods require user authorization:

- RustoreBillingClient.products(ids)
- RustoreBillingClient.purchases()
- RustoreBillingClient.purchase(id)

If RuStore is not installed on the user's device, a web authorization dialog will appear every time, which may negatively affect the user experience.

## Checking User Authorization Status

```
RustoreBillingClient.getAuthorizationStatus().then((value) {
        print("getAuthorizationStatus $value");
    }, onError: (err) {
        print("getAuthorizationStatus err: $err");
});
```

## Working with Products

### Retrieving Product List

To get products, use the `RustoreBillingClient.products(ids)` method:

```
RustoreBillingClient.products(ids).then((response) {
        for (final product in response.products) {
            print(product?.productId);
        }
    }, onError: (err) {
        print("products err: $err");
});
```

`ids: List<String?>` - list of product IDs.

The method returns `ProductsResponse`:

```
class ProductsResponse {
    int code;
    String? errorMessage;
    String? errorDescription;
    String? traceId;
    List<Product?> products;
    List<DigitalShopGeneralError?> errors;
}
```

- code - response code.
- errorMessage - error message.
- errorDescription - error description.
- traceId - error identifier.
- errors - list of errors.
- products - list of products.

Structure of `DigitalShopGeneralError` error:

```
class DigitalShopGeneralError {
    String? name;
    int? code;
    String? description
}
```

- name - error name.
- code - error code.
- description - error description.

Structure of `Product`:

```
class Product {
    String productId;
    String? productType;
    String productStatus;
    String? priceLabel;
    int? price;
    String? currency;
    String? language;
    String? title;
    String? description;
    String? imageUrl;
    String? promoImageUrl;
    Subscription? subscription;
}
```

- productId - product ID.
- productType - type of product.
- productStatus - status of product.
- priceLabel - formatted price including currency symbol in [language].
- price - price in minimal units.
- currency - ISO 4217 currency code.
- language - language using BCP 47 encoding.
- title - product name in [language].
- description - product description in [language].
- imageUrl - link to image.
- promoImageUrl - link to promotional image.
- subscription - subscription details, returned only for subscription-type products.

Structure of `Subscription`:

```
class Subscription {
    SubscriptionPeriod? subscriptionPeriod;
    SubscriptionPeriod? freeTrialPeriod;
    SubscriptionPeriod? gracePeriod;
    String? introductoryPrice;
    String? introductoryPriceAmount;
    SubscriptionPeriod? introductoryPricePeriod;
}
```

- subscriptionPeriod - subscription period.
- freeTrialPeriod - trial period.
- gracePeriod - grace period.
- introductoryPrice - formatted introductory price including currency symbol in product:language.
- introductoryPriceAmount - introductory price in minimal currency units (in kopecks).
- introductoryPricePeriod - introductory price calculation period.

Structure of `SubscriptionPeriod`:

```
class SubscriptionPeriod {
    int years;
    int months;
    int days;
}
```

- years - number of years.
- months - number of months.
- days - number of days.

## Working with Purchases

### Retrieving Purchase List

To retrieve the list of purchases, use the `RustoreBillingClient.purchases()` method:

```
RustoreBillingClient.purchases().then((response) {
        for (final product in response.purchases) {
            print(product?.purchaseId);
        }
    }, onError: (err) {
        print("purchases err: $err");
});
```

The method returns `PurchasesResponse`:

```
class PurchasesResponse {
    int code;
    String? errorMessage;
    String? errorDescription;
    String? traceId;
    List<Purchase?> purchases;
    List<DigitalShopGeneralError?> errors;
}
```

- code - response code.
- errorMessage - error message.
- errorDescription - error description.
- traceId - error identifier.
- errors - list of errors.
- purchases - list of purchases.

Structure of `DigitalShopGeneralError` error:

```
class DigitalShopGeneralError {
    String? name;
    int? code;
    String? description;
}
```

- name - error name.
- code - error code.
- description - error description.

Structure of `Purchase`:

```
class Purchase {
    String? purchaseId;
    String? productId;
    String? productType;
    String? language;
    String? purchaseTime;
    String? orderId;
    String? amountLabel;
    int? amount;
    String? currency;
    int? quantity;
    String? purchaseState;
    String? developerPayload;
    String? invoiceId;
    String? subscriptionToken;
}
```

- purchaseId - purchase ID.
- productId - product ID.
- productType - product type.
- description - purchase description.
- language - language using BCP 47 encoding.
- purchaseTime - time of purchase (RFC 3339 format).
- orderId - unique payment ID generated by the app (uuid).
- amountLabel - formatted purchase price including currency symbol in [language].
- amount - price in minimal currency units.
- currency - ISO 4217 currency code.
- quantity - number of products.
- purchaseState - state of purchase.
  - CREATED - created.
  - INVOICE_CREATED - created, awaiting payment.
  - CONFIRMED - confirmed.
  - PAID - paid.
  - CANCELLED - purchase cancelled.
  - CONSUMED - purchase consumption confirmed.
  - CLOSED - subscription cancelled.
- developerPayload - developer-defined string containing additional order information.
- invoiceId - invoice ID.
- subscriptionToken - token for server-side validation of purchase.

### Buying a Product

To initiate a product purchase, use the `RustoreBillingClient.purchase(id)` method:

```
RustoreBillingClient.purchase(id, developerPayload: developerPayload, orderId: orderId).then((response) {
        print("purchase success: $response");
    }, onError: (err) {
        print("purchase err: $err");
});
```

- id - product ID.
- developerPayload — string with additional order information you can set during purchase initiation.
- orderId — unique payment ID generated by the app (optional parameter). If provided, it will be returned in the API response. If not provided, it will be auto-generated (uuid). Maximum length is 150 characters.

Structure of `PaymentResult`:

```
class PaymentResult {
    SuccessInvoice? successInvoice;
    InvalidInvoice? invalidInvoice;
    SuccessPurchase? successPurchase;
    InvalidPurchase? invalidPurchase;
}
```

Structure of `SuccessInvoice`:

```
class SuccessInvoice {
    String invoiceId;
    String finishCode;
}
```

Structure of `InvalidInvoice`:

```
class InvalidInvoice {
    String? invoiceId;
}
```

Structure of `SuccessPurchase`:

```
class SuccessPurchase {
    String finishCode;
    String? orderId;
    String purchaseId;
    String productId;
}
```

Structure of `InvalidPurchase`:

```
class InvalidPurchase {
    String? purchaseId;
    String? invoiceId;
    String? orderId;
    int? quantity;
    String? productId;
    int? errorCode;
}
```

- `SuccessInvoice` - payments completed successfully.
- `InvalidInvoice` - payments completed without invoice. Likely due to incorrect invoice (empty string, etc.).
- `SuccessPurchase` - successful digital item purchase result.
- `InvalidPurchase` - digital item purchase failed.

Possible statuses for `finishCode`:

- SUCCESSFUL_PAYMENT - successful payment.
- CLOSED_BY_USER - cancelled by user.
- UNHANDLED_FORM_ERROR - unknown error.
- PAYMENT_TIMEOUT - payment timeout error.
- DECLINED_BY_SERVER - declined by server.
- RESULT_UNKNOWN - unknown payment status.

### Consuming (Confirming) a Purchase

RuStore contains the following product types:

- CONSUMABLE - consumable (can be bought multiple times, e.g., crystals in an app).
- NON_CONSUMABLE - non-consumable (can be bought once, e.g., ad-free mode in an app).
- SUBSCRIPTION - subscription (can be bought for a period, e.g., streaming service subscription).

Consumption is required only for CONSUMABLE products in the `PurchaseState.PAID` state.

To consume a purchase, use the `RustoreBillingClient.confirm(id)` method:

```
RustoreBillingClient.confirm(id).then((response) {
        print("confirm success: $response");
    }, onError: (err) {
        print("confirm err: $err");
});
```

- id - purchase ID.

The method returns `ConfirmPurchaseResponse`:

```
class ConfirmPurchaseResponse {
    int code;
    String? errorMessage;
    String? errorDescription;
    String? traceId;
    List<DigitalShopGeneralError?> errors;
}
```

- code - response code.
- errorMessage - error message for the user.
- errorDescription - detailed error message.
- traceId - error identifier.
- errors - list of errors.

Structure of `DigitalShopGeneralError` error:

```
class DigitalShopGeneralError {
    String? name;
    int? code;
    String? description;
}
```

- name - attribute name of the error.
- code - error code.
- description - error description.

## Test Data

[Test bank cards link](https://securepayments.sberbank.ru/wiki/doku.php/test_cards).

## Distribution Conditions

This software, including source codes, binary libraries, and other files, is distributed under the MIT license. Licensing information is available in the `MIT-LICENSE.txt` document.

### Technical Support

If you have questions about integrating the payment SDK, contact us at [this link](https://www.rustore.ru/help/sdk/payments).

[ru]: README.md
[en]: README.en.md
