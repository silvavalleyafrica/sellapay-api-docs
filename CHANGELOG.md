# Changelog

## Business wallet endpoints — API v1

Expanded the public API at `https://app.sellapay.co.ke/v1` to cover the
business wallet workflows implemented by Sellapay:

- Added `GET /authorize` to validate a Bearer API key and return its business
  and environment context. It does not issue a JWT.
- Added `GET /balance` for available and reserved wallet balances.
- Added `POST /payouts/mobile` and `POST /payouts/b2b` for M-Pesa B2C and
  Paybill/Till B2B payouts.
- Added `POST /transfers/internal` for immediate Sellapay wallet transfers.
- Added transaction listing, detail, and status endpoints.
- Added `GET` and `PUT /webhook` for API-based webhook configuration.
- Documented business API authentication, KYC and environment requirements,
  idempotency, fees, payout retry behavior, response schemas, and hosted
  payment links.
- Updated the endpoint index, quick start, setup, and webhook documentation
  to reflect the supported API surface.

See [api-reference.md](./api-reference.md) for the current endpoint contract.
