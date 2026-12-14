# OneSignal::InAppMessageStatsRow

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page_name** | **String** | Present when &#x60;page_name&#x60; is in &#x60;group_by&#x60;. | [optional] |
| **element_name** | **String** | Present when &#x60;element_name&#x60; is in &#x60;group_by&#x60;. | [optional] |
| **impressions** | **Integer** | Impressions of the in-app message, or for a carousel, of the pages the row covers. | [optional] |
| **clicks** | **Integer** | Clicks on the row&#39;s elements, counted per &#x60;click_type&#x60;. | [optional] |

## Example

```ruby
require 'onesignal'

instance = OneSignal::InAppMessageStatsRow.new(
  page_name: nil,
  element_name: nil,
  impressions: nil,
  clicks: nil
)
```

