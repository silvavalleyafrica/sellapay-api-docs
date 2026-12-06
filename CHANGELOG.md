# Changelog

## Current contract — API v1

The current public API is served from `https://app.sellapay.co.ke/v1`.

- Replaced the legacy API-key-plus-JWT examples with direct Bearer secret-key
  authentication (`sk_test_...` and `sk_live_...`).
- Documented `POST /payments` for M-Pesa STK Push collections, including
  required idempotency keys and asynchronous `202 Accepted` responses.
- Added the current signed webhook contract for deposit status events.
- Added a complete guide distinguishing provider callbacks from merchant
  webhooks, with event payloads, signatures, acknowledgements, and retry rules.
- Removed references to legacy `/authorize`, `/getBalance`, payout, and
  Sellapay-to-Sellapay endpoints that are not implemented by the current
  public API.

See [api-reference.md](./api-reference.md) for the supported contract.
