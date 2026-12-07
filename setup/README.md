# Integration Setup

Use this guide to connect a backend service to Sellapay's business API. The
public v1 API supports M-Pesa collections and payouts, Sellapay wallet
transfers, balance and transaction queries, and signed webhooks.

## Prerequisites

- An active Sellapay business account with M-Pesa payments enabled.
- Access to **Integrations → API credentials** in the business dashboard.
- A server-side application that can send HTTPS requests and receive HTTPS
  webhooks.
- A publicly reachable HTTPS URL if you want to receive webhook events.

## Setup steps

1. Choose **Sandbox** or **Live** in the dashboard and copy the generated
   secret key. Keep it on your server.
2. Set `SELLAPAY_API_KEY` and `SELLAPAY_BASE_URL` as server environment
   variables. See [environment variables](./environment-variables.md).
3. Send API requests to `https://app.sellapay.co.ke/v1`. Use a unique
   `Idempotency-Key` for every payment, payout, or transfer request. The
   [API reference](../api-reference.md) lists all supported endpoints.
4. Configure your webhook URL and copy its signing secret from
   **Integrations → Webhooks**.
5. Verify the webhook HMAC using the raw request body before updating an order
   as paid. M-Pesa's provider callback is handled by Sellapay; your server
   receives the separate Sellapay webhook.
6. Test duplicate requests, invalid keys, and duplicate/out-of-order webhook
   deliveries before enabling live payments.

## First request

```bash
curl --request POST \
  --url "${SELLAPAY_BASE_URL}/payments" \
  --header "Authorization: Bearer ${SELLAPAY_API_KEY}" \
  --header "Idempotency-Key: order_123_payment_1" \
  --header "Content-Type: application/json" \
  --data '{
    "amount": 1000,
    "currency": "KES",
    "method": "mpesa",
    "phoneNumber": "0712345678",
    "reference": "ORDER-123"
  }'
```

An accepted request returns HTTP `202`. The customer must approve the
M-Pesa prompt; use the signed webhook to confirm the final status.

## Language examples

- [JavaScript / Node.js](../examples/javascript/README.md)
- [Python](../examples/python/README.md)
- [PHP](../examples/php/README.md)
- [Ruby](../examples/ruby/README.md)

See the [API reference](../api-reference.md) for the full request schema,
error codes, idempotency behavior, webhook events, and signature verification.
See [Webhooks and Provider Callbacks](../webhooks.md) for the complete callback
lifecycle and receiver implementation example.
