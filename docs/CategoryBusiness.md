# ScrapeBadger::CategoryBusiness

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **name** | **String** |  |  |
| **domain** | **String** |  |  |
| **trustpilot_url** | **String** |  |  |
| **website_url** | **String** |  | [optional] |
| **logo_url** | **String** |  | [optional] |
| **trust_score** | **Float** |  | [optional] |
| **stars** | **Float** |  | [optional] |
| **review_count** | **Integer** |  |  |
| **location** | [**Location**](Location.md) |  |  |
| **phone** | **String** |  | [optional] |
| **email** | **String** |  | [optional] |
| **categories** | [**Array&lt;Category&gt;**](Category.md) |  |  |
| **recent_reviews** | [**Array&lt;RecentReview&gt;**](RecentReview.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::CategoryBusiness.new(
  id: null,
  name: null,
  domain: null,
  trustpilot_url: null,
  website_url: null,
  logo_url: null,
  trust_score: null,
  stars: null,
  review_count: null,
  location: null,
  phone: null,
  email: null,
  categories: null,
  recent_reviews: null
)
```

