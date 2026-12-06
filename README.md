# Sellapay API

**API version:** `v1`

**Base URL:** `https://app.sellapay.co.ke/v1`

Sellapay's server-to-server API currently lets an active business start an
online collection through the payment methods enabled for that business.
Sellapay supports a multi-method collections experience; availability varies
by business and integration channel. This guide documents the current v1
endpoint, which accepts M-Pesa STK Push payments.

## Current API scope

The current public API has one endpoint:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/payments` | Start an M-Pesa STK Push payment |

Other payment methods, such as Airtel Money or card, may be available through
Sellapay products as they are enabled for a business. They are not accepted by
this `/payments` endpoint unless they are explicitly added to its API contract.

This API does not currently provide balance, mobile-payout, B2B, or Sellapay
wallet-transfer endpoints. The legacy `/authorize`, JWT, `/getBalance`, and
`/requestStkPush` examples found in older integrations do not describe the
current API.

## Quick start

### 1. Create an API key

Sign in to the Sellapay business dashboard and open **Integrations → API
credentials**. Use the key for the environment configured for your account:

- **Sandbox:** `sk_test_...`
- **Live:** `sk_live_...`

Copy and store the secret when it is generated. It is shown only once; if it is
lost, regenerate it in the dashboard. Never put a secret key in browser code,
mobile apps, source control, or client-visible environment variables.

### 2. Make a payment request

Call the API from your server. Generate one idempotency key for each logical
payment and reuse that same key when retrying that request.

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

An accepted request returns `202 Accepted`:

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

The fee in this example is illustrative; the configured Sellapay fee can
change. The STK prompt total is `amount + fee`. Ask the customer to approve the
prompt, then use the webhook to learn whether the collection succeeded. See
the [API reference](./api-reference.md) for request validation, responses,
signatures, and retries.

### 3. Receive payment events

Configure an HTTPS webhook endpoint in **Integrations → Webhooks**. Verify the
`X-Webhook-Signature` using the signing secret shown in the dashboard, process
the event idempotently, and return a `2xx` response. Sellapay sends
`deposit.pending` and a final `deposit.succeeded`, `deposit.failed`, or
`deposit.unknown` event as the collection result becomes available. Do not rely
on delivery order: provider callbacks go to Sellapay, while your server
receives the separate Sellapay webhook.

See the [webhook and callback guide](./webhooks.md) for payloads, signature
verification, acknowledgements, and retry behavior.

## Integration guides

- [API reference](./api-reference.md) — complete endpoint and webhook contract
- [Webhooks and callbacks](./webhooks.md) — provider callbacks, payloads, signatures, and retries
- [Authentication](./setup/authentication-setup.md) — keys, environments, and
  secure storage
- [Setup guide](./setup/README.md) — start-to-finish checklist
- [Environment variables](./setup/environment-variables.md) — server config
- [JavaScript / Node.js](./examples/javascript/README.md)
- [Python](./examples/python/README.md)
- [PHP](./examples/php/README.md)
- [Ruby](./examples/ruby/README.md)
- [Troubleshooting](./TROUBLESHOOTING.md)

## Important security notes

- Make API calls only from a trusted backend over HTTPS.
- Treat the complete `sk_test_...` or `sk_live_...` value as a password.
- Never log API keys, webhook signing secrets, or authorization headers.
- Do not mark an order paid based only on the `202` response; wait for a
  verified `deposit.succeeded` webhook.
- Deduplicate webhook deliveries using `X-Webhook-Delivery`.
