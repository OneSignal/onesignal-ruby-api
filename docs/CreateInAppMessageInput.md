# OneSignal::CreateInAppMessageInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Name shown in the dashboard. |  |
| **display_duration** | **Integer** | Seconds the in-app message stays on screen. &#x60;0&#x60; keeps it until dismissed. |  |
| **html** | **String** | The full HTML document to display. Limited to 20 distinct &#x60;data-onesignal-unique-label&#x60; values. |  |
| **start_time** | **String** | When the in-app message becomes eligible to display, in ISO 8601 format. Defaults to now. | [optional] |
| **end_time** | **String** | When the in-app message stops displaying, in ISO 8601 format. Must not be before &#x60;start_time&#x60;. Defaults to no end. | [optional] |
| **triggers** | [**Array&lt;InAppMessageTriggerSet&gt;**](InAppMessageTriggerSet.md) | Trigger sets that decide when the in-app message shows. Maximum 30. Omit or send &#x60;[]&#x60; to show on app open. | [optional] |
| **redisplay_delay** | **Integer** | Seconds between showings to the same user. Send together with &#x60;redisplay_limit&#x60;. | [optional] |
| **redisplay_limit** | **Integer** | Maximum re-showings per user. Send together with &#x60;redisplay_delay&#x60;. &#x60;2147483647&#x60; means unlimited. | [optional] |
| **included_segment_ids** | **Array&lt;String&gt;** | UUIDs of the Segments the in-app message is shown to. Every ID must be a Segment of this app. | [optional] |
| **excluded_segment_ids** | **Array&lt;String&gt;** | UUIDs of the Segments the in-app message is never shown to. | [optional] |

## Example

```ruby
require 'onesignal'

instance = OneSignal::CreateInAppMessageInput.new(
  name: 'YOUR_IN_APP_MESSAGE_NAME',
  display_duration: nil,
  html: nil,
  start_time: nil,
  end_time: nil,
  triggers: nil,
  redisplay_delay: nil,
  redisplay_limit: nil,
  included_segment_ids: nil,
  excluded_segment_ids: nil
)
```

