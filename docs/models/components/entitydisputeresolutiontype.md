# EntityDisputeResolutionType

The type of resolution applied to the dispute.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = EntityDisputeResolutionType::LOSS_ACCEPTED

# Open enum: use .deserialize() to create instances from custom string values
custom = EntityDisputeResolutionType.deserialize("custom_value")
```


## Values

| Name            | Value           |
| --------------- | --------------- |
| `LOSS_ACCEPTED` | loss-accepted   |