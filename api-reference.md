# Sellapay API v1 Reference

This document describes the current server-to-server business API hosted at
`https://app.sellapay.co.ke`. The API supports M-Pesa collections and payouts,
Sellapay wallet transfers, balance and transaction queries, and signed
business webhooks. M-Pesa is the supported provider for the documented
collection and payout endpoints.

## Base URL

```text
https://app.sellapay.co.ke/v1
```

All examples use the same base URL. The API key must match the M-Pesa
environment configured for the account.

## Endpoint index

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/v1/authorize` | Validate a key and return its business/environment |
| `GET` | `/v1/balance` | Read the authenticated business wallet balance |
| `POST` | `/v1/payments` | Create an M-Pesa STK charge or hosted payment link |
| `POST` | `/v1/payouts/mobile` | Send a B2C payout to a Kenyan mobile number |
| `POST` | `/v1/payouts/b2b` | Send a B2B payment to a Paybill or Till |
| `POST` | `/v1/transfers/internal` | Transfer funds to another Sellapay wallet |
| `GET` | `/v1/transactions` | List this business's sent and received transactions |
| `GET` | `/v1/transactions/{transactionId}` | Read transaction details |
| `GET` | `/v1/transactions/{transactionId}/status` | Read current transaction status |
| `GET`, `PUT` | `/v1/webhook` | Read or configure the business webhook |

## Authentication

Send the business secret key directly as a Bearer token:

```http
Authorization: Bearer sk_live_<secret>
```

`GET /v1/authorize` validates the Bearer key and returns the bound business
and environment; it does not exchange the key for a JWT or another access
token. Keys are created in the business dashboard under **Integrations → API
credentials**. Sandbox secrets start with `sk_test_`; live secrets start with
`sk_live_`. The secret suffix is 48 hexadecimal characters.

Keys are displayed only when created or regenerated. Keep them on your server,
and regenerate a key immediately if it may have been exposed. Using a key for
the wrong environment or an inactive business is rejected. M-Pesa collection
and payout endpoints also require M-Pesa to be enabled for the business;
mobile and B2B payouts require verified business KYC.

## Endpoint: create an M-Pesa payment or checkout

```http
POST /v1/payments
```

Start an M-Pesa STK Push immediately, or create a hosted one-time checkout
link. Payment completion is asynchronous and is reported through webhooks.

### Headers

| Header | Required | Description |
| --- | --- | --- |
| `Authorization` | Yes | `Bearer` followed by the business secret API key |
| `Idempotency-Key` | Yes | Unique key for one logical payment; 8–128 characters |
| `Content-Type` | Yes | `application/json` |

Use the same idempotency key when retrying the same payment after a timeout or
network interruption. Use a new key for a new payment. Reusing a key returns
the original payment or hosted checkout rather than creating another resource.
For STK Push, retries must keep the same amount and phone number; for hosted
checkout, all request fields must match the original request. Reusing a key
across collection modes, or changing the amount or phone number, returns
`409 Conflict`.

### JSON body

The body is strict: fields not listed here are rejected.

| Field | Type | Required | Validation / meaning |
| --- | --- | --- | --- |
| `amount` | integer | Yes | KES amount requested, greater than 0 and no more than `250000`. The amount plus fee must also not exceed `250000`. |
| `currency` | string | Yes | Must be `KES`. |
| `method` | string | Yes | Must be `mpesa`. |
| `collectionMode` | string | No | `stk_push` (default) sends an STK prompt; `payment_link` creates a one-time hosted checkout and invoice. |
| `phoneNumber` | string | Conditional | Required for `stk_push`; omit it for `payment_link` because the customer enters it on the hosted page. |
| `reference` | string | No | 1–12 characters; letters, digits, `_`, and `-` only. Sellapay uppercases it. A reference is generated if omitted. |
| `description` | string | No | 1–240 characters. The description sent to the M-Pesa prompt is limited to 20 characters. |
| `expiresAt` | string | No | ISO-8601 UTC timestamp ending in `Z` for an optional hosted-link expiry. Allowed only with `collectionMode: "payment_link"` and must be in the future. |

For `stk_push`, the configured fee is added to `amount`; the response returns
both `fee` and `totalAmount`, and the customer is prompted for the total. The
configured fee rate is controlled by Sellapay and is not supplied in the
request. For `payment_link`, the hosted page calculates and displays the fee
when the customer starts checkout.

### Example request

```bash
curl --request POST \
  --url https://app.sellapay.co.ke/v1/payments \
  --header "Authorization: Bearer $SELLAPAY_API_KEY" \
  --header "Idempotency-Key: order_123_payment_1" \
  --header "Content-Type: application/json" \
  --data '{
    "amount": 1000,
    "currency": "KES",
    "method": "mpesa",
    "phoneNumber": "0712345678",
    "reference": "ORDER-123",
    "description": "Order 123"
  }'
