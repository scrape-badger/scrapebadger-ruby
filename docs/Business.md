# ScrapeBadger::Business

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Trustpilot business unit id. |  |
| **name** | **String** |  |  |
| **domain** | **String** | The name to pass to the other endpoints. |  |
| **trustpilot_url** | **String** |  |  |
| **website_url** | **String** |  | [optional] |
| **logo_url** | **String** |  | [optional] |
| **trust_score** | **Float** | TrustScore, 1.0-5.0. | [optional] |
| **stars** | **Float** | Star rating shown, in half stars. | [optional] |
| **review_count** | **Integer** |  |  |
| **review_count_last_12_months** | **Integer** |  | [optional] |
| **rating_distribution** | [**RatingDistribution**](RatingDistribution.md) |  | [optional] |
| **categories** | [**Array&lt;Category&gt;**](Category.md) |  |  |
| **category_path** | [**Array&lt;CategoryLevel&gt;**](CategoryLevel.md) | The primary category&#39;s path, top level first. |  |
| **country_code** | **String** |  | [optional] |
| **is_claimed** | **Boolean** |  |  |
| **claimed_at** | **String** |  | [optional] |
| **is_closed** | **Boolean** |  |  |
| **is_temporarily_closed** | **Boolean** |  |  |
| **is_collecting_reviews** | **Boolean** |  |  |
| **verification** | [**Verification**](Verification.md) |  |  |
| **reply_behavior** | [**ReplyBehavior**](ReplyBehavior.md) |  | [optional] |
| **contact** | [**Contact**](Contact.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::Business.new(
  id: null,
  name: null,
  domain: null,
  trustpilot_url: null,
  website_url: null,
  logo_url: null,
  trust_score: null,
  stars: null,
  review_count: null,
  review_count_last_12_months: null,
  rating_distribution: null,
  categories: null,
  category_path: null,
  country_code: null,
  is_claimed: null,
  claimed_at: null,
  is_closed: null,
  is_temporarily_closed: null,
  is_collecting_reviews: null,
  verification: null,
  reply_behavior: null,
  contact: null
)
```

