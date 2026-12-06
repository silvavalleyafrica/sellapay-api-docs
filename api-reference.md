# Sellapay API v1 Reference

This document describes the current server-to-server integration API hosted at
`https://app.sellapay.co.ke`. Sellapay supports collections through the
payment methods enabled for each business and integration channel. This
version of the public API currently exposes M-Pesa collections only; older
documentation for JWT authorization, balance queries, and payout endpoints
is obsolete.

## Base URL

```text
https://app.sellapay.co.ke/v1
```

All examples use the same base URL. The API key must match the payment
environment configured for the account.

The current endpoint accepts `method: "mpesa"`. Other methods, such as Airtel
Money or card, may be available through Sellapay products when enabled, but
they are not accepted by this endpoint unless added to this API contract.

## Authentication

Send the business secret key directly as a Bearer token:

```http
Authorization: Bearer sk_live_<secret>
```

There is no `/authorize` exchange and no access token to obtain or refresh.
Keys are created in the business dashboard under **Integrations → API
credentials**. Sandbox secrets start with `sk_test_`; live secrets start with
`sk_live_`. The secret suffix is 48 hexadecimal characters.

Keys are displayed only when created or regenerated. Keep them on your server,
and regenerate a key immediately if it may have been exposed. Using a key for
the wrong environment, an inactive business, or a business without M-Pesa
enabled is rejected.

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

### Error responses

Errors are JSON objects with an `error` message.

| HTTP status | Meaning | Typical cause |
| --- | --- | --- |
| `400 Bad Request` | Invalid request | Missing/invalid field, unsupported currency or method, invalid Kenyan phone number, invalid expiry, or invalid idempotency key |
| `401 Unauthorized` | API key rejected | Missing, malformed, revoked, or incorrect secret |
| `403 Forbidden` | Key or business cannot make this request | Inactive business, M-Pesa disabled, or key environment does not match the configured M-Pesa environment |
| `404 Not Found` | Business payment wallet unavailable | The business wallet could not be found |
| `409 Conflict` | Idempotency conflict | Key was reused for a different payment |
| `502 Bad Gateway` | Payment request could not be completed | A generic client-safe error; provider response details are not returned |
| `503 Service Unavailable` | Payment service is unavailable | A generic client-safe error; server configuration details are not returned |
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
`collectionMode: "stk_push"` emits `deposit.*` webhooks. A hosted checkout
emits `payment.*` webhooks after the customer starts paying. Other enabled
business flows can also emit `payment.*`, `withdrawal.*`, and
`transfer.succeeded` events.

See the dedicated [Webhooks and Provider Callbacks guide](./webhooks.md) for the
provider callback responsibilities, normalized event catalog, payload
examples, HMAC signature verification, deduplication, and delivery retries.

## Current limitations

- `POST /v1/payments` is the only public v1 operation currently documented.
- This endpoint accepts M-Pesa collections using STK Push or hosted checkout;
  it does not initiate payouts.
- There is no public v1 balance or payment-status polling endpoint. Track final
  outcomes through verified webhooks and the Sellapay dashboard.
- A `202` response means accepted for processing, not paid.
