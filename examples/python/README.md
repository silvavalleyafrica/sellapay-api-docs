# Python Example

This example uses Python 3 and the `requests` package. Make API requests from
your server and keep the API key out of client code and source control.

## Install and configure

```bash
python -m pip install requests
```

```env
SELLAPAY_BASE_URL=https://app.sellapay.co.ke/v1
SELLAPAY_API_KEY=sk_live_replace_with_the_secret_from_the_dashboard
```

## Create an M-Pesa payment

```python
import os
import requests

BASE_URL = os.getenv("SELLAPAY_BASE_URL", "https://app.sellapay.co.ke/v1")
API_KEY = os.environ["SELLAPAY_API_KEY"]


def create_mpesa_payment(order):
    response = requests.post(
        f"{BASE_URL}/payments",
        headers={
            "Authorization": f"Bearer {API_KEY}",
            "Idempotency-Key": f"order_{order['id']}_payment_1",
            "Content-Type": "application/json",
        },
        json={
            "amount": order["amount_kes"],
            "currency": "KES",
            "method": "mpesa",
            "phoneNumber": order["phone_number"],
            "reference": order["reference"],
            "description": f"Order {order['reference']}",
        },
        timeout=15,
    )

    result = response.json()
    if response.status_code != 202:
        raise RuntimeError(
            f"Sellapay returned HTTP {response.status_code}: "
            f"{result.get('error', 'Request failed')}"
        )
    return result["payment"]
```

Use a stable idempotency key when retrying the same order after a network
timeout. Do not mark the order paid from the `202` response; wait for a
verified `deposit.succeeded` webhook. For request fields and webhook
verification, see the [API reference](../../api-reference.md).
