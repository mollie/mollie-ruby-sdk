# Outcome

The canonical outcome of the resolution.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = Outcome::WON

# Open enum: use .deserialize() to create instances from custom string values
custom = Outcome.deserialize("custom_value")
```


## Values

| Name   | Value  |
| ------ | ------ |
| `WON`  | WON    |
| `LOST` | LOST   |