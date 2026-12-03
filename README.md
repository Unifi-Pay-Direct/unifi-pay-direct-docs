# Unifi Pay Direct

🌐 **Language**: English | [한국어](README.ko.md) | [日本語](README.ja.md) | [ไทย](README.th.md) | [繁體中文](README.zh-Hant.md)

Accept **stablecoin payments** (USDT, JPYC) with **zero pre-screening**, using a single HMAC-signed REST API - no SDK required.

Unifi Pay Direct is a smart-contract-based payment product from Unifi Pay. Unlike traditional payment gateways, merchants can self-register through the Unifi Pay Console and start accepting payments immediately, without a manual business review process. Payments are never held by Unifi Pay - funds move directly from the buyer's wallet to the seller's registered settlement wallet through a smart contract.

## Why Unifi Pay Direct

- **No pre-screening** - sign up and start integrating the same day; there is no manual merchant review process before you can create payment links.
- **Smart-contract settlement** - payment funds are not custodied by Unifi Pay. They are distributed directly to the seller's registered wallet by the smart contract itself.
- **Simple integration** - a REST API with HMAC request signing. No SDK installation, no client library dependency.
- **Multi-asset, multi-currency** - buyers pay in USDT or JPYC; sellers can price orders in USD, JPY, or KRW (support for IDRP is planned).
- **Low, transparent fee** - a flat 1% Protocol Fee, deducted automatically at settlement.
- **Safe to test** - A Preview environment is available on Kaia's Kairos Testnet for integration testing, while Production runs on Kaia Mainnet.

## Unifi Pay Direct vs. Unifi Pay Classic

Unifi Pay also offers **Classic**, a separate product for merchants who want to keep an existing PG-style integration while still accepting stablecoin payments and settling in fiat. The two products are aimed at different integration styles:

| | Direct | Classic |
|---|---|---|
| Integration style | New REST API, payment-link based | Existing PG-style integration |
| Onboarding | Self-serve, no pre-screening | Separate onboarding required |
| Settlement | Stablecoin, direct to seller wallet | Fiat, no crypto wallet required |
| Typical fit | Merchants using self-serve payment-link or API integration | Merchants using an existing PG-style integration |

This repository documents **Direct** only. See [the Unifi Pay website](https://pay.unifi.me/) for more information about Unifi Pay Direct and Classic.

## Key Features

- API integration without an SDK
- HMAC authentication for server-to-server requests
- Payment link creation, listing, forced expiry, and per-link transaction history
- Payment status API
- Payment history API (full-status and settlement-only, with cursor export)
- Refund API (DIRECT), with eligibility check and dedicated status lookup
- Store lookup API
- Webhook support for payment results
- USDT and JPYC payments
- USD, JPY, and KRW order currencies
- Immediate settlement to a registered Kaia Mainnet wallet
- Preview environment on Kairos Testnet
- 1% Protocol Fee

## Integration Flow

1. Sign up for the Unifi Pay Console.
2. Register seller and store information.
3. Register a Kaia Mainnet settlement wallet.
4. Issue an API Key and API Secret.
5. Create an HMAC signature for the API request.
6. Request a payment link through the API.
7. Redirect or share the returned payment URL with the customer.
8. Receive payment results through Webhook when a `callbackUrl` is registered, and use the Payment Status API to retrieve detailed payment information when needed.
9. The payment amount, excluding the Protocol Fee, is settled to the registered wallet.

## API Environments

| Environment | Network | Base URL |
|---|---|---|
| Preview | Kairos Testnet | `https://app-api-pay.unifi.me` |
| Production | Kaia Mainnet | `https://api-pay.unifi.me` |

## Authentication

Server-to-server API requests use **HMAC authentication**.

Required request headers:

```text
X-API-Key
X-Timestamp
X-Authorization-Hmac
```

HMAC signature:

```text
BASE64(
  HMACSHA256(
    apiSecret,
    HTTP_METHOD
    + URI
    + X-API-Key
    + X-Timestamp
    + REQUEST_BODY
  )
)
```

`X-Timestamp` must be within five minutes of the current server time; requests outside that window are rejected to prevent replay attacks.

This document reflects API **v2** (the current default). A legacy v1 remains available for existing partners but is being phased out - use v2 for any new integration.

## Create a Payment Link

```http
POST /api/seller/v2/payment/link
```

Example request body:

```json
{
  "requestId": "REQ-20260304-0001",
  "storeId": "123",
  "serviceName": "MyShop",
  "itemName": "Premium Plan",
  "itemPrice": 12.34,
  "orderCurrencyCode": "USD",
  "returnUrl": "https://myshop.com/payment/return",
  "callbackUrl": "https://myshop.com/payment/callback",
  "expiresAt": "2026-08-31T00:00:00Z"
}
```

The response includes:

```json
{
  "linkUrl": "<payment-link-url>",
  "linkId": "<payment-link-id>"
}
```

Send the returned `linkUrl` to the customer to start the payment. `requestId` is an idempotency key - resubmitting the same value is rejected as a duplicate issuance.

A payment-link transaction has no `transactionId` until the customer actually pays, so the Payment Status API can't be polled beforehand - `callbackUrl` is effectively mandatory for this flow. It must also belong to a domain already registered in the Console (see Webhook, below): at link-creation time Unifi Pay sends an empty POST to `callbackUrl` to check reachability (redirects aren't followed), and if that gets no response or a 404, the link is not issued and the request fails with `406 PAYMENT_INVALID_REQUEST`.

