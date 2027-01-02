# ScrapeBadger::KayakReviewSummary

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **score** | **Float** |  |  |
| **total_reviews** | **Integer** |  |  |
| **travelers** | [**KayakTravelerCounts**](KayakTravelerCounts.md) |  |  |
| **pros** | [**Array&lt;KayakCountedText&gt;**](KayakCountedText.md) |  |  |
| **cons** | [**Array&lt;KayakCountedText&gt;**](KayakCountedText.md) |  |  |
| **topics** | [**Array&lt;KayakCountedText&gt;**](KayakCountedText.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakReviewSummary.new(
  score: null,
  total_reviews: null,
  travelers: null,
  pros: null,
  cons: null,
  topics: null
)
```

