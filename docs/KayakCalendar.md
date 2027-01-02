# ScrapeBadger::KayakCalendar

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** | The country site asked. |  |
| **currency** | **String** | The currency of every price, as ISO 4217. |  |
| **days** | [**Array&lt;KayakCalendarDay&gt;**](KayakCalendarDay.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakCalendar.new(
  market: null,
  currency: null,
  days: null
)
```