## List Payment Links

```http
GET /api/seller/v2/payment/link?status={ACTIVE|EXPIRED}&page={page}&size={size}
```

Defaults to `status=ACTIVE`. `size` defaults to 20 (other list endpoints below default to 50). A `status=EXPIRED` query only returns links that expired within the last 30 days; older expired links are excluded.

## Disable a Payment Link

```http
POST /api/seller/v2/payment/link/{linkId}/disable
```

Force-expires the link immediately, making it unusable for new payments. This cannot be undone.

## Look Up a Payment Link's Transactions

```http
GET /api/seller/v2/payment/link/{linkId}/transaction?to={to}&from={from}
```

Returns every transaction created from the given link, in any status (including `FAILED` and `CANCELED`), even if the link has since expired or didn't have a `callbackUrl` registered. `to` is required; `from` defaults to the link's issuance time if omitted, and the queryable range is capped at 90 days. Also supports `status`, `paymentType`, and cursor-based pagination (`cursor`/`size`, no `page`). This is a polling endpoint, not a Webhook replacement - use it to recover a transaction's result if a Webhook was missed.

## Check Payment Status

```http
GET /api/seller/v2/payment/{transactionId}
```

Payment status can include:

- `CREATED` - Payment created
- `PENDING` - Payment in progress
- `PAID` - Payment successful
- `CONFIRMED` - Settlement complete (final)
- `FAILED` - Payment failed (final)
- `CANCELED` - Payment canceled (final)

## Webhook

Up to 5 callback domains can be registered in advance; registration is optional, but any registered domain must use `https://`. Domain matching is allowlist-based - only the domain is checked, not the path or query string. Specifying a `callbackUrl` whose domain isn't registered is rejected at link-creation time.

If a `callbackUrl` is provided when creating a payment link, Unifi Pay sends the payment result asynchronously for the same `transactionId`. On success, that's two calls - the 1st Webhook when status becomes `PAID`, and the 2nd when it becomes `CONFIRMED`. If the payment doesn't succeed, a single Webhook arrives instead, with status `FAILED` or `CANCELED`. Don't assume a fixed delivery count - branch on whatever `status` you receive, and handle every delivery idempotently, since delivery can also be retried. You can switch the UI to a payment-complete screen as soon as the 1st (`PAID`) Webhook arrives.

1st Webhook (`PAID`):

```json
{
  "transactionId": "<transaction-id>",
  "orderId": "<order-id>",
  "status": "PAID",
  "type": "PURCHASE"
}
```

2nd Webhook (`CONFIRMED`):

```json
{
  "transactionId": "<transaction-id>",
  "orderId": "<order-id>",
  "status": "CONFIRMED",
  "type": "PURCHASE"
}
```

`blockchainTxId` and `blockchainNetworkFee` are not present yet at `PAID` - they're only returned once the payment reaches `CONFIRMED`, so read amount and blockchain details from the Payment Status API after the 2nd Webhook.

The receiving server must return:

```http
HTTP 200 OK
```

If Webhook delivery fails because of a `5xx` response or no response, Unifi Pay retries delivery on a backoff schedule:

| Retry | Delay |
|---|---|
| 1st | 3 seconds |
| 2nd | 30 seconds |
| 3rd | 10 minutes |
| 4th | 1 hour |
| 5th | 3 hours |

When a `callbackUrl` is registered, payment results are delivered via Webhook. For detailed payment information, use the Payment Status API after receiving the Webhook.

## Payment History

Two endpoints cover payment and refund records, scoped differently:

```http
GET /api/seller/v2/payment/transaction
```

Returns records in any status (`CREATED`, `PENDING`, `PAID`, `CONFIRMED`, `FAILED`, `CANCELED`), filterable by date (max 90-day range per request) or payment type.

```http
GET /api/seller/v2/payment/settlement/transaction
```

Returns `CONFIRMED`-only (settled) records, filterable by date, payment type, transaction ID, or settlement ID.

For walking the full history (e.g. bulk export), use the cursor-paginated variant instead of `page`/`size`:

```http
GET /api/seller/v2/payment/settlement/transaction/cursor
```

Also limited to a 90-day date range per request; does not support filtering by a single transaction ID or settlement ID.

## Look Up a Store

```http
GET /api/seller/v2/store
```

Lists the partner's registered stores, including each store's `partnerStoreId`, `name`, `status`, `orderCurrencyCodes`, and `paymentCurrencyCodes`. Use the returned `partnerStoreId` as the `storeId` when creating a payment link.

