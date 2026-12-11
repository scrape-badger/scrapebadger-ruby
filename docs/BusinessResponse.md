# ScrapeBadger::BusinessResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **business** | [**Business**](Business.md) |  |  |
| **ai_summary** | [**AISummary**](AISummary.md) |  | [optional] |
| **topics** | [**Array&lt;Topic&gt;**](Topic.md) |  |  |
| **review_languages** | [**Array&lt;Language&gt;**](Language.md) |  |  |
| **similar_businesses** | [**Array&lt;SimilarBusiness&gt;**](SimilarBusiness.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::BusinessResponse.new(
  business: null,
  ai_summary: null,
  topics: null,
  review_languages: null,
  similar_businesses: null
)
```

