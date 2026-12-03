# DisputeStatus

The current status of the dispute.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = DisputeStatus::OPEN

# Open enum: use .deserialize() to create instances from custom string values
custom = DisputeStatus.deserialize("custom_value")
```


## Values

| Name                | Value               |
| ------------------- | ------------------- |
| `OPEN`              | open                |
| `RESPONSE_REQUIRED` | response-required   |
| `UNDER_REVIEW`      | under-review        |
| `LOST`              | lost                |
| `WON`               | won                 |