## Supported Payment Options

| Item | Supported |
|---|---|
| Payment assets | USDT, JPYC |
| Order currencies | USD, JPY, KRW |
| Production network | Kaia Mainnet |
| Preview network | Kairos Testnet |
| Protocol Fee | 1% |

IDRP is planned for future support. KRW orders are always settled in USDT or JPYC - the order amount is converted to the payment currency at checkout. KRW amounts must be whole numbers (no decimals).

## Refunds

Refunds can be requested either through the Unifi Pay Console's Refund menu or through the Refund API. Either way, the seller must sign and send the refund on-chain using a Unifi Wallet - because it's a new on-chain transfer rather than a reversal of the original payment, the 1% Protocol Fee from the original payment is not returned.

A refund can only be requested while the original payment is `CONFIRMED` and was a DIRECT payout. Only one refund can be in progress per original payment at a time, and an unsigned draft is automatically canceled. Refunds must be requested within 365 days of the original payment's completion.

Before submitting a refund, you can check whether it's allowed:

```http
GET /api/seller/v2/payment/refund/lookup?transactionId={transactionId}
```

Returns `refundable` (boolean) and `refundableAmount`; when not refundable, a `reason` code explains why: `ORIGINAL_NOT_CONFIRMED`, `ORIGINAL_NOT_REFUNDABLE`, `FULLY_REFUNDED`, or `NOT_DIRECT_PAYOUT`.

```http
POST /api/seller/v2/payment/refund/direct
```

Example request body:

```json
{
  "requestId": "RFD-20260907-0001",
  "orderId": "LINK-3kQ9xR2mN7pLw8vBc1dEfH-a1B2c3D4e5F6",
  "orderCurrencyCode": "USD",
  "orderAmount": 30.0,
  "isPartial": true
}
```

The response includes:

```json
{
  "transactionId": "<refund-transaction-id>",
  "startPageUrl": "<refund-signing-page-url>"
}
```

The seller must sign at `startPageUrl` with their Unifi Wallet before the refund is executed; track its status with `transactionId`.

As seen through the Payment Status/History API, a refund's status can be `CREATED`, `PENDING`, `PAID` (signed, not yet settled), `CONFIRMED` (final), `FAILED` (final), or `CANCELED` (final, e.g. when an unsigned draft auto-cancels). Refund results are delivered through the same Webhook as payments, with `type: "REFUND"`. Refund history can be retrieved from the Payment History API by filtering on `paymentType=REFUND`.

For a refund-specific view (including its on-chain settlement detail), use the dedicated status endpoint:

```http
GET /api/seller/v2/payment/refund/{transactionId}
```

This returns a more granular lifecycle (`CREATED`, `REQUESTED`, `SUBMITTED`, `PAID`, `CONFIRMED`, `FAILED`, `CANCELED`) plus `failType`, `blockchainTxId`, and `blockchainNetworkFee` once settled. `REQUESTED` and `SUBMITTED` are both reported as `PENDING` in the Payment Status/History API.

## FAQ

More detail is available on the [Unifi Pay Help Center](https://pay.unifi.me/help/); a few integration-relevant highlights:

- **Is there a signup or setup fee?** No. The only cost is the 1% Protocol Fee, deducted automatically at the time of payment.
- **What is the App ID?** It's an internal identifier assigned automatically at signup - it isn't something you enter during seller registration, and it isn't shown in the Console. Already-issued App IDs stay unchanged, so there's nothing to reissue or migrate.
- **How is the settlement wallet registered?** Either by entering an existing external/exchange wallet address on Kaia Mainnet, or by connecting a Unifi Wallet. Refund transfers always require a Unifi Wallet, regardless of which method was used to register the settlement wallet.
- **Is there a payment amount limit?** Yes. The supported amount ranges are 0.01-999,999 USD / 1-999,999,999 JPY / 1-999,999,999 KRW (whole numbers only) for order currencies, and 0.01-9,999,999 USDT / 1-999,999,999 JPYC for payment currencies. Very low-priced items may not be payable in a currency whose minimum exceeds the item price.
- **Is a test environment available?** Yes - the Preview environment is available on Kairos Testnet for integration testing before going live on Kaia Mainnet.
- **What happens when an API key is reissued?** The previous key immediately loses access for new payment links and history queries, but payment links already created with it continue to work normally.
- **What if I miss a Webhook?** Beyond Unifi Pay's own retry schedule, you can look up a specific link's transactions directly with the per-link transaction history API, without waiting for a retry.

## Documentation

- Unifi Pay Direct
  https://pay.unifi.me/direct/

- Unifi Pay Direct Guide
  https://pay.unifi.me/guides/

- API Reference
  https://pay.unifi.me/api-reference-direct/

- Unifi Pay Console
  https://console.unifi.me/

- Preview Console
  https://app-console.unifi.me/

- Help Center / FAQ
  https://pay.unifi.me/help/
