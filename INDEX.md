# Documentation Index

## Start here

- [README](./README.md) — current API scope and quick start
- [API reference](./api-reference.md) — endpoint, schemas, errors, webhooks
- [Webhooks and callbacks](./webhooks.md) — provider callbacks, event payloads,
  signatures, acknowledgements, and retries
- [Integration setup](./setup/README.md) — credentials through first request
- [Troubleshooting](./TROUBLESHOOTING.md)

## Setup

- [Authentication](./setup/authentication-setup.md)
- [Environment variables](./setup/environment-variables.md)
- [HTTP client setup](./setup/sdk-installation.md)

## Language examples

- [JavaScript / Node.js](./examples/javascript/README.md)
- [Python](./examples/python/README.md)
- [PHP](./examples/php/README.md)
- [Ruby](./examples/ruby/README.md)

## Current API at a glance

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `https://app.sellapay.co.ke/v1/authorize` | Validate a business API key |
| `GET` | `https://app.sellapay.co.ke/v1/balance` | Read the business wallet balance |
| `POST` | `https://app.sellapay.co.ke/v1/payments` | Create STK collection or hosted checkout |
| `POST` | `https://app.sellapay.co.ke/v1/payouts/mobile` | Send a mobile payout |
| `POST` | `https://app.sellapay.co.ke/v1/payouts/b2b` | Pay a Paybill or Till |
| `POST` | `https://app.sellapay.co.ke/v1/transfers/internal` | Transfer to a Sellapay wallet |
| `GET` | `https://app.sellapay.co.ke/v1/transactions` | List business transactions |
| `GET` | `https://app.sellapay.co.ke/v1/transactions/{transactionId}` | Read transaction details |
| `GET` | `https://app.sellapay.co.ke/v1/transactions/{transactionId}/status` | Read transaction status |
| `GET`, `PUT` | `https://app.sellapay.co.ke/v1/webhook` | Read or set the business webhook |

The public API authenticates with direct Bearer API keys and reports
asynchronous payment and payout results through signed webhooks. `GET
/v1/authorize` validates the key; there is no JWT exchange. The public API
uses M-Pesa for external collections and payouts and also supports internal
Sellapay wallet transfers. See the [API reference](./api-reference.md) for
authentication, request schemas, responses, and limitations.
