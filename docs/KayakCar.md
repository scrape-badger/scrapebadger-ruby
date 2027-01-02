# ScrapeBadger::KayakCar

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **name** | **String** |  |  |
| **_class** | **String** |  |  |
| **class_code** | **String** |  |  |
| **sipp_code** | **String** | The rental class as an ACRISS code. |  |
| **price_per_day** | **Float** |  |  |
| **total_price** | **Float** |  |  |
| **currency** | **String** | The currency of every price, as ISO 4217. |  |
| **agency** | [**KayakNamedCode**](KayakNamedCode.md) |  |  |
| **seats** | **Integer** |  |  |
| **bags** | **Integer** |  |  |
| **doors** | **Integer** |  |  |
| **transmission** | **String** |  |  |
| **air_conditioning** | **Boolean** |  |  |
| **fuel_type** | **String** |  |  |
| **image_url** | **String** |  |  |
| **pick_up** | [**KayakCarLocation**](KayakCarLocation.md) |  |  |
| **drop_off** | [**KayakCarLocation**](KayakCarLocation.md) |  |  |
| **offers_count** | **Integer** | How many offers there are in all. |  |
| **offers** | [**Array&lt;KayakCarOffer&gt;**](KayakCarOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakCar.new(
  id: null,
  name: null,
  _class: null,
  class_code: null,
  sipp_code: null,
  price_per_day: null,
  total_price: null,
  currency: null,
  agency: null,
  seats: null,
  bags: null,
  doors: null,
  transmission: null,
  air_conditioning: null,
  fuel_type: null,
  image_url: null,
  pick_up: null,
  drop_off: null,
  offers_count: null,
  offers: null
)
```

