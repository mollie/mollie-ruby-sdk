# TaxSchemeVatTreatmentResponse

The VAT situation applied to this group of billable variants. Defaults to `standard` when omitted.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = TaxSchemeVatTreatmentResponse::STANDARD

# Open enum: use .deserialize() to create instances from custom string values
custom = TaxSchemeVatTreatmentResponse.deserialize("custom_value")
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `STANDARD` | standard   |
| `EXEMPT`   | exempt     |