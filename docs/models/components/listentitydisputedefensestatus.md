# ListEntityDisputeDefenseStatus

The processing state of the defense submission.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = ListEntityDisputeDefenseStatus::PENDING

# Open enum: use .deserialize() to create instances from custom string values
custom = ListEntityDisputeDefenseStatus.deserialize("custom_value")
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PENDING`   | pending     |
| `SUBMITTED` | submitted   |
| `COMPLETED` | completed   |