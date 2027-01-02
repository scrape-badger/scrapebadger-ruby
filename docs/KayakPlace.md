# ScrapeBadger::KayakPlace

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **place_id** | **String** | PlaceID names the place in the hotel and car searches, such as city:28501. |  |
| **type** | **String** |  |  |
| **name** | **String** |  |  |
| **display_name** | **String** |  |  |
| **airport_code** | **String** |  |  |
| **city_id** | **String** |  |  |
| **city** | **String** |  |  |
| **region** | **String** |  |  |
| **country** | **String** |  |  |
| **country_code** | **String** |  |  |
| **latitude** | **Float** |  |  |
| **longitude** | **Float** |  |  |
| **timezone** | **String** | IANA time zone. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakPlace.new(
  place_id: null,
  type: null,
  name: null,
  display_name: null,
  airport_code: null,
  city_id: null,
  city: null,
  region: null,
  country: null,
  country_code: null,
  latitude: null,
  longitude: null,
  timezone: null
)
```

