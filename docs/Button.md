# OneSignal::Button

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **text** | **String** |  | [optional] |
| **icon** | **String** |  | [optional] |
| **icon_type** | **String** | iOS 15+ only. Whether icon names a template image bundled in your app (custom) or an SF Symbol (system). Use custom or system. Defaults to custom when icon is set. | [optional] |

## Example

```ruby
require 'onesignal'

instance = OneSignal::Button.new(
  id: nil,
  text: nil,
  icon: nil,
  icon_type: nil
)
```

