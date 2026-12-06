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

## Endpoint: create an M-Pesa payment

```http
POST /v1/payments
```

Start an M-Pesa STK Push. The customer must approve the prompt on their phone.
Payment completion is asynchronous and is reported through webhooks.

### Headers

| Header | Required | Description |
| --- | --- | --- |
| `Authorization` | Yes | `Bearer` followed by the business secret API key |
| `Idempotency-Key` | Yes | Unique key for one logical payment; 8–128 characters |
| `Content-Type` | Yes | `application/json` |

Use the same idempotency key when retrying the same payment after a timeout or
network interruption. Use a new key for a new payment. Reusing a key returns
the original payment rather than starting another STK prompt; reusing it for a
different payment may return `409 Conflict`.

### JSON body

The body is strict: fields not listed here are rejected.

| Field | Type | Required | Validation / meaning |
| --- | --- | --- | --- |
| `amount` | integer | Yes | KES amount requested, greater than 0 and no more than `250000`. The amount plus fee must also not exceed `250000`. |
| `currency` | string | Yes | Must be `KES`. |
| `method` | string | Yes | Must be `mpesa`. |
| `phoneNumber` | string | Yes | Kenyan mobile number, e.g. `0712345678`, `254712345678`, or `+254712345678`. |
| `reference` | string | No | 1–12 characters; letters, digits, `_`, and `-` only. Sellapay uppercases it. A reference is generated if omitted. |
| `description` | string | No | 1–240 characters. The description sent to the M-Pesa prompt is limited to 20 characters. |

The configured fee is added to `amount`. The response returns both `fee` and
`totalAmount`; the customer is prompted for the total. The configured fee rate
is controlled by Sellapay and is not supplied in the request.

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

### Error responses

Errors are JSON objects with an `error` message.

| HTTP status | Meaning | Typical cause |
| --- | --- | --- |
| `400 Bad Request` | Invalid request | Missing/invalid field, unsupported currency or method, invalid Kenyan phone number, or invalid idempotency key |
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
`POST /v1/payments` emits `deposit.*` webhooks. Other enabled business flows
can emit `payment.*`, `withdrawal.*`, and `transfer.succeeded` events.

See the dedicated [Webhooks and Provider Callbacks guide](./webhooks.md) for the
provider callback responsibilities, normalized event catalog, payload
examples, HMAC signature verification, deduplication, and delivery retries.

## Current limitations

- `POST /v1/payments` is the only public v1 operation currently documented.
- This endpoint collects M-Pesa payments; it does not initiate payouts.
- There is no public v1 balance or payment-status polling endpoint. Track final
  outcomes through verified webhooks and the Sellapay dashboard.
- A `202` response means accepted for processing, not paid.
