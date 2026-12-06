# Webhooks and M-Pesa Callbacks

This guide explains how payment results reach your application, how to verify
Sellapay signatures, and how to handle retries safely.

## Two different messages

| Message | Direction | Who handles it? | Purpose |
| --- | --- | --- | --- |
| M-Pesa callback | M-Pesa → Sellapay | Sellapay | Reports the result of an STK request or another M-Pesa operation |
| Sellapay webhook | Sellapay → your server | Your application | Notifies your system about a payment or wallet event |

You configure only the Sellapay webhook URL. Sellapay configures and operates
the provider callback endpoints; do not send M-Pesa callback payloads to
Sellapay yourself or use a Sellapay provider callback URL as your webhook URL.

The `202 Accepted` response from `POST /v1/payments`, the response Sellapay
returns to M-Pesa, and the response your webhook receiver returns are three
separate HTTP exchanges.

## Payment lifecycle

For an API M-Pesa collection, the typical flow is:

1. Your backend sends `POST /v1/payments` with an API key and an
   `Idempotency-Key`.
2. Sellapay validates the request, calculates the configured fee, records the
   pending transaction, and requests an M-Pesa STK Push.
3. Sellapay returns `202 Accepted`. The customer must approve or decline the
   prompt on their phone.
4. M-Pesa sends its callback to Sellapay. Your application does not receive
   this provider callback.
5. Sellapay matches the callback to the transaction and queues a business
   webhook with the resulting status.
6. Sellapay posts the signed webhook to the URL configured for your business.

`202` means the request was accepted for processing, not that it was paid. Use
a verified `deposit.succeeded` event as the confirmation to fulfill an order.
The webhook can arrive before the API response, and deliveries are not
guaranteed to arrive in event-creation order. Persist events and make state
updates idempotent; do not let an older `pending` event overwrite a final
status.

## M-Pesa provider callbacks

M-Pesa sends STK results to Sellapay using a provider payload similar to this
illustrative example:

```json
{
  "Body": {
    "stkCallback": {
      "MerchantRequestID": "merchant-request-id",
      "CheckoutRequestID": "checkout-request-id",
      "ResultCode": 0,
      "ResultDesc": "The service request is processed successfully.",
      "CallbackMetadata": {
        "Item": [
          { "Name": "Amount", "Value": 1005 },
          { "Name": "MpesaReceiptNumber", "Value": "QAB123" },
          { "Name": "PhoneNumber", "Value": 254712345678 }
        ]
      }
    }
  }
}
```

Sellapay uses the checkout reference and callback result to update its
transaction. A zero result code with a valid received amount matching the
requested total can confirm a payment. A non-zero result code marks the
payment failed. A zero result code with a missing or mismatched amount leaves
the payment `unknown` for reconciliation instead of treating it as paid. A
malformed or unmatched callback is not acknowledged as completed.

