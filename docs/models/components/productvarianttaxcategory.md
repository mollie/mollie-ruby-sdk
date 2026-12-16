# ProductVariantTaxCategory

The tax category that identifies the correct fee type for this product variant.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = ProductVariantTaxCategory::TRANSACTION_FEES

# Open enum: use .deserialize() to create instances from custom string values
custom = ProductVariantTaxCategory.deserialize("custom_value")
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `TRANSACTION_FEES` | transaction-fees   |