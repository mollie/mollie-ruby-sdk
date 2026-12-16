# PricingRateSource

Indicates where this pricing rate comes from.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = PricingRateSource::BASE

# Open enum: use .deserialize() to create instances from custom string values
custom = PricingRateSource.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `BASE`    | base      |
| `SEGMENT` | segment   |
| `DEFAULT` | default   |