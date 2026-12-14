# OneSignal::InAppMessageListPayload

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;InAppMessageListItem&gt;**](InAppMessageListItem.md) | Summary objects, newest first. | [optional] |
| **limit** | **Integer** | Page size applied to this response. | [optional] |
| **offset** | **Integer** | Number of in-app messages skipped. | [optional] |
| **total_count** | **Integer** | Total in-app messages in the app that this API can return. | [optional] |

## Example

```ruby
require 'onesignal'

instance = OneSignal::InAppMessageListPayload.new(
  items: nil,
  limit: nil,
  offset: nil,
  total_count: nil
)
```

