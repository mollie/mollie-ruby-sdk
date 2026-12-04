# Clients

## Overview

### Available Operations

* [list](#list) - List clients
* [get](#get) - Get client
* [get_billing_configuration](#get_billing_configuration) - Get billing configuration
* [update_billing_configuration](#update_billing_configuration) - Update billing configuration

## list

Retrieve a list of all clients linked to your account.

The results are paginated.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="list-clients" method="get" path="/v2/clients" example="list-clients-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::ListClientsRequest.new(
  limit: 50,
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.clients.list(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [Models::Operations::ListClientsRequest](../../models/operations/listclientsrequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[T.nilable(Models::Operations::ListClientsResponse)](../../models/operations/listclientsresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 404, 429                 | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## get

Retrieve a single client by its ID.

### Example Usage: get-client-200-1

<!-- UsageSnippet language="ruby" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetClientRequest.new(
  organization_id: 'org_1234567',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.clients.get(request: req)

unless res.object.nil?
  # handle response
end

```
### Example Usage: get-client-200-2

<!-- UsageSnippet language="ruby" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-2" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetClientRequest.new(
  organization_id: 'org_1234567',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.clients.get(request: req)

unless res.object.nil?
  # handle response
end

```
### Example Usage: get-client-200-3

<!-- UsageSnippet language="ruby" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-3" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetClientRequest.new(
  organization_id: 'org_1234567',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.clients.get(request: req)

unless res.object.nil?
  # handle response
end

```
### Example Usage: get-client-200-4

<!-- UsageSnippet language="ruby" operationID="get-client" method="get" path="/v2/clients/{organizationId}" example="get-client-200-4" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetClientRequest.new(
  organization_id: 'org_1234567',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.clients.get(request: req)

unless res.object.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [Models::Operations::GetClientRequest](../../models/operations/getclientrequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[T.nilable(Models::Operations::GetClientResponse)](../../models/operations/getclientresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 404, 429                      | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## get_billing_configuration

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change. To
> join the beta program, reach out to [partners@mollie.com](mailto:partners@mollie.com).

Retrieve the billing configuration for a single client.

### Example Usage: get-billing-configuration-200-1

<!-- UsageSnippet language="ruby" operationID="get-billing-configuration" method="get" path="/v2/clients/{organizationId}/billing-configuration" example="get-billing-configuration-200-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetBillingConfigurationRequest.new(
  organization_id: 'org_1234567',
  embed: [
    Models::Components::BillingConfigurationEmbed::INVOICE_TEMPLATE,
  ],
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.clients.get_billing_configuration(request: req)

unless res.entity_billing_configuration.nil?
  # handle response
end

```
### Example Usage: get-billing-configuration-200-2

<!-- UsageSnippet language="ruby" operationID="get-billing-configuration" method="get" path="/v2/clients/{organizationId}/billing-configuration" example="get-billing-configuration-200-2" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::GetBillingConfigurationRequest.new(
  organization_id: 'org_1234567',
  embed: [
    Models::Components::BillingConfigurationEmbed::INVOICE_TEMPLATE,
  ],
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z'
)
res = s.clients.get_billing_configuration(request: req)

unless res.entity_billing_configuration.nil?
  # handle response
end

```

### Parameters

| Parameter                                                                                                       | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                       | [Models::Operations::GetBillingConfigurationRequest](../../models/operations/getbillingconfigurationrequest.md) | :heavy_check_mark:                                                                                              | The request object to use for the request.                                                                      |

### Response

**[T.nilable(Models::Operations::GetBillingConfigurationResponse)](../../models/operations/getbillingconfigurationresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 403, 404, 429                 | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |

## update_billing_configuration

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change. To
> join the beta program, reach out to [partners@mollie.com](mailto:partners@mollie.com).

Update a client's billing configuration by attaching or detaching a tax scheme and/or an invoice template.

### Example Usage

<!-- UsageSnippet language="ruby" operationID="update-billing-configuration" method="patch" path="/v2/clients/{organizationId}/billing-configuration" example="update-billing-configuration-400-1" -->
```ruby
require 'mollie_ruby_sdk'

Models = ::Mollie::Models
s = ::Mollie::Client.new(
  security: Models::Components::Security.new(
    advanced_access_token: '<YOUR_BEARER_TOKEN_HERE>'
  )
)

req = Models::Operations::UpdateBillingConfigurationRequest.new(
  organization_id: 'org_1234567',
  idempotency_key: '123e4567-e89b-12d3-a456-426',
  x_client_signature: 'MEUCIQDx8sJvK3z...',
  x_client_signed_at: '2025-01-01T12:00:00Z',
  body: Models::Components::RequestUpdateBillingConfiguration.new(
    tax_scheme_id: 'taxs_y27tcqhafthxeHYn5g9BJ',
    invoice_template_id: 'invt_y27tcqhafthxeHYn5g9BJ'
  )
)
res = s.clients.update_billing_configuration(request: req)

if res.status_code == 200
  # handle response
end

```

### Parameters

| Parameter                                                                                                             | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                             | [Models::Operations::UpdateBillingConfigurationRequest](../../models/operations/updatebillingconfigurationrequest.md) | :heavy_check_mark:                                                                                                    | The request object to use for the request.                                                                            |

### Response

**[T.nilable(Models::Operations::UpdateBillingConfigurationResponse)](../../models/operations/updatebillingconfigurationresponse.md)**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| Models::Errors::ErrorResponse | 400, 403, 404, 422, 429       | application/hal+json          |
| Errors::APIError              | 4XX, 5XX                      | \*/\*                         |