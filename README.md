# Revolut React Native payment SDK demos

This repository contains demo applications for Revolut's React Native payment SDKs, providing simple, practical examples to help you integrate Revolut's payment solutions in your mobile app.

> [!NOTE]
> These are demo applications designed to show how a basic client-side SDK integration works. They use placeholder API keys and mocked order creation — you will need your own backend to create real orders via the Merchant API.

## About

- [**Revolut Pay Lite SDK demo**](packages/revolut-pay-lite-demo) - demonstrates how to accept Revolut Pay payments using the `RevolutPayButton` component and handle the complete payment flow.
- [**Merchant Card Form SDK demo**](packages/revolut-merchant-card-form-demo) - demonstrates how to accept card payments using the `RevolutMerchantCardFormKit` component to present a prebuilt card entry UI.

## Get started

Clone this repository and install the required dependencies:

```sh
# npm
npm install

# Yarn
yarn install
```

> [!NOTE]
> Run this command from the root of the repository.

## Documentation and resources

- [Accept Revolut Pay payments in React Native](https://developer.revolut.com/docs/guides/merchant/accept-payments/online-payments/revolut-pay/mobile/react-native) - full integration guide for the Revolut Pay Lite SDK.
- [Accept card payments in React Native](https://developer.revolut.com/docs/guides/merchant/accept-payments/online-payments/card-payments/mobile/react-native) - full integration guide for the Merchant Card Form SDK.
- [Revolut Merchant API reference](https://developer.revolut.com/docs/merchant/merchant-api) - explore the features of the Merchant API.
- [Revolut Business Sandbox](https://sandbox-business.revolut.com) - create a test account and get your API keys.
- [Test cards](https://developer.revolut.com/docs/guides/merchant/test-and-go-live/testing/test-cards) - use these to make test payments in the Sandbox environment.

---

© Revolut LTD
