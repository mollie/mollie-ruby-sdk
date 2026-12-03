# ListEntityDisputeDefenseSubmitter

Indicates who submitted the dispute defense.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = ListEntityDisputeDefenseSubmitter::CUSTOMER

# Open enum: use .deserialize() to create instances from custom string values
custom = ListEntityDisputeDefenseSubmitter.deserialize("custom_value")
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `CUSTOMER`       | customer         |
| `PAYMENT_METHOD` | payment-method   |
| `ME`             | me               |