For a callback that Sellapay can process, its provider response is:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "ResultCode": 0,
  "ResultDesc": "Accepted"
}
```

If Sellapay cannot yet match or process a callback, it returns a retryable
response such as HTTP `503`:

```json
{
  "ResultCode": 1,
  "ResultDesc": "Transaction is not yet available for confirmation"
}
```

These are provider-facing responses from Sellapay to M-Pesa. Your webhook
receiver should not return this M-Pesa response format; it should return any
HTTP `2xx` response after safely accepting a Sellapay webhook.

Sellapay's C2B validation/confirmation and B2C/B2B result callbacks are also
provider-to-Sellapay flows. They are managed by Sellapay and are not endpoints
in the public business API described in the [API reference](./api-reference.md).

## Configure your Sellapay webhook

1. In the business dashboard, open **Integrations → Webhooks**.
2. Enter your receiver's public HTTPS URL and save it.
3. Copy the signing secret returned by the dashboard and store it as a
   server-side secret.
4. Send a sandbox payment and confirm that the receiver verifies and records
   the delivery.
5. Review **Webhook delivery logs** in the dashboard if a delivery fails.

Webhook settings are managed by the business owner. The URL must use HTTPS,
resolve to public IP addresses only, and must not point to localhost, a
private/internal host, or a redirect. Sellapay does not follow redirects when
delivering events. Your receiver should return a `2xx` response within 10
seconds.

The signing secret is separate from the API key. Regenerating it changes the
secret used for subsequent delivery attempts; update your receiver
configuration immediately. Keep the old secret available briefly if you need
to allow for an already-in-flight delivery signed before rotation.

## Event names

The API endpoint `POST /v1/payments` creates M-Pesa wallet collections and
therefore emits `deposit.*` events. Other events can be sent for other Sellapay
business features:

| Event | Meaning |
| --- | --- |
| `deposit.pending` | An M-Pesa deposit request was submitted |
| `deposit.succeeded` | An M-Pesa deposit was confirmed |
| `deposit.failed` | An M-Pesa deposit failed |
| `deposit.unknown` | The deposit result is not yet known |
| `payment.pending` | An invoice, business payment, or other payment is pending |
| `payment.succeeded` | A payment completed successfully |
| `payment.failed` | A payment failed |
| `payment.unknown` | The payment result is not yet known |
| `withdrawal.pending` | A mobile withdrawal is pending |
| `withdrawal.succeeded` | A mobile withdrawal succeeded |
| `withdrawal.failed` | A mobile withdrawal failed |
| `withdrawal.unknown` | The withdrawal result is not yet known |
| `transfer.succeeded` | An internal Sellapay wallet transfer succeeded |

Event data is transaction-specific. Fields may be absent or `null` when they
do not apply. Do not rely on the raw transaction `type` value for user-facing
display text; use the `event`, `status`, and documented data fields.

## Webhook request format

Sellapay sends an HTTP `POST` with `Content-Type: application/json`. The
envelope is:

```json
{
  "id": "delivery-id",
  "event": "deposit.pending",
  "data": {
    "id": "sellapay-transaction-id",
    "type": "stk_deposit",
    "status": "pending",
    "amount": 1000,
    "fee": 5,
    "totalDebit": 0,
    "grossAmount": 1005,
    "phoneNumber": "254712345678",
    "destinationAccount": null,
    "reference": "ORDER-123",
    "createdAt": "2026-12-06T09:00:00.000Z",
    "paymentMethod": "mpesa"
  }
}
```

The top-level `id` is the webhook delivery ID and matches the
`X-Webhook-Delivery` header. `data.id` is the Sellapay transaction ID. For STK
callbacks, the final result event has callback fields, for example:

```json
{
  "id": "delivery-id",
  "event": "deposit.succeeded",
  "data": {
    "id": "sellapay-transaction-id",
    "type": "stk_deposit",
    "status": "succeeded",
    "amount": 1000,
    "fee": 5,
    "totalDebit": 0,
    "grossAmount": 1005,
    "providerTransactionId": "QAB123",
    "paymentMethod": "mpesa",
    "providerResultCode": "0",
    "failureReason": null,
    "createdAt": "2026-12-06T09:00:00.000Z"
  }
}
```

`providerResultCode` is sent as a string when it is present. For failed STK
callbacks, `status` is `failed` and `failureReason` contains the provider
description when available. For a submission whose outcome is uncertain,
`deposit.unknown` may include the phone number and reference but not a provider
receipt or result code.

## Headers and signature

Sellapay includes these headers:

| Header | Example | Meaning |
| --- | --- | --- |
| `Content-Type` | `application/json` | JSON request body |
| `X-Webhook-Event` | `deposit.succeeded` | Event name; should match body `event` |
| `X-Webhook-Delivery` | UUID | Unique delivery ID; use for deduplication |
| `X-Webhook-Timestamp` | `<unix-seconds>` | Unix time in seconds when this attempt was signed |
| `X-Webhook-Signature` | `sha256=<hex>` | HMAC-SHA256 signature |

`X-Webhook-Signature` applies to Sellapay's outbound webhook. It is not a
signature header your application needs to add to M-Pesa's provider callback.

The signed message is the timestamp, a period, and the **exact raw request
body**:

```text
message = X-Webhook-Timestamp + "." + raw_request_body
expected_signature = "sha256=" + hex(HMAC_SHA256(signing_secret, message))
```

The request body must be captured before a JSON middleware parses it. Parsing
and serializing the object again changes the bytes and invalidates the
signature. Use constant-time signature comparison and reject timestamps
outside a short tolerance (for example, five minutes) to reduce replay risk.

### Node.js / Express verification example

This example uses `express.raw()` so the original request bytes are available:

```javascript
import express from "express";
import { createHmac, timingSafeEqual } from "node:crypto";

