# Merchant Card Form SDK demo

This demo showcases the Revolut Merchant Card Form SDK for accepting card payments in React Native. It demonstrates SDK initialisation, the `RevolutMerchantCardFormKit` prebuilt UI, and payment result handling.

For the full integration guide, see [Accept card payments in React Native](https://developer.revolut.com/docs/guides/merchant/accept-payments/online-payments/card-payments/mobile/react-native).

## Architecture

- **Client (this demo)** - React Native app that initialises the SDK, presents the card entry UI via `RevolutMerchantCardFormKit`, and handles the payment result. To test a real payment, manually supply an order token from your backend or via the Merchant API directly.
- **Server (not included)** - Your backend must create orders via the [Merchant API](https://developer.revolut.com/docs/merchant/create-order) and return the order token to your app. The demo accepts the token as a manual input.

## Requirements

- Node.js 20 or later
- Ruby 2.6.10 or later (iOS only)
- CocoaPods (iOS only — installed via Bundler)
- Xcode (iOS)
- Android Studio (Android)

## Project setup

### 1. Clone the repository

```bash
git clone https://github.com/revolut-mobile/revolut-payments-react-native.git
cd revolut-payments-react-native/packages/revolut-merchant-card-form-demo
```

### 2. Install dependencies

```bash
npm install
# or
yarn install
```

### 3. Configure your API key

In `src/App.tsx`, replace the placeholder with your Merchant API public key:

```typescript
const MERCHANT_PUBLIC_KEY = 'pk_123...'; // Your Merchant API Public key
```

You can get your Sandbox API keys from [Revolut Business Sandbox](https://sandbox-business.revolut.com/settings/apis?tab=merchant-api) for testing.

### 4. Install iOS native dependencies

> [!NOTE]
> This only needs to be run on first clone or after updating native dependencies.

```bash
bundle install
cd ios
bundle exec pod install
cd ..
```

For more information, see the [CocoaPods Getting Started guide](https://guides.cocoapods.org/using/getting-started.html).

### 5. Run the application

```bash
# iOS
npm run ios
# or
yarn ios

# Android
npm run android
# or
yarn android
```

If everything is set up correctly, you should see the demo app running in the Android Emulator, iOS Simulator, or your connected device.

> [!TIP]
> You can also build directly from Xcode or Android Studio.

## Related

- [Accept card payments in React Native](https://developer.revolut.com/docs/guides/merchant/accept-payments/online-payments/card-payments/mobile/react-native) - full integration guide for this SDK.
- [Merchant API: Create an order](https://developer.revolut.com/docs/merchant/create-order) - API endpoint to create the order token required by the demo.
- [Test cards](https://developer.revolut.com/docs/guides/merchant/test-and-go-live/testing/test-cards) - use these for testing in the Sandbox environment.
- [Revolut Business Sandbox](https://sandbox-business.revolut.com) - create your Revolut Business sandbox account.
- [Use webhooks to track the payment lifecycle](https://developer.revolut.com/docs/guides/merchant/monitor-and-observe/webhooks/using-webhooks) - learn how to receive server-side payment notifications.
