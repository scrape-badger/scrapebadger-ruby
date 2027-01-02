# ScrapeBadger::KayakCarSearch

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** | The country site asked. |  |
| **currency** | **String** | The currency of every price, as ISO 4217. |  |
| **pick_up** | [**KayakPlaceRef**](KayakPlaceRef.md) |  |  |
| **drop_off** | [**KayakPlaceRef**](KayakPlaceRef.md) |  |  |
| **pick_up_at** | **String** |  |  |
| **drop_off_at** | **String** |  |  |
| **days** | **Integer** | Days of the rental. |  |
| **complete** | **Boolean** |  |  |
| **total_results** | **Integer** | Results of the search before filters. |  |
| **filtered_results** | **Integer** | Results left by the filters. |  |
| **page** | **Integer** | The page, from 1. |  |
| **limit** | **Integer** |  |  |
| **cars** | [**Array&lt;KayakCar&gt;**](KayakCar.md) |  |  |
| **filters** | [**KayakCarFilters**](KayakCarFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. |  |
| **url** | **String** | The same page on Kayak. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakCarSearch.new(
  market: null,
  currency: null,
  pick_up: null,
  drop_off: null,
  pick_up_at: null,
  drop_off_at: null,
  days: null,
  complete: null,
  total_results: null,
  filtered_results: null,
  page: null,
  limit: null,
  cars: null,
  filters: null,
  url: null
)
```

