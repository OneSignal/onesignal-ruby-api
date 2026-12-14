# OneSignal::InAppMessageTriggerSet

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | UUID of the trigger set. Returned in responses. Optional in requests. | [optional] |
| **conditions** | [**Array&lt;InAppMessageTriggerCondition&gt;**](InAppMessageTriggerCondition.md) | Conditions that must all hold for the set to fire. Maximum 30. |  |

## Example

```ruby
require 'onesignal'

instance = OneSignal::InAppMessageTriggerSet.new(
  id: nil,
  conditions: nil
)
```

