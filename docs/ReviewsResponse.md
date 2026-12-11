# ScrapeBadger::ReviewsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **business** | [**BusinessRef**](BusinessRef.md) |  |  |
| **reviews** | [**Array&lt;Review&gt;**](Review.md) |  |  |
| **page** | **Integer** |  |  |
| **total_pages** | **Integer** | Pages reachable, at most 10. |  |
| **total_reviews** | **Integer** | Reviews matching the filters. |  |
| **has_more** | **Boolean** |  |  |
| **filters** | [**AppliedFilters**](AppliedFilters.md) | The filters Trustpilot applied. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::ReviewsResponse.new(
  business: null,
  reviews: null,
  page: null,
  total_pages: null,
  total_reviews: null,
  has_more: null,
  filters: null
)
```

