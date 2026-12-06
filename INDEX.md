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
| `POST` | `https://app.sellapay.co.ke/v1/payments` | Create an M-Pesa STK payment or hosted checkout |

The public API currently authenticates with direct Bearer API keys and reports
payment results asynchronously through signed webhooks. Sellapay supports a
multi-method collections experience where enabled, while the current public
v1 payment endpoint accepts M-Pesa only. Legacy JWT, balance, and payout
examples are not part of the current contract.
