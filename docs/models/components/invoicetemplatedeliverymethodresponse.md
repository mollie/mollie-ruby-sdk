# InvoiceTemplateDeliveryMethodResponse

An atomic delivery method used to send invoices generated with this template.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = InvoiceTemplateDeliveryMethodResponse::EMAIL

# Open enum: use .deserialize() to create instances from custom string values
custom = InvoiceTemplateDeliveryMethodResponse.deserialize("custom_value")
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `EMAIL`     | email       |
| `E_INVOICE` | e-invoice   |