```

### Accepted response

The endpoint returns `202 Accepted` when the request is accepted for
processing. The final payment status may arrive later, so `pending` is not
proof of payment.

```http
HTTP/1.1 202 Accepted
Content-Type: application/json
```

```json
{
  "payment": {
    "id": "2e8ef9b6-1354-4c8f-a476-d84eb5cf2d53",
    "status": "pending",
    "amount": 1000,
    "fee": 5,
    "totalAmount": 1005,
    "reference": "ORDER-123"
  },
  "message": "Approve the M-Pesa prompt on the customer's phone"
}
```

The amounts above are examples; actual fees are configured by Sellapay.
Possible payment statuses are `pending`, `succeeded`, `failed`, and `unknown`.
If the request outcome cannot be confirmed immediately, the endpoint can
return `202` with status `unknown`. Do not create a replacement request with a
new idempotency key while that payment is being reconciled.

Example:

```json
{
  "payment": {
    "id": "2e8ef9b6-1354-4c8f-a476-d84eb5cf2d53",
    "status": "unknown",
    "amount": 1000,
    "fee": 5,
    "totalAmount": 1005,
    "reference": "ORDER-123"
  },
  "message": "The payment result is being reconciled; do not retry this request"
}
```

The payment record is retained. Use the same idempotency key for any safe
request retry and wait for the corresponding webhook or dashboard status.

### Create a hosted one-time payment link

Set `collectionMode` to `payment_link` and omit `phoneNumber`. Sellapay creates
a fixed-amount one-time invoice and returns a hosted checkout URL. The customer
opens that URL and enters their M-Pesa phone number and email on the secure
Sellapay checkout page. The checkout link is an opaque, unguessable token; treat
it as a bearer link and share it only with the intended customer.

```bash
curl --request POST \
  --url https://app.sellapay.co.ke/v1/payments \
  --header "Authorization: Bearer $SELLAPAY_API_KEY" \
  --header "Idempotency-Key: order_123_checkout" \
  --header "Content-Type: application/json" \
  --data '{
    "amount": 1000,
    "currency": "KES",
    "method": "mpesa",
    "collectionMode": "payment_link",
    "reference": "ORDER-123",
    "description": "Order 123"
  }'
```

The API responds with `201 Created`. The link is valid until it is paid,
disabled, or reaches its optional `expiresAt`. Partial payments and repeated
payments are disabled for API-created links. The checkout page shows the
configured fee and total to the customer; those values can change before the
customer pays, so this response returns the requested amount rather than a fee
quote.

```json
{
  "checkout": {
    "id": "c0f559c8-65e6-4ca7-9e83-752fe385a763",
    "status": "awaiting_payment",
    "amount": 1000,
    "currency": "KES",
    "reference": "ORDER-123",
    "invoiceNumber": "INV-3C2A1B2C-4D5E-6F70-8123-456789ABCDEF",
    "url": "https://app.sellapay.co.ke/pay/4d7b6fcdd8c8946bde9fd51bb30a7acd5f8ee9a3e98762a3d8e6eac344b22f63",
    "expiresAt": null
  },
  "message": "Share this secure payment link with your customer"
}
```

The `checkout.id` identifies the hosted link, not a payment transaction. The
link request itself does not emit a payment webhook. After the customer starts
checkout, Sellapay creates a transaction and emits `payment.pending` followed
by the final `payment.succeeded`, `payment.failed`, or `payment.unknown` event.
The final webhook's `data.id` is the transaction ID; use the shared `reference`
to reconcile it with your order. Configure `PUBLIC_APP_URL` to the public
HTTPS origin of the application so the API can return an absolute checkout URL.

Retry a link request with the same `Idempotency-Key` and identical request
details to receive the same checkout URL. Reusing the key with different
details, or reusing a hosted-link key for an STK request, returns `409 Conflict`.

## Business wallet endpoints

The following endpoints use the Bearer API key to identify the business
wallet. Clients cannot supply a different `businessId`. Payment, payout, and
transfer write requests require a unique `Idempotency-Key` between 8 and 128
characters; reuse the same key and request details when safely retrying.

### Authorize and read the balance

`GET /v1/authorize` validates the API key without issuing a new token:

```bash
curl --request GET \
  --url https://app.sellapay.co.ke/v1/authorize \
  --header "Authorization: Bearer $SELLAPAY_API_KEY"
