# EvidenceTypeResponse

The type of evidence attached to a dispute defense.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = EvidenceTypeResponse::SHIPPING_PROOF

# Open enum: use .deserialize() to create instances from custom string values
custom = EvidenceTypeResponse.deserialize("custom_value")
```


## Values

| Name                     | Value                    |
| ------------------------ | ------------------------ |
| `SHIPPING_PROOF`         | shipping-proof           |
| `CUSTOMER_COMMUNICATION` | customer-communication   |
| `REFUND_PROOF`           | refund-proof             |
| `CANCELLATION_POLICY`    | cancellation-policy      |
| `TERMS_OF_SERVICE`       | terms-of-service         |
| `RECEIPT`                | receipt                  |
| `OTHER`                  | other                    |