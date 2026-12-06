# Integration Environment Variables

Keep Sellapay configuration on the server that makes the API request. These
are variables for your integration, not credentials to configure in a
browser.

```env
SELLAPAY_BASE_URL=https://app.sellapay.co.ke/v1
SELLAPAY_API_KEY=sk_live_replace_with_the_secret_from_the_dashboard
SELLAPAY_WEBHOOK_SECRET=replace_with_the_webhook_signing_secret
```

Store secrets in your hosting provider's secret manager in production. Add
`.env` files to `.gitignore`, and never log the API key or webhook secret.

## Environments

The public base URL is `https://app.sellapay.co.ke/v1`. Select the key for the
environment configured for your business:

- Sandbox key prefix: `sk_test_`
- Live key prefix: `sk_live_`

The key's environment must match the M-Pesa environment configured by
Sellapay. A wrong-environment key is rejected; do not try to switch
environments by adding a request parameter.

## Example application configuration

Node.js:

```javascript
const baseUrl =
  process.env.SELLAPAY_BASE_URL ?? "https://app.sellapay.co.ke/v1";
const apiKey = process.env.SELLAPAY_API_KEY;

if (!apiKey) {
  throw new Error("SELLAPAY_API_KEY must be configured on the server");
}
```

Use `SELLAPAY_WEBHOOK_SECRET` only in the server endpoint that verifies
Sellapay webhooks. Set `PUBLIC_APP_URL` to the application's public HTTPS
origin when your integration uses hosted payment links; Sellapay uses it to
build the absolute checkout URL. See [Webhooks and Provider Callbacks](../webhooks.md)
for the signing format and receiver example.