const app = express();
const webhookSecret = process.env.SELLAPAY_WEBHOOK_SECRET;

if (!webhookSecret) {
  throw new Error("SELLAPAY_WEBHOOK_SECRET is required");
}

function isValidSignature(rawBody, timestamp, receivedSignature) {
  if (!/^\d+$/.test(timestamp)) return false;
  const ageSeconds = Math.abs(Date.now() / 1000 - Number(timestamp));
  if (ageSeconds > 300) return false;

  const expected = `sha256=${createHmac("sha256", webhookSecret)
    .update(`${timestamp}.${rawBody}`)
    .digest("hex")}`;
  const expectedBytes = Buffer.from(expected, "utf8");
  const receivedBytes = Buffer.from(receivedSignature, "utf8");
  return expectedBytes.length === receivedBytes.length &&
    timingSafeEqual(expectedBytes, receivedBytes);
}

app.post(
  "/webhooks/sellapay",
  express.raw({ type: "application/json" }),
  async (req, res) => {
    const rawBody = req.body.toString("utf8");
    const timestamp = req.get("X-Webhook-Timestamp") ?? "";
    const signature = req.get("X-Webhook-Signature") ?? "";
    const deliveryId = req.get("X-Webhook-Delivery");

    if (!isValidSignature(rawBody, timestamp, signature)) {
      return res.status(401).json({ error: "Invalid webhook signature" });
    }

    let event;
    try {
      event = JSON.parse(rawBody);
    } catch {
      return res.status(400).json({ error: "Invalid JSON" });
    }

    if (!deliveryId || deliveryId !== event.id) {
      return res.status(400).json({ error: "Invalid webhook delivery ID" });
    }

    try {
      // Implement this with durable storage and make it atomic:
      // record deliveryId once, then apply event side effects once.
      await recordAndProcessDeliveryOnce(deliveryId, event);
      return res.status(200).json({ received: true });
    } catch (error) {
      console.error("Webhook processing failed", error);
      return res.status(500).json({ error: "Temporary processing failure" });
    }
  },
);
```

`recordAndProcessDeliveryOnce` is application-specific. Back it with a
database uniqueness constraint on the delivery ID; an in-memory set is not
sufficient for a multi-instance production service. Return `2xx` for an
already processed delivery so Sellapay does not retry it.

## Delivery and retries

- Any HTTP `2xx` response marks a delivery successful.
- Non-`2xx` responses, redirects, network errors, and timeouts are considered
  failed attempts.
- Each attempt has a 10-second timeout. Redirects are not followed.
- Failed attempts are retried with exponential backoff: approximately 30,
  60, 120, 240, 480, 960, and 1,920 seconds, then up to one hour between
  attempts. The current dispatcher has no maximum-attempt count.
- A retry uses the same delivery ID but a new timestamp and signature.
- Webhook delivery logs record attempts and receiver responses; inspect them
  under **Integrations → Webhooks**.

Return a `2xx` only after the event has been safely persisted. If downstream
work may take longer than the request timeout, persist the event and process
it asynchronously.

## Safe handling checklist

- Verify the signature before trusting the JSON body.
- Validate the timestamp and event envelope.
- Deduplicate by `X-Webhook-Delivery` (or the matching top-level `id`).
- Treat event delivery as at-least-once and do not assume ordering.
- Correlate with `data.id`; keep your own order/reference mapping.
- Only fulfill an order after a verified success event.
- Never log the full signature, API key, or webhook secret.
- Return `2xx` for already processed deliveries; return non-`2xx` only when
  you need Sellapay to retry.
