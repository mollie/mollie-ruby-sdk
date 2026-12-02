# EntityFileStatus

The current status of the file.

## Example Usage

```ruby
require "mollie-ruby-sdk"

value = EntityFileStatus::PENDING

# Open enum: use .deserialize() to create instances from custom string values
custom = EntityFileStatus.deserialize("custom_value")
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `PENDING`  | pending    |
| `ACCEPTED` | accepted   |
| `REJECTED` | rejected   |
| `FAILED`   | failed     |