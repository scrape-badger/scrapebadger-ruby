# ScrapeBadger::KayakFlightSearch

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** | The country site asked. |  |
| **currency** | **String** | The currency of every price, as ISO 4217. |  |
| **trip_type** | **String** |  |  |
| **legs** | [**Array&lt;KayakSearchedLeg&gt;**](KayakSearchedLeg.md) | The directions of the trip, in order. |  |
| **passengers** | [**KayakPassengers**](KayakPassengers.md) | The travelers Kayak searched for. |  |
| **price_basis** | **String** | What &#x60;price&#x60; counts: &#x60;per_person&#x60;, or &#x60;total&#x60; for all travelers, which Kayak uses when a lap infant travels. |  |
| **price_trend** | **String** | Kayak&#39;s advice: buy, wait or undecided; null without one. |  |
| **complete** | **Boolean** | False when Kayak was still adding flights at the time limit (&#x60;max_wait&#x60;). |  |
| **total_results** | **Integer** | Results of the search before filters. |  |
| **filtered_results** | **Integer** | Results left by the filters. |  |
| **page** | **Integer** | The page, from 1. |  |
| **limit** | **Integer** |  |  |
| **price_summary** | [**KayakPriceSummary**](KayakPriceSummary.md) |  |  |
| **flights** | [**Array&lt;KayakFlight&gt;**](KayakFlight.md) |  |  |
| **filters** | [**KayakFlightFilters**](KayakFlightFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. |  |
| **url** | **String** | The same page on Kayak. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakFlightSearch.new(
  market: null,
  currency: null,
  trip_type: null,
  legs: null,
  passengers: null,
  price_basis: null,
  price_trend: null,
  complete: null,
  total_results: null,
  filtered_results: null,
  page: null,
  limit: null,
  price_summary: null,
  flights: null,
  filters: null,
  url: null
)
```

