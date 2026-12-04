# InvoiceTemplateLocaleResponse

The locale used for invoices generated with this template.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = InvoiceTemplateLocaleResponse::EN_US

# Open enum: use .deserialize() to create instances from custom string values
custom = InvoiceTemplateLocaleResponse.deserialize("custom_value")
```


## Values

| Name    | Value   |
| ------- | ------- |
| `EN_US` | en_US   |
| `NL_NL` | nl_NL   |
| `FR_FR` | fr_FR   |
| `DE_DE` | de_DE   |