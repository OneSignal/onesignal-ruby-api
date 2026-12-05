# OneSignal::CustomEventsRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **events** | [**Array&lt;CustomEvent&gt;**](CustomEvent.md) | Array of event objects to be recorded. Maximum size of each event&#39;s properties is under 2 KB. Maximum size of request is 1 MB. |  |

## Example

```ruby
require 'onesignal'

instance = OneSignal::CustomEventsRequest.new(
  events: nil
)
```

