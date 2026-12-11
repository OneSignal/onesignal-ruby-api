# OneSignal::InAppMessageStatusResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** | &#x60;true&#x60; when the request succeeded. | [optional] |
| **payload** | [**InAppMessageStatusPayload**](InAppMessageStatusPayload.md) |  | [optional] |

## Example

```ruby
require 'onesignal'

instance = OneSignal::InAppMessageStatusResponse.new(
  success: nil,
  payload: nil
)
```

