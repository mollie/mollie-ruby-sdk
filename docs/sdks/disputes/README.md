# Disputes

## Overview

### Available Operations

* [list_for_payment](#list_for_payment) - List payment disputes
* [list](#list) - List disputes
* [get](#get) - Get dispute
* [list_defenses](#list_defenses) - List defenses
* [create_defense](#create_defense) - Create defense
* [create_resolution](#create_resolution) - Create dispute resolution
* [get_defense](#get_defense) - Get defense

## list_for_payment

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns disputes linked to a payment.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="list-payment-disputes" method="get" path="/v2/payments/{paymentId}/disputes" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  testmode: true,
  security: Models::Components::Security.new(
    api_key: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::ListPaymentDisputesRequest.new(
  payment_id: 'tr_5B8cwPMGnU',
  from: 'dsp_7MgL4wea46qkRcoTZjWEH',
  limit: 10,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.disputes.list_for_payment(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [Models::Operations::ListPaymentDisputesRequest](../../models/operations/listpaymentdisputesrequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[T.nilable(Models::Operations::ListPaymentDisputesResponse)](../../models/operations/listpaymentdisputesresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 404, 429                 | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## list

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns disputes for the authenticated merchant. Filter by status or payment ID, or sort by response deadline.
For update-time synchronization, sort by `updatedAt` in ascending order and follow each next link unchanged.
Pages can repeat disputes. This is an at-least-once scan, not an exactly-once change feed.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="list-disputes" method="get" path="/v2/disputes" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  testmode: false,
  security: Models::Components::Security.new(
    api_key: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::ListDisputesRequest.new(
  from: 'dsp_7MgL4wea46qkRcoTZjWEH',
  limit: 10,
  status: Models::Components::DisputeStatus::RESPONSE_REQUIRED,
  payment_id: 'tr_5B8cwPMGnU',
  sort_response_due_before: Models::Components::DisputeSortResponseDueBefore::DESC,
  sort_updated_at: Models::Components::DisputeSortUpdatedAt::ASC,
  updated_since: DateTime.iso8601('2026-01-15T10:30:00Z'),
  cursor: 'opaque-cursor-value',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.disputes.list(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [Models::Operations::ListDisputesRequest](../../models/operations/listdisputesrequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[T.nilable(Models::Operations::ListDisputesResponse)](../../models/operations/listdisputesresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 429                      | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## get

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns details about a dispute, including its status, reason, amount, related payment, and requested embeds.

### Example Usage: get-dispute-200-1

<!-- UsageSnippet language="ruby" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  testmode: false,
  security: Models::Components::Security.new(
    api_key: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetDisputeRequest.new(
  dispute_id: 'dsp_5B8cwPMGnU',
  embed: Models::Components::DisputeEmbed::EVIDENCE,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.disputes.get(request: req)

unless res.entity_dispute_embedded.nil?
  # handle response
end

```
### Example Usage: get-dispute-200-2

<!-- UsageSnippet language="ruby" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-2" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  testmode: true,
  security: Models::Components::Security.new(
    api_key: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetDisputeRequest.new(
  dispute_id: 'dsp_5B8cwPMGnU',
  embed: Models::Components::DisputeEmbed::EVIDENCE,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.disputes.get(request: req)

unless res.entity_dispute_embedded.nil?
  # handle response
end

```
### Example Usage: get-dispute-200-3

<!-- UsageSnippet language="ruby" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-3" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  testmode: false,
  security: Models::Components::Security.new(
    api_key: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetDisputeRequest.new(
  dispute_id: 'dsp_5B8cwPMGnU',
  embed: Models::Components::DisputeEmbed::EVIDENCE,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.disputes.get(request: req)

unless res.entity_dispute_embedded.nil?
  # handle response
end

```
### Example Usage: get-dispute-200-4

<!-- UsageSnippet language="ruby" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-4" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  testmode: true,
  security: Models::Components::Security.new(
    api_key: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetDisputeRequest.new(
  dispute_id: 'dsp_5B8cwPMGnU',
  embed: Models::Components::DisputeEmbed::EVIDENCE,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.disputes.get(request: req)

unless res.entity_dispute_embedded.nil?
  # handle response
end

```
### Example Usage: get-dispute-200-5

<!-- UsageSnippet language="ruby" operationID="get-dispute" method="get" path="/v2/disputes/{disputeId}" example="get-dispute-200-5" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  testmode: true,
  security: Models::Components::Security.new(
    api_key: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetDisputeRequest.new(
  dispute_id: 'dsp_5B8cwPMGnU',
  embed: Models::Components::DisputeEmbed::EVIDENCE,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.disputes.get(request: req)

unless res.entity_dispute_embedded.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [Models::Operations::GetDisputeRequest](../../models/operations/getdisputerequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[T.nilable(Models::Operations::GetDisputeResponse)](../../models/operations/getdisputeresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 404, 429                      | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## list_defenses

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Returns defenses submitted for a dispute. Each defense contains the merchant's explanation and evidence.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="list-defenses" method="get" path="/v2/disputes/{disputeId}/defenses" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  testmode: false,
  security: Models::Components::Security.new(
    api_key: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::ListDefensesRequest.new(
  dispute_id: 'dsp_5B8cwPMGnU',
  from: 'dspd_5B8cwPMGnU6qLbRvo7qEZo',
  limit: 10,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.disputes.list_defenses(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [Models::Operations::ListDefensesRequest](../../models/operations/listdefensesrequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[T.nilable(Models::Operations::ListDefensesResponse)](../../models/operations/listdefensesresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 404, 429                 | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## create_defense

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Submits a defense for a dispute. The API stores the defense before it submits the defense to the payment provider
asynchronously. Reuse the same idempotency key when you retry a request.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="create-defense" method="post" path="/v2/disputes/{disputeId}/defenses" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  testmode: false,
  security: Models::Components::Security.new(
    api_key: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::CreateDefenseRequest.new(
  dispute_id: 'dsp_5B8cwPMGnU',
  idempotency_key: '123e4567-e89b-12d3-a456-426614174000',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z',
  body: Models::Components::CreateDefenseRequest.new(
    description: 'Customer received the product and used it before disputing.',
    evidence: [
      Models::Components::CreateDefenseRequestEvidence.new(
        file_id: 'file_1A2B3C4D5E',
        description: 'Shipping confirmation',
        type: Models::Components::EvidenceType::SHIPPING_PROOF
      ),
    ]
  )
)
res = s.disputes.create_defense(request: req)

unless res.entity_dispute_defense.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [Models::Operations::CreateDefenseRequest](../../models/operations/createdefenserequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[T.nilable(Models::Operations::CreateDefenseResponse)](../../models/operations/createdefenseresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 403, 404, 422, 429  | application/hal+json          |
| Models::Errors::ErrorResponse | 503                           | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## create_resolution

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Accepting the loss is an available action for a dispute.

Accepting the loss means that you have no evidence to submit and acknowledge the dispute as lost.

The dispute status changes to `lost`. The payment provider may create a chargeback or confirm an existing
chargeback.

The API processes this request synchronously. The action is irreversible.
Reuse the same idempotency key when you retry a request.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="create-dispute-resolution" method="post" path="/v2/disputes/{disputeId}/resolutions" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  testmode: false,
  security: Models::Components::Security.new(
    api_key: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::CreateDisputeResolutionRequest.new(
  dispute_id: 'dsp_5B8cwPMGnU',
  idempotency_key: '123e4567-e89b-12d3-a456-426614174000',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z',
  body: Models::Operations::CreateDisputeResolutionRequestBody.new(
    type: Models::Components::ResolutionType::LOSS_ACCEPTED
  )
)
res = s.disputes.create_resolution(request: req)

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                       | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                       | [Models::Operations::CreateDisputeResolutionRequest](../../models/operations/createdisputeresolutionrequest.md) | :heavy_check_mark:                                                                                              | The request object to use for the request.                                                                      |

### Response

**[T.nilable(Models::Operations::CreateDisputeResolutionResponse)](../../models/operations/createdisputeresolutionresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 401, 403, 404, 422, 429  | application/hal+json          |
| Models::Errors::ErrorResponse | 503                           | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## get_defense

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.

Retrieves the details of a specific defense, including all evidence and the merchant's explanation. Useful for
reviewing previously submitted responses to a dispute.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="get-defense" method="get" path="/v2/disputes/{disputeId}/defenses/{defenseId}" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  testmode: false,
  security: Models::Components::Security.new(
    api_key: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetDefenseRequest.new(
  dispute_id: 'dsp_5B8cwPMGnU',
  defense_id: 'dspd_5B8cwPMGnU6qLbRvo7qEZo',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.disputes.get_defense(request: req)

unless res.entity_dispute_defense.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [Models::Operations::GetDefenseRequest](../../models/operations/getdefenserequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[T.nilable(Models::Operations::GetDefenseResponse)](../../models/operations/getdefenseresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 404, 429                      | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |