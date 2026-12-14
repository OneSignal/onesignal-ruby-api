# OneSignal::InAppMessageStatsPayload

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **stats** | [**Array&lt;InAppMessageStatsRow&gt;**](InAppMessageStatsRow.md) | One row per group. Exactly one row when &#x60;group_by&#x60; is omitted. | [optional] |

## Example

```ruby
require 'onesignal'

instance = OneSignal::InAppMessageStatsPayload.new(
  stats: nil
)
```

