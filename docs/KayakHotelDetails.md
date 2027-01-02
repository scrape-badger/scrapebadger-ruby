# ScrapeBadger::KayakHotelDetails

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** | The country site asked. |  |
| **hotel_id** | **Integer** |  |  |
| **name** | **String** |  |  |
| **local_name** | **String** |  |  |
| **property_type** | **String** |  |  |
| **stars** | **Float** |  |  |
| **address** | **String** |  |  |
| **city** | **String** |  |  |
| **neighborhood** | **String** |  |  |
| **country_code** | **String** |  |  |
| **latitude** | **Float** |  |  |
| **longitude** | **Float** |  |  |
| **phone** | **String** |  |  |
| **check_in_time** | **String** |  |  |
| **check_out_time** | **String** |  |  |
| **description** | **String** |  |  |
| **policies** | [**Array&lt;KayakPolicy&gt;**](KayakPolicy.md) |  |  |
| **top_amenities** | [**Array&lt;KayakNamedCode&gt;**](KayakNamedCode.md) |  |  |
| **amenity_groups** | [**Array&lt;KayakAmenityGroup&gt;**](KayakAmenityGroup.md) |  |  |
| **photos** | [**Array&lt;KayakPhoto&gt;**](KayakPhoto.md) |  |  |
| **top_landmarks** | [**Array&lt;KayakNearbyPlace&gt;**](KayakNearbyPlace.md) |  |  |
| **nearby_landmarks** | [**Array&lt;KayakNearbyPlace&gt;**](KayakNearbyPlace.md) |  |  |
| **nearby_transport** | [**Array&lt;KayakNearbyPlace&gt;**](KayakNearbyPlace.md) |  |  |
| **airports** | [**Array&lt;KayakNearbyPlace&gt;**](KayakNearbyPlace.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakHotelDetails.new(
  market: null,
  hotel_id: null,
  name: null,
  local_name: null,
  property_type: null,
  stars: null,
  address: null,
  city: null,
  neighborhood: null,
  country_code: null,
  latitude: null,
  longitude: null,
  phone: null,
  check_in_time: null,
  check_out_time: null,
  description: null,
  policies: null,
  top_amenities: null,
  amenity_groups: null,
  photos: null,
  top_landmarks: null,
  nearby_landmarks: null,
  nearby_transport: null,
  airports: null
)
```

