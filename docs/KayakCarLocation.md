# ScrapeBadger::KayakCarLocation

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  |  |
| **address** | **String** |  |  |
| **city** | **String** |  |  |
| **airport_code** | **String** |  |  |
| **latitude** | **Float** |  |  |
| **longitude** | **Float** |  |  |
| **distance** | **String** | Distance as the site writes it. |  |
| **rating** | [**KayakRating**](KayakRating.md) | The desk&#39;s score out of 10. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakCarLocation.new(
  name: null,
  address: null,
  city: null,
  airport_code: null,
  latitude: null,
  longitude: null,
  distance: null,
  rating: null
)
```

