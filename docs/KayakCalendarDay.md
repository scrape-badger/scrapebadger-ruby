# ScrapeBadger::KayakCalendarDay

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **String** |  |  |
| **price** | **Float** | Kayak&#39;s average for the day, so a search can find a lower one. |  |
| **level** | **String** | Low, medium or high beside the other days. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakCalendarDay.new(
  date: null,
  price: null,
  level: null
)
```

