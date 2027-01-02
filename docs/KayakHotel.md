# ScrapeBadger::KayakHotel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **hotel_id** | **Integer** |  |  |
| **name** | **String** |  |  |
| **property_type** | **String** |  |  |
| **stars** | **Float** |  |  |
| **rating** | [**KayakRating**](KayakRating.md) |  |  |
| **price_per_night** | **Float** | Price of a night, before taxes. |  |
| **total_price** | **Float** | Price of the whole stay, with taxes and fees. |  |
| **highest_price_per_night** | **Float** | The highest price Kayak has seen for this hotel, null when it has none. |  |
| **savings_percent** | **Float** | How far Kayak says the price is below the usual one, null when it is not. |  |
| **currency** | **String** | The currency of every price, as ISO 4217. |  |
| **latitude** | **Float** |  |  |
| **longitude** | **Float** |  |  |
| **city** | **String** |  |  |
| **neighborhood** | **String** |  |  |
| **distance** | **String** | Distance as the site writes it. |  |
| **brand** | **String** |  |  |
| **phone** | **String** |  |  |
| **website_url** | **String** |  |  |
| **description** | **String** |  |  |
| **amenities** | [**Array&lt;KayakNamedCode&gt;**](KayakNamedCode.md) |  |  |
| **images** | **Array&lt;String&gt;** |  |  |
| **offers_count** | **Integer** | How many offers there are in all. |  |
| **offers** | [**Array&lt;KayakHotelOffer&gt;**](KayakHotelOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. |  |
| **url** | **String** | The same page on Kayak. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakHotel.new(
  hotel_id: null,
  name: null,
  property_type: null,
  stars: null,
  rating: null,
  price_per_night: null,
  total_price: null,
  highest_price_per_night: null,
  savings_percent: null,
  currency: null,
  latitude: null,
  longitude: null,
  city: null,
  neighborhood: null,
  distance: null,
  brand: null,
  phone: null,
  website_url: null,
  description: null,
  amenities: null,
  images: null,
  offers_count: null,
  offers: null,
  url: null
)
```

