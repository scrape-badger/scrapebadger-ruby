# ScrapeBadger::KayakHotelRates

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** | The country site asked. |  |
| **currency** | **String** | The currency of every price, as ISO 4217. |  |
| **hotel_id** | **Integer** |  |  |
| **check_in** | **String** |  |  |
| **check_out** | **String** |  |  |
| **adults** | **Integer** |  |  |
| **rooms** | **Integer** |  |  |
| **lowest_price_per_night** | **Float** |  |  |
| **lowest_total_price** | **Float** |  |  |
| **rates** | [**Array&lt;KayakRate&gt;**](KayakRate.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakHotelRates.new(
  market: null,
  currency: null,
  hotel_id: null,
  check_in: null,
  check_out: null,
  adults: null,
  rooms: null,
  lowest_price_per_night: null,
  lowest_total_price: null,
  rates: null
)
```

