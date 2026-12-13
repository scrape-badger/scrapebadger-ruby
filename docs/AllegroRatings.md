# ScrapeBadger::AllegroRatings

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** |  |  |
| **total_results** | **Integer** |  |  |
| **total_pages** | **Integer** |  |  |
| **page** | **Integer** |  |  |
| **next_page** | **Integer** |  |  |
| **seller_id** | **String** |  |  |
| **ratings** | [**Array&lt;AllegroRating&gt;**](AllegroRating.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::AllegroRatings.new(
  market: null,
  total_results: null,
  total_pages: null,
  page: null,
  next_page: null,
  seller_id: null,
  ratings: null
)
```

