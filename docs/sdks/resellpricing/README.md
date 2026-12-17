# ResellPricing

## Overview

### Available Operations

* [list](#list) - List pricing segments
* [create](#create) - Create pricing segment
* [get](#get) - Get pricing segment
* [update](#update) - Update pricing segment
* [delete](#delete) - Delete pricing segment
* [list_segment_rates](#list_segment_rates) - List segment pricing rates
* [update_segment_rate](#update_segment_rate) - Update segment pricing rate
* [delete_segment_rate](#delete_segment_rate) - Reset segment pricing rate
* [list_segment_clients](#list_segment_clients) - List segment clients
* [list_rates](#list_rates) - List pricing rates
* [update_rate](#update_rate) - Update base pricing rate
* [delete_rate](#delete_rate) - Reset base pricing rate
* [list_clients](#list_clients) - List partner clients
* [list_client_rates](#list_client_rates) - List client pricing rates
* [get_client](#get_client) - Get partner client
* [update_client_segment](#update_client_segment) - Update client segment association

## list

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of all pricing segments configured for your organization.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="list-pricing-segments" method="get" path="/v2/connect/pricing-segments" example="list-pricing-segments-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::ListPricingSegmentsRequest.new(
  limit: 50,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.resell_pricing.list(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::ListPricingSegmentsRequest](../../models/operations/listpricingsegmentsrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::ListPricingSegmentsResponse)](../../models/operations/listpricingsegmentsresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 429                 | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## create

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Creates a new pricing segment for your organization, so you can assign clients to it and override your base
rates for them.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="create-pricing-segment" method="post" path="/v2/connect/pricing-segments" example="create-pricing-segment-201-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.resell_pricing.create(body: Models::Components::SegmentRequest.new(
  name: 'Amsterdam Bars'
), idempotency_key: '123e4567-e89b-12d3-a456-426', x_client_signature: 'MEUCIQDx8sJvK3z...', x_client_signed_at: '2025-01-01T12:00:00Z')

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `body`                                                                                                                                                                                  | [Models::Components::SegmentRequest](../../models/shared/segmentrequest.md)                                                                                                             | :heavy_check_mark:                                                                                                                                                                      | N/A                                                                                                                                                                                     |                                                                                                                                                                                         |
| `idempotency_key`                                                                                                                                                                       | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `x_client_signature`                                                                                                                                                                    | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `x_client_signed_at`                                                                                                                                                                    | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[T.nilable(Models::Operations::CreatePricingSegmentResponse)](../../models/operations/createpricingsegmentresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 422, 429            | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## get

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a single pricing segment by its ID.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="get-pricing-segment" method="get" path="/v2/connect/pricing-segments/{pricingSegmentId}" example="get-pricing-segment-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.resell_pricing.get(pricing_segment_id: 'rpst_y27tcqhafthxeHYn5g9AH', idempotency_key: '123e4567-e89b-12d3-a456-426', x_client_signature: 'MEUCIQDx8sJvK3z...', x_client_signed_at: '2025-01-01T12:00:00Z')

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pricing_segment_id`                                                                                                                                                                    | *::String*                                                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the pricing segment.                                                                                                                                                  | rpst_y27tcqhafthxeHYn5g9AH                                                                                                                                                              |
| `idempotency_key`                                                                                                                                                                       | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `x_client_signature`                                                                                                                                                                    | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `x_client_signed_at`                                                                                                                                                                    | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[T.nilable(Models::Operations::GetPricingSegmentResponse)](../../models/operations/getpricingsegmentresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 404, 429            | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## update

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Rename an existing pricing segment.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="update-pricing-segment" method="patch" path="/v2/connect/pricing-segments/{pricingSegmentId}" example="update-pricing-segment-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::UpdatePricingSegmentRequest.new(
  pricing_segment_id: 'rpst_y27tcqhafthxeHYn5g9AH',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z',
  body: Models::Components::SegmentRequest.new(
    name: 'Amsterdam Bars'
  )
)
res = s.resell_pricing.update(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [Models::Operations::UpdatePricingSegmentRequest](../../models/operations/updatepricingsegmentrequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[T.nilable(Models::Operations::UpdatePricingSegmentResponse)](../../models/operations/updatepricingsegmentresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 404, 422, 429       | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## delete

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Permanently delete a pricing segment. Clients assigned to this segment revert to your organization's base
rates.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="delete-pricing-segment" method="delete" path="/v2/connect/pricing-segments/{pricingSegmentId}" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.resell_pricing.delete(pricing_segment_id: 'rpst_y27tcqhafthxeHYn5g9AH', idempotency_key: '123e4567-e89b-12d3-a456-426', x_client_signature: 'MEUCIQDx8sJvK3z...', x_client_signed_at: '2025-01-01T12:00:00Z')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pricing_segment_id`                                                                                                                                                                    | *::String*                                                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the pricing segment.                                                                                                                                                  | rpst_y27tcqhafthxeHYn5g9AH                                                                                                                                                              |
| `idempotency_key`                                                                                                                                                                       | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `x_client_signature`                                                                                                                                                                    | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `x_client_signed_at`                                                                                                                                                                    | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[T.nilable(Models::Operations::DeletePricingSegmentResponse)](../../models/operations/deletepricingsegmentresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 404, 429            | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## list_segment_rates

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve the pricing rates specific to a pricing segment. A product with no rate override here falls back to
your organization's base rate.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="list-segment-pricing-rates" method="get" path="/v2/connect/pricing-segments/{pricingSegmentId}/rates" example="list-segment-pricing-rates-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::ListSegmentPricingRatesRequest.new(
  pricing_segment_id: 'rpst_y27tcqhafthxeHYn5g9AH',
  limit: 50,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.resell_pricing.list_segment_rates(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                       | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                       | [Models::Operations::ListSegmentPricingRatesRequest](../../models/operations/listsegmentpricingratesrequest.md) | :heavy_check_mark:                                                                                              | The request object to use for the request.                                                                      |

### Response

**[T.nilable(Models::Operations::ListSegmentPricingRatesResponse)](../../models/operations/listsegmentpricingratesresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 404, 429            | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## update_segment_rate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Update or create a rate override for a product within this pricing segment.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="update-segment-pricing-rate" method="patch" path="/v2/connect/pricing-segments/{pricingSegmentId}/rates" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::UpdateSegmentPricingRateRequest.new(
  pricing_segment_id: 'rpst_y27tcqhafthxeHYn5g9AH',
  product_variant_id: 'bvar_F7HzswwWiPa7BdUhzehoH',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z',
  body: Models::Components::UpdatePricingRateRequest.new(
    variable_rate: '2.50',
    fixed_rate: Models::Components::Amount.new(
      currency: 'EUR',
      value: '10.00'
    )
  )
)
res = s.resell_pricing.update_segment_rate(request: req)

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                         | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                         | [Models::Operations::UpdateSegmentPricingRateRequest](../../models/operations/updatesegmentpricingraterequest.md) | :heavy_check_mark:                                                                                                | The request object to use for the request.                                                                        |

### Response

**[T.nilable(Models::Operations::UpdateSegmentPricingRateResponse)](../../models/operations/updatesegmentpricingrateresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 403, 404, 422, 429  | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## delete_segment_rate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Reset the pricing rate for a product within this segment back to your organization's base rate.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="delete-segment-pricing-rate" method="delete" path="/v2/connect/pricing-segments/{pricingSegmentId}/rates" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::DeleteSegmentPricingRateRequest.new(
  pricing_segment_id: 'rpst_y27tcqhafthxeHYn5g9AH',
  product_variant_id: 'bvar_F7HzswwWiPa7BdUhzehoH',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.resell_pricing.delete_segment_rate(request: req)

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                         | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                         | [Models::Operations::DeleteSegmentPricingRateRequest](../../models/operations/deletesegmentpricingraterequest.md) | :heavy_check_mark:                                                                                                | The request object to use for the request.                                                                        |

### Response

**[T.nilable(Models::Operations::DeleteSegmentPricingRateResponse)](../../models/operations/deletesegmentpricingrateresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 404, 429            | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## list_segment_clients

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of clients assigned to this pricing segment.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="list-segment-clients" method="get" path="/v2/connect/pricing-segments/{pricingSegmentId}/clients" example="list-segment-clients-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::ListSegmentClientsRequest.new(
  pricing_segment_id: 'rpst_y27tcqhafthxeHYn5g9AH',
  limit: 50,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.resell_pricing.list_segment_clients(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [Models::Operations::ListSegmentClientsRequest](../../models/operations/listsegmentclientsrequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[T.nilable(Models::Operations::ListSegmentClientsResponse)](../../models/operations/listsegmentclientsresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 404, 429            | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## list_rates

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of the pricing rate for every product variant. Each rate is either your own
override or Mollie's default rate, check `source` to tell which. These rates apply to every client that
isn't assigned to a pricing segment overriding them.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="list-pricing-rates" method="get" path="/v2/connect/pricing-rates" example="list-pricing-rates-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::ListPricingRatesRequest.new(
  limit: 50,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.resell_pricing.list_rates(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::ListPricingRatesRequest](../../models/operations/listpricingratesrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::ListPricingRatesResponse)](../../models/operations/listpricingratesresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 429                 | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## update_rate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Update the base pricing rate for a product variant. This rate applies to every client that isn't assigned to
a pricing segment overriding it.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="update-pricing-rate" method="patch" path="/v2/connect/pricing-rates" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::UpdatePricingRateRequest.new(
  product_variant_id: 'bvar_F7HzswwWiPa7BdUhzehoH',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z',
  body: Models::Components::UpdatePricingRateRequest.new(
    variable_rate: '2.50',
    fixed_rate: Models::Components::Amount.new(
      currency: 'EUR',
      value: '10.00'
    )
  )
)
res = s.resell_pricing.update_rate(request: req)

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [Models::Operations::UpdatePricingRateRequest](../../models/operations/updatepricingraterequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[T.nilable(Models::Operations::UpdatePricingRateResponse)](../../models/operations/updatepricingrateresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 403, 404, 422, 429  | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## delete_rate

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Reset the base pricing rate for a product variant back to Mollie's default pricing.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="delete-pricing-rate" method="delete" path="/v2/connect/pricing-rates" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)
res = s.resell_pricing.delete_rate(product_variant_id: 'bvar_F7HzswwWiPa7BdUhzehoH', idempotency_key: '123e4567-e89b-12d3-a456-426', x_client_signature: 'MEUCIQDx8sJvK3z...', x_client_signed_at: '2025-01-01T12:00:00Z')

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `product_variant_id`                                                                                                                                                                    | *::String*                                                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the product variant whose pricing rate you want to change.                                                                                                            | bvar_F7HzswwWiPa7BdUhzehoH                                                                                                                                                              |
| `idempotency_key`                                                                                                                                                                       | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `x_client_signature`                                                                                                                                                                    | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `x_client_signed_at`                                                                                                                                                                    | *T.nilable(::String)*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |

### Response

**[T.nilable(Models::Operations::DeletePricingRateResponse)](../../models/operations/deletepricingrateresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 404, 429            | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## list_clients

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a paginated list of your clients, including the pricing segment each one is assigned to. This is the
same list as the [Clients API](list-clients), with pricing segment information embedded.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="list-partner-clients" method="get" path="/v2/connect/clients" example="list-partner-clients-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::ListPartnerClientsRequest.new(
  limit: 50,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.resell_pricing.list_clients(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                             | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `request`                                                                                             | [Models::Operations::ListPartnerClientsRequest](../../models/operations/listpartnerclientsrequest.md) | :heavy_check_mark:                                                                                    | The request object to use for the request.                                                            |

### Response

**[T.nilable(Models::Operations::ListPartnerClientsResponse)](../../models/operations/listpartnerclientsresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 404, 429            | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## list_client_rates

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve the pricing rates that apply to a client. Check `source` to see whether each rate comes from a
segment, your base rate, or Mollie's default.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="list-client-pricing-rates" method="get" path="/v2/connect/clients/{organizationId}/pricing-rates" example="list-client-pricing-rates-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::ListClientPricingRatesRequest.new(
  organization_id: 'org_1234567',
  limit: 50,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.resell_pricing.list_client_rates(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [Models::Operations::ListClientPricingRatesRequest](../../models/operations/listclientpricingratesrequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[T.nilable(Models::Operations::ListClientPricingRatesResponse)](../../models/operations/listclientpricingratesresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 404, 429            | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## get_client

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Retrieve a single client by its ID, including the pricing segment it's assigned to. This is the same client
as the [Clients API](get-client), with pricing segment information embedded.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="get-partner-client" method="get" path="/v2/connect/clients/{organizationId}" example="get-partner-client-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetPartnerClientRequest.new(
  organization_id: 'org_1234567',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.resell_pricing.get_client(request: req)

unless res.entity_partner_client.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [Models::Operations::GetPartnerClientRequest](../../models/operations/getpartnerclientrequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[T.nilable(Models::Operations::GetPartnerClientResponse)](../../models/operations/getpartnerclientresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 404, 429            | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## update_client_segment

> 🚧 Beta feature
>
> This feature is currently in early access, and the API structure may still change.

Attach a client to a pricing segment, or pass `null` to detach them from their current segment. An attached
client inherits that segment's pricing rates.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="update-client-segment-association" method="patch" path="/v2/connect/clients/{organizationId}" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::UpdateClientSegmentAssociationRequest.new(
  organization_id: 'org_1234567',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z',
  body: Models::Components::ClientSegmentAssociationRequest.new(
    pricing_segment: 'rpst_y27tcqhafthxeHYn5g9AH'
  )
)
res = s.resell_pricing.update_client_segment(request: req)

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                                     | Type                                                                                                                          | Required                                                                                                                      | Description                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                                     | [Models::Operations::UpdateClientSegmentAssociationRequest](../../models/operations/updateclientsegmentassociationrequest.md) | :heavy_check_mark:                                                                                                            | The request object to use for the request.                                                                                    |

### Response

**[T.nilable(Models::Operations::UpdateClientSegmentAssociationResponse)](../../models/operations/updateclientsegmentassociationresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 404, 422, 429       | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |