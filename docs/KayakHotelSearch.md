# ScrapeBadger::KayakHotelSearch

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** | The country site asked. |  |
| **currency** | **String** | The currency of every price, as ISO 4217. |  |
| **destination** | [**KayakPlaceRef**](KayakPlaceRef.md) |  |  |
| **check_in** | **String** |  |  |
| **check_out** | **String** |  |  |
| **nights** | **Integer** | Nights of the stay. |  |
| **complete** | **Boolean** |  |  |
| **total_results** | **Integer** | Results of the search before filters. |  |
| **filtered_results** | **Integer** | Results left by the filters. |  |
| **page** | **Integer** | The page, from 1. |  |
| **hotels** | [**Array&lt;KayakHotel&gt;**](KayakHotel.md) |  |  |
| **filters** | [**KayakHotelFilters**](KayakHotelFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. |  |
| **url** | **String** | The same page on Kayak. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakHotelSearch.new(
  market: null,
  currency: null,
  destination: null,
  check_in: null,
  check_out: null,
  nights: null,
  complete: null,
  total_results: null,
  filtered_results: null,
  page: null,
  hotels: null,
  filters: null,
  url: null
)
```

