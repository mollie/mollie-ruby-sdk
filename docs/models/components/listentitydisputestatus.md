# ListEntityDisputeStatus

The current status of the dispute.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = ListEntityDisputeStatus::OPEN

# Open enum: use .deserialize() to create instances from custom string values
custom = ListEntityDisputeStatus.deserialize("custom_value")
```


## Values

| Name                | Value               |
| ------------------- | ------------------- |
| `OPEN`              | open                |
| `RESPONSE_REQUIRED` | response-required   |
| `UNDER_REVIEW`      | under-review        |
| `LOST`              | lost                |
| `WON`               | won                 |