# API Key Authentication

Sellapay's current public API authenticates every request with a business
secret API key sent directly as a Bearer token. There is no JWT token
exchange, `/authorize` endpoint, or refresh token.

## Get a key

1. Sign in to the Sellapay business dashboard.
2. Open **Integrations → API credentials**.
3. Choose the **Sandbox** or **Live** environment.
4. Copy the secret when it is generated and store it in your server's secret
   manager.

Keys use these prefixes:

| Environment | Prefix |
| --- | --- |
| Sandbox | `sk_test_` |
| Live | `sk_live_` |

The key secret is shown only at creation or regeneration. The dashboard can
show the key prefix later, but it cannot reveal the secret. Regenerate the
secret if it is lost or exposed and update your server configuration.

## Send authenticated requests

```http
Authorization: Bearer sk_live_<your-secret-key>
```

Example:

```bash
curl --request POST \
  --url https://app.sellapay.co.ke/v1/payments \
  --header "Authorization: Bearer $SELLAPAY_API_KEY" \
  --header "Idempotency-Key: order_123_payment_1" \
  --header "Content-Type: application/json" \
  --data '{"amount":1000,"currency":"KES","method":"mpesa","phoneNumber":"0712345678"}'
```

The key is bound to a business and environment. The backend must be configured
for the matching M-Pesa environment. A mismatched environment, inactive
business, disabled M-Pesa payment method, missing key, or invalid key is
rejected.

## Protect credentials

- Keep the full secret in a backend-only secret store or environment variable.
- Never send it to a browser, mobile client, or end customer.
- Do not commit it, place it in a URL, or write it to logs.
- Use separate keys for sandbox and live.
- Rotate a key immediately if it may have been exposed; old credentials stop
  authenticating after rotation.

For webhook authenticity, use the separate webhook signing secret shown in
**Integrations → Webhooks**. API keys and webhook signing secrets serve
different purposes. See [webhook verification](../webhooks.md).
