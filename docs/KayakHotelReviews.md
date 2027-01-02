# ScrapeBadger::KayakHotelReviews

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** | The country site asked. |  |
| **hotel_id** | **Integer** |  |  |
| **total_results** | **Integer** | Results of the search before filters. |  |
| **page** | **Integer** | The page, from 1. |  |
| **has_more** | **Boolean** | There is a next page. |  |
| **summary** | [**KayakReviewSummary**](KayakReviewSummary.md) | Comes with the first page. |  |
| **reviews** | [**Array&lt;KayakReview&gt;**](KayakReview.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakHotelReviews.new(
  market: null,
  hotel_id: null,
  total_results: null,
  page: null,
  has_more: null,
  summary: null,
  reviews: null
)
```

