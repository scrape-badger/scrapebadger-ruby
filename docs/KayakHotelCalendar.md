# ScrapeBadger::KayakHotelCalendar

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** | The country site asked. |  |
| **destination** | [**KayakPlaceRef**](KayakPlaceRef.md) |  |  |
| **days** | [**Array&lt;KayakHotelCalendarDay&gt;**](KayakHotelCalendarDay.md) | The days Kayak has rated, in order. A day that is missing has no rating. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakHotelCalendar.new(
  market: null,
  destination: null,
  days: null
)
```

