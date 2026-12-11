# ScrapeBadger::ReplyBehavior

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **reply_percentage** | **Float** | Share of negative reviews replied to, 0-100. |  |
| **average_days_to_reply** | **Float** |  |  |
| **negative_reviews_count** | **Integer** |  |  |
| **negative_reviews_with_replies_count** | **Integer** |  |  |
| **last_reply_to_negative_review_at** | **String** |  | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::ReplyBehavior.new(
  reply_percentage: null,
  average_days_to_reply: null,
  negative_reviews_count: null,
  negative_reviews_with_replies_count: null,
  last_reply_to_negative_review_at: null
)
```