```

```json
{
  "authorized": true,
  "businessId": "7eb598b5-31a4-4c7f-9f4f-2be1b9c9b002",
  "environment": "live"
}
```

`GET /v1/balance` returns the wallet's available and reserved balances:

```json
{
  "account": "SP123456",
  "balance": {
    "available": 5000,
    "reserved": 0,
    "currency": "KES"
  }
}
```

### Mobile payout

`POST /v1/payouts/mobile` sends a B2C payout to a Kenyan mobile number. It
requires an active business, M-Pesa enabled for the business, verified KYC,
and sufficient available wallet funds. The amount must be a whole KES value
of at least 10; amount plus fee cannot exceed KES 250,000.

```http
POST /v1/payouts/mobile
Authorization: Bearer <business-api-key>
Idempotency-Key: refund_123
Content-Type: application/json
```

```json
{
  "amount": 1000,
  "phoneNumber": "0712345678",
  "reference": "ORDER-123",
  "note": "Refund"
}
```

`reference` is optional and limited to 12 letters, numbers, underscores, or
hyphens. `note` is optional and limited to 120 characters. An accepted payout
returns `202 Accepted`; funds plus fee remain reserved until M-Pesa confirms
the result:

```json
{
  "transaction": {
    "id": "2e8ef9b6-1354-4c8f-a476-d84eb5cf2d53",
    "type": "mobile_payout",
    "status": "pending",
    "amount": 1000,
    "fee": 5,
    "totalDebit": 1005,
    "phoneNumber": "254712345678",
    "destinationAccount": null,
    "reference": "ORDER-123",
    "createdAt": "2026-12-07T10:00:00.000Z"
  },
  "message": "Payout submitted; the wallet amount is reserved until M-Pesa confirms the result"
}
```

### Paybill or Till payout

`POST /v1/payouts/b2b` sends a B2B payment to a Paybill or Till. It requires
verified business KYC and available wallet funds. `receiverType` defaults to
`paybill`; `receiverShortcode` must contain 5–10 digits. For Paybill,
`accountReference` is optional and limited to 12 characters. For Till it is
optional. `note` is optional and limited to 120 characters.

```http
POST /v1/payouts/b2b
Authorization: Bearer <business-api-key>
Idempotency-Key: invoice_100
Content-Type: application/json
```

```json
{
  "amount": 1000,
  "receiverType": "paybill",
  "receiverShortcode": "123456",
  "accountReference": "INV-100",
  "note": "Invoice payment"
}
```

The amount plus fee cannot exceed KES 250,000. The response is
`202 Accepted`; the wallet amount plus fee remains reserved while awaiting
M-Pesa's result. A definitive insufficient Working Account response remains
pending and is retried automatically every 10 minutes. An ambiguous `unknown`
result is not retried automatically and must be reconciled before any manual
retry. Automatic retries run in the Sellapay server process, so that service
must remain online.

### Sellapay wallet transfer

`POST /v1/transfers/internal` transfers funds immediately to another
Sellapay wallet. `destinationAccount` must be a Sellapay account number
(6–20 characters); `note` is optional and limited to 120 characters.

```http
POST /v1/transfers/internal
Authorization: Bearer <business-api-key>
Idempotency-Key: transfer_123
Content-Type: application/json
```

```json
{
  "amount": 1000,
  "destinationAccount": "SP987654",
  "note": "Invoice payment"
}
```

The transfer settles immediately. The sender is debited the amount plus fee;
the recipient receives the amount. A new transfer returns `201 Created`;
replaying the same idempotency key and request returns the existing transfer.
The response contains a `transaction` object with `type: "internal_transfer"`
and `status: "succeeded"`.

### List and inspect transactions

`GET /v1/transactions` lists transactions sent from or received by the
authenticated business wallet. Supported query parameters:

| Parameter | Default | Description |
| --- | --- | --- |
| `page` | `1` | 1-based page number |
| `pageSize` | `50` | Results per page; maximum `100` |
| `status` | — | `pending`, `unknown`, `succeeded`, or `failed` |
| `fromDate` | — | Inclusive start date in `YYYY-MM-DD` format |
| `toDate` | — | Inclusive end date in `YYYY-MM-DD` format |

```json
{
  "transactions": [
    {
      "id": "2e8ef9b6-1354-4c8f-a476-d84eb5cf2d53",
      "type": "b2b_paybill",
      "status": "succeeded",
      "amount": 1000,
      "fee": 5,
      "totalDebit": 1005,
      "phoneNumber": null,
      "destinationAccount": "paybill:123456:INV-100",
      "reference": "INV-100",
      "createdAt": "2026-12-07T10:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 50,
    "total": 1,
    "hasMore": false
  }
}
```

`GET /v1/transactions/{transactionId}` and
`GET /v1/transactions/{transactionId}/status` both return
`{ "transaction": { ... } }` with the transaction fields shown above. The
transaction ID must be a UUID belonging to the authenticated business as
sender or recipient.

### Configure the business webhook

`GET /v1/webhook` returns the configured URL and the signing secret for the
authenticated business. `PUT /v1/webhook` sets an HTTPS URL that resolves to
public IP addresses only:

```http
PUT /v1/webhook
Authorization: Bearer <business-api-key>
Content-Type: application/json
```

```json
{ "webhookUrl": "https://merchant.example/webhooks/sellapay" }
```

Send `{ "webhookUrl": "" }` or `{ "webhookUrl": null }` to clear the URL.
Both methods return:

```json
{
  "webhookUrl": "https://merchant.example/webhooks/sellapay",
  "signingSecret": "<business webhook signing secret>"
}
```

Treat `signingSecret` as a server-side secret; never expose it to browsers,
customers, or logs. See [Callbacks and webhooks](./webhooks.md) for signature
verification and event handling.

### API errors

Errors are JSON objects with an `error` message. Exact messages can vary by
route; provider response details and server configuration values are not
returned to API clients.

| HTTP status | Meaning | Typical cause |
| --- | --- | --- |
| `400 Bad Request` | Invalid request | Missing or invalid field, unsupported currency or method, invalid phone number, invalid expiry, or invalid idempotency key |
| `401 Unauthorized` | API key rejected | Missing, malformed, revoked, or incorrect secret |
| `403 Forbidden` | Key or business cannot make this request | Inactive business, environment mismatch, M-Pesa disabled for a M-Pesa operation, or KYC requirement not met |
| `404 Not Found` | Requested resource was not found | Transaction, wallet, or transfer destination is not available to the business |
| `409 Conflict` | Request conflicts with current state | Idempotency key reused for different details or insufficient available wallet funds |
| `502 Bad Gateway` | Provider request could not be completed | Client-safe rejection; provider response details are not returned |
| `503 Service Unavailable` | Payment service is unavailable | Client-safe configuration error; server configuration details are not returned |
| `500 Internal Server Error` | Unexpected server error | Retry safely with the same idempotency key and contact support if it persists |

Example:

```json
{
  "error": "A valid API key is required"
}
```

Provider rejections and server configuration failures use sanitized responses,
for example:

```json
{
  "error": "The payment request could not be completed. Please try again later."
}
```

```json
{
  "error": "Payment service is temporarily unavailable. Please try again later."
}
```

For example, reusing an idempotency key for different payment details returns
HTTP `409 Conflict`:

```http
HTTP/1.1 409 Conflict
Content-Type: application/json
```

```json
{
  "error": "Idempotency key was already used for a different payment"
}
```

## Callbacks and webhooks

M-Pesa sends provider callbacks to Sellapay. Your integration receives separate
outbound Sellapay webhooks; do not send or host provider callback payloads.
Direct STK collections emit `deposit.*`; hosted checkout and B2B payments emit
`payment.*`; mobile payouts emit `withdrawal.*`; and internal wallet transfers
emit `transfer.succeeded`.

See the dedicated [Webhooks and Provider Callbacks guide](./webhooks.md) for the
provider callback responsibilities, normalized event catalog, payload
examples, HMAC signature verification, deduplication, and delivery retries.

## Current limitations

- M-Pesa is the supported provider for the documented public collection and
  payout operations. Other payment providers are not part of this API
  contract.
- `POST /v1/payouts/b2b` supports Paybill and Till. A generic bank-account or
  SWIFT transfer is not available; use a bank Paybill when the bank supports
  it.
- `202 Accepted` means a payment or payout was accepted for processing, not
  that it succeeded. Verify final status through signed webhooks or the
  transaction query endpoints.
