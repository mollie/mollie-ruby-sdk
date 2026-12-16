# ProductVariantType

Determines how this product variant's `dimensions` are structured.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = ProductVariantType::PAYMENT_METHOD

# Open enum: use .deserialize() to create instances from custom string values
custom = ProductVariantType.deserialize("custom_value")
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `PAYMENT_METHOD` | payment-method   |