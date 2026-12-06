# PHP Example

This example uses PHP's cURL extension. Call Sellapay from your backend and
store the API key in a server-side environment variable.

## Configure

```env
SELLAPAY_BASE_URL=https://app.sellapay.co.ke/v1
SELLAPAY_API_KEY=sk_live_replace_with_the_secret_from_the_dashboard
```

## Create an M-Pesa payment

```php
<?php

$baseUrl = getenv('SELLAPAY_BASE_URL') ?: 'https://app.sellapay.co.ke/v1';
$apiKey = getenv('SELLAPAY_API_KEY');

if (!$apiKey) {
    throw new RuntimeException('SELLAPAY_API_KEY is required');
}

function createMpesaPayment(array $order, string $baseUrl, string $apiKey): array
{
    $payload = [
        'amount' => (int) $order['amountKes'],
        'currency' => 'KES',
        'method' => 'mpesa',
        'phoneNumber' => $order['phoneNumber'],
        'reference' => $order['reference'],
        'description' => 'Order ' . $order['reference'],
    ];

    $curl = curl_init($baseUrl . '/payments');
    curl_setopt_array($curl, [
        CURLOPT_POST => true,
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_CONNECTTIMEOUT => 5,
        CURLOPT_TIMEOUT => 15,
        CURLOPT_HTTPHEADER => [
            'Authorization: Bearer ' . $apiKey,
            'Idempotency-Key: order_' . $order['id'] . '_payment_1',
            'Content-Type: application/json',
        ],
        CURLOPT_POSTFIELDS => json_encode($payload, JSON_THROW_ON_ERROR),
    ]);

    $body = curl_exec($curl);
    if ($body === false) {
        $message = curl_error($curl);
        curl_close($curl);
        throw new RuntimeException('Sellapay request failed: ' . $message);
    }

    $status = curl_getinfo($curl, CURLINFO_RESPONSE_CODE);
    curl_close($curl);
    $result = json_decode($body, true, 512, JSON_THROW_ON_ERROR);

    if ($status !== 202) {
        throw new RuntimeException(
            'Sellapay returned HTTP ' . $status . ': ' . ($result['error'] ?? 'Request failed')
        );
    }

    return $result['payment'];
}
```

Keep the same idempotency key when safely retrying the same payment. A `202`
response is an accepted request, not final proof of payment. Confirm payment
using a verified Sellapay webhook.

See the [API reference](../../api-reference.md) for all supported fields,
statuses, and webhook signature verification.
