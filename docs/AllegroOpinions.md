# ScrapeBadger::AllegroOpinions

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** |  |  |
| **total_results** | **Integer** |  |  |
| **total_pages** | **Integer** |  |  |
| **page** | **Integer** |  |  |
| **next_page** | **Integer** |  |  |
| **product_id** | **String** |  |  |
| **reviews** | [**Array&lt;AllegroOpinion&gt;**](AllegroOpinion.md) |  |  |
| **features** | [**Array&lt;AllegroFeature&gt;**](AllegroFeature.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::AllegroOpinions.new(
  market: null,
  total_results: null,
  total_pages: null,
  page: null,
  next_page: null,
  product_id: null,
  reviews: null,
  features: null
)
```

