# Troubleshooting

## API request errors

### `400 Bad Request`

Check that the JSON body contains all required fields:

```json
{
  "amount": 1000,
  "currency": "KES",
  "method": "mpesa",
  "phoneNumber": "0712345678"
}
```

`amount` must be a positive integer, `currency` must be `KES`, `method` must
be `mpesa`, and `phoneNumber` must be a valid Kenyan mobile number. Include an
`Idempotency-Key` header between 8 and 128 characters. Remove fields not
documented in the [API reference](./api-reference.md).

### `401 Unauthorized`

- Send the full secret key as `Authorization: Bearer <secret>`.
- Do not use the key prefix alone.
- Confirm the key has not been revoked or rotated.
- Do not call `/authorize`; the current API does not issue JWTs.

### `403 Forbidden`

The key is valid but cannot be used for this request. Check that the business
is active, M-Pesa payments are enabled, and the key environment matches the
M-Pesa environment configured for your account. Sandbox and live keys are not
interchangeable.

### `409 Conflict`

An idempotency key was already associated with another payment. Create a
unique key for each new payment. When retrying the same payment after a
timeout, reuse the original key rather than generating a new one.

### `502 Bad Gateway`

M-Pesa rejected the submission. Read the returned `error`, inspect the payment
in the dashboard, and avoid blindly submitting another payment. A new
idempotency key represents a new payment request.

### `503 Service Unavailable`

Sellapay's M-Pesa configuration is unavailable. Retry later using the same
idempotency key. If the error persists, contact Sellapay support.

## The API returns `202 Accepted`

`202` means the request was accepted for processing; it does not mean that the
customer paid. Ask the customer to approve the STK prompt. Use the signed
`deposit.succeeded`, `deposit.failed`, or `deposit.unknown` webhook to update
your order.

If the response has status `unknown`, do not create a replacement request with
a new key while the original is being reconciled.

## No M-Pesa prompt appears

- Check that the phone number is a valid Kenyan number.
- Confirm M-Pesa is enabled for the business and the key matches the active
  environment.
- Confirm the response was `202` and inspect its `payment.status`.
- Check the device/network and ask the customer to retry only after confirming
  the original request's status.
- Do not expose the API key in browser code to test the request.

## Webhook issues

See the [Webhooks and Provider Callbacks guide](./webhooks.md) for the full
delivery lifecycle and verification example.

### Signature verification fails

- Capture the exact raw request body before any JSON parsing or re-serialization.
- Sign the value `timestamp + "." + raw_body` using the webhook signing secret.
- Compare against `X-Webhook-Signature`, including the `sha256=` prefix.
- Make sure you are using the webhook signing secret, not the API key.
- Update the secret if it was rotated in the dashboard.

### The same event arrives more than once

Deliveries are retried when the endpoint times out or returns a non-`2xx`
status. Persist `X-Webhook-Delivery` and make event processing idempotent.
Return a `2xx` response after safely accepting the event.

### Webhooks are not reaching my endpoint

- Use a publicly reachable HTTPS URL with a valid certificate.
- Localhost, private IPs, and internal hostnames are rejected.
- Confirm the endpoint returns `2xx` within a reasonable time.
- Review webhook delivery logs under **Integrations → Webhooks**.

## Safe retry rule

When the outcome of a network request is unclear, retry the same logical
payment with the same `Idempotency-Key`. Never log the full API key,
authorization header, or webhook secret.
