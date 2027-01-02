# ScrapeBadger::KayakFlight

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **price** | **Float** | Price of the best offer, counted as &#x60;price_basis&#x60; of the search says. |  |
| **total_price** | **Float** | Price for all travelers. |  |
| **currency** | **String** | The currency of every price, as ISO 4217. |  |
| **is_best** | **Boolean** |  |  |
| **is_cheapest** | **Boolean** |  |  |
| **duration_minutes** | **Integer** |  |  |
| **self_transfer** | **Boolean** | Connecting flights are on separate bookings, so baggage has to be checked in again. |  |
| **legs** | [**Array&lt;KayakFlightLeg&gt;**](KayakFlightLeg.md) | The directions of the trip, in order. |  |
| **offers_count** | **Integer** | How many offers there are in all. |  |
| **offers** | [**Array&lt;KayakFlightOffer&gt;**](KayakFlightOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. |  |
| **url** | **String** | The same page on Kayak. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakFlight.new(
  id: null,
  price: null,
  total_price: null,
  currency: null,
  is_best: null,
  is_cheapest: null,
  duration_minutes: null,
  self_transfer: null,
  legs: null,
  offers_count: null,
  offers: null,
  url: null
)
```

