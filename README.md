# Sellapay API

**API version:** `v1`

**Base URL:** `https://app.sellapay.co.ke/v1`

Sellapay's server-to-server API lets an active business use its Sellapay
wallet for M-Pesa collections and payouts, internal wallet transfers, balance
queries, transaction lookups, and signed webhooks. M-Pesa is the supported
external payment provider for public v1 collections and payouts.

## Current API scope

The current public API includes:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/authorize` | Validate a key and return its business/environment |
| `GET` | `/balance` | Read the authenticated business wallet balance |
| `POST` | `/payments` | Create an M-Pesa STK payment or hosted checkout |
| `POST` | `/payouts/mobile` | Send a B2C payout to a Kenyan phone number |
| `POST` | `/payouts/b2b` | Send a B2B payment to a Paybill or Till |
| `POST` | `/transfers/internal` | Transfer funds to another Sellapay wallet |
| `GET` | `/transactions` | List this business's sent and received transactions |
| `GET` | `/transactions/{transactionId}` | Read transaction details |
| `GET` | `/transactions/{transactionId}/status` | Read current transaction status |
| `GET`, `PUT` | `/webhook` | Read or configure the business webhook |

`GET /authorize` validates the Bearer key; it does not exchange the key for a
JWT or another access token. The legacy action-based PHP URL and
`X-API-KEY`/`X-API-SECRET` headers are not used by this API.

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
the [API reference](./api-reference.md) for all endpoints, request validation,
responses, signatures, and retries.

To let the customer open a Sellapay-hosted page instead, set
`"collectionMode": "payment_link"` and omit `phoneNumber`. The API creates a
one-time invoice and returns its secure checkout URL. Share that URL with the
customer; the payment result is delivered to your configured webhook after
they start and complete checkout. See the hosted-checkout example in the
[API reference](./api-reference.md).

### 3. Receive payment and wallet events

Configure an HTTPS webhook endpoint in **Integrations → Webhooks**. Verify the
`X-Webhook-Signature` using the signing secret shown in the dashboard, process
the event idempotently, and return a `2xx` response. Sellapay sends
`deposit.*` events for direct STK requests and `payment.*` events after a
customer starts a hosted checkout or B2B payment. Mobile payouts emit
`withdrawal.*` events, and internal transfers emit `transfer.succeeded`.
Wait for the matching success event before fulfilling the operation. Do not
rely on delivery order: provider callbacks go to Sellapay, while your server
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
- Do not mark an order paid based only on an API response; wait for a verified
  success webhook for the selected flow.
- Deduplicate webhook deliveries using `X-Webhook-Delivery`.
