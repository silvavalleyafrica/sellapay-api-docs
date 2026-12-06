# Ruby Example

This example uses Ruby's standard-library `Net::HTTP`. Send requests from
your server and keep the secret API key in a protected environment variable.

## Configure

```env
SELLAPAY_BASE_URL=https://app.sellapay.co.ke/v1
SELLAPAY_API_KEY=sk_live_replace_with_the_secret_from_the_dashboard
```

## Create an M-Pesa payment

```ruby
require "json"
require "net/http"
require "uri"

BASE_URL = ENV.fetch("SELLAPAY_BASE_URL", "https://app.sellapay.co.ke/v1")
API_KEY = ENV.fetch("SELLAPAY_API_KEY")

def create_mpesa_payment(order)
  uri = URI("#{BASE_URL}/payments")
  request = Net::HTTP::Post.new(uri)
  request["Authorization"] = "Bearer #{API_KEY}"
  request["Idempotency-Key"] = "order_#{order.fetch(:id)}_payment_1"
  request["Content-Type"] = "application/json"
  request.body = JSON.generate(
    amount: order.fetch(:amount_kes),
    currency: "KES",
    method: "mpesa",
    phoneNumber: order.fetch(:phone_number),
    reference: order.fetch(:reference),
    description: "Order #{order.fetch(:reference)}"
  )

  response = Net::HTTP.start(
    uri.hostname,
    uri.port,
    use_ssl: uri.scheme == "https",
    open_timeout: 5,
    read_timeout: 15
  ) { |http| http.request(request) }

  result = JSON.parse(response.body)
  unless response.code.to_i == 202
    raise "Sellapay returned HTTP #{response.code}: #{result["error"] || "Request failed"}"
  end

  result.fetch("payment")
end
```

Reuse the same idempotency key for retries of one logical payment. A `202`
means the STK request was accepted; wait for a verified
`deposit.succeeded` webhook before fulfilling the order.

See the [API reference](../../api-reference.md) for the full contract and
webhook verification details.
