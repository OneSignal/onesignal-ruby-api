# OneSignal::InAppMessageStatusPayload

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | The in-app message&#39;s new status: &#x60;disabled&#x60; after pausing. &#x60;active&#x60;, &#x60;scheduled&#x60;, or &#x60;complete&#x60; after resuming, depending on its schedule. | [optional] |

## Example

```ruby
require 'onesignal'

instance = OneSignal::InAppMessageStatusPayload.new(
  status: nil
)
```

