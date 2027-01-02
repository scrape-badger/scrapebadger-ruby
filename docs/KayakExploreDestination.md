# ScrapeBadger::KayakExploreDestination

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **airport** | **String** |  |  |
| **city** | **String** |  |  |
| **city_id** | **String** |  |  |
| **country** | **String** |  |  |
| **country_code** | **String** |  |  |
| **latitude** | **Float** |  |  |
| **longitude** | **Float** |  |  |
| **price** | **Float** |  |  |
| **origin_airport** | **String** |  |  |
| **departure_date** | **String** |  |  |
| **return_date** | **String** |  |  |
| **days** | **Integer** | Days of the trip. |  |
| **airline** | [**KayakAirline**](KayakAirline.md) |  |  |
| **stops** | **Integer** |  |  |
| **max_duration_minutes** | **Integer** |  |  |
| **url** | **String** | The same page on Kayak. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakExploreDestination.new(
  airport: null,
  city: null,
  city_id: null,
  country: null,
  country_code: null,
  latitude: null,
  longitude: null,
  price: null,
  origin_airport: null,
  departure_date: null,
  return_date: null,
  days: null,
  airline: null,
  stops: null,
  max_duration_minutes: null,
  url: null
)
```

