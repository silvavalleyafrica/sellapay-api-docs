# HTTP Client Setup

The current Sellapay API is a small JSON-over-HTTPS API; no dedicated SDK is
required. Use a standard HTTP client in your server application and follow the
request and webhook examples for your language:

- [JavaScript / Node.js](../examples/javascript/README.md)
- [Python](../examples/python/README.md)
- [PHP](../examples/php/README.md)
- [Ruby](../examples/ruby/README.md)

Common setup commands:

```bash
# Python
python -m pip install requests

# JavaScript / Node.js: use the built-in fetch API (Node.js 18+).

# PHP: use the built-in cURL extension.

# Ruby: use the standard-library Net::HTTP client.
```

The API base URL is:

```text
https://app.sellapay.co.ke/v1
```

Send requests from your backend with `Authorization: Bearer <secret-key>`,
`Content-Type: application/json`, and a unique `Idempotency-Key` for every
logical payment. Do not embed a secret key in a browser or mobile application.

See the [setup guide](./README.md) to create a key and make a first request.
