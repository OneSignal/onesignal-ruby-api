# OneSignal::UpdateInAppMessageRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **is_draft** | **Boolean** | &#x60;true&#x60; saves the in-app message paused, and pauses it if it was live. &#x60;false&#x60; publishes it, including an in-app message that was paused before this update. |  |
| **in_app_message** | [**UpdateInAppMessageInput**](UpdateInAppMessageInput.md) |  |  |

## Example

```ruby
require 'onesignal'

instance = OneSignal::UpdateInAppMessageRequest.new(
  is_draft: nil,
  in_app_message: nil
)
```

