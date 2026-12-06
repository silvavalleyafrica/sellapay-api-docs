# JavaScript / Node.js Example

Use the Sellapay API from a trusted backend, not from browser code. This
example uses Node.js 18+ and its built-in `fetch`.

## Configure

```env
SELLAPAY_BASE_URL=https://app.sellapay.co.ke/v1
SELLAPAY_API_KEY=sk_live_replace_with_the_secret_from_the_dashboard
```

Keep `.env` out of source control. Load it using your application's
environment-variable tooling.

## Create an M-Pesa payment

```javascript
const baseUrl =
  process.env.SELLAPAY_BASE_URL ?? "https://app.sellapay.co.ke/v1";
const apiKey = process.env.SELLAPAY_API_KEY;

if (!apiKey) {
  throw new Error("SELLAPAY_API_KEY is required");
}

export async function createMpesaPayment(order) {
  const response = await fetch(`${baseUrl}/payments`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${apiKey}`,
      "Idempotency-Key": `order_${order.id}_payment_1`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      amount: order.amountKes,
      currency: "KES",
      method: "mpesa",
      phoneNumber: order.phoneNumber,
      reference: order.reference,
      description: `Order ${order.reference}`,
    }),
    signal: AbortSignal.timeout(15_000),
  });

  const result = await response.json();
  if (!response.ok) {
    throw new Error(
      `Sellapay returned HTTP ${response.status}: ${result.error ?? "Request failed"}`,
    );
  }

  return result.payment;
}
```

Call the function from a server route or job. Keep the idempotency key stable
for retries of the same order payment; generate a different key for a new
payment attempt. A `202` response means the request was accepted, not that it
was paid.

## Handle the response

```javascript
const payment = await createMpesaPayment(order);

if (payment.status === "pending") {
  // Show the customer that they must approve the prompt on their phone.
} else if (payment.status === "unknown") {
  // Wait for reconciliation/webhook; do not retry with a new key.
}
```

Use the signed `deposit.succeeded` webhook to mark the order paid. Verify
webhook signatures against the raw request body before parsing JSON. See
[webhook verification and callback flow](../../webhooks.md).
