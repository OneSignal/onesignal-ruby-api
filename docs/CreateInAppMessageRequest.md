# OneSignal::CreateInAppMessageRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **is_draft** | **Boolean** | &#x60;true&#x60; saves the in-app message as a paused draft. &#x60;false&#x60; publishes it. |  |
| **in_app_message** | [**CreateInAppMessageInput**](CreateInAppMessageInput.md) |  |  |

## Example

```ruby
require 'onesignal'

instance = OneSignal::CreateInAppMessageRequest.new(
  is_draft: nil,
  in_app_message: nil
)
```

