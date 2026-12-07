# OneSignal::JourneyEventAttribute

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **key** | **String** | Event attribute key. |  |
| **operator** | **String** | Comparison operator. New or changed conditions can&#39;t use before or after. Older Journeys may still store and return them. |  |
| **value** | **String** | Value to compare against. Not required for exists and not_exists. | [optional] |

## Example

```ruby
require 'onesignal'

instance = OneSignal::JourneyEventAttribute.new(
  key: nil,
  operator: nil,
  value: nil
)
```

