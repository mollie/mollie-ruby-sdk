# Source

Indicates the pricing rate source. This endpoint never returns `segment`, since it
isn't scoped to a pricing segment.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = Source::BASE

# Open enum: use .deserialize() to create instances from custom string values
custom = Source.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `BASE`    | base      |
| `DEFAULT` | default   |