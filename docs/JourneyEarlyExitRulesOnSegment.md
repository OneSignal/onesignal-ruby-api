# OneSignal::JourneyEarlyExitRulesOnSegment

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **included_segment_ids** | **Array&lt;String&gt;** | The user exits the Journey when they belong to any included segment and no excluded segments. | [optional] |
| **excluded_segment_ids** | **Array&lt;String&gt;** | If the user belongs to any excluded segment, this rule does not trigger an exit. The response omits this field when the list is empty. | [optional] |

## Example

```ruby
require 'onesignal'

instance = OneSignal::JourneyEarlyExitRulesOnSegment.new(
  included_segment_ids: nil,
  excluded_segment_ids: nil
)
```

