# EntityDisputeDefenseSubmitter

Indicates who submitted the dispute defense.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = EntityDisputeDefenseSubmitter::CUSTOMER

# Open enum: use .deserialize() to create instances from custom string values
custom = EntityDisputeDefenseSubmitter.deserialize("custom_value")
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `CUSTOMER`       | customer         |
| `PAYMENT_METHOD` | payment-method   |
| `ME`             | me               |