# ScrapeBadger::AllegroOpinion

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **rating** | **Float** |  |  |
| **body** | **String** |  |  |
| **published_at** | **String** |  |  |
| **published_utc** | **Float** |  |  |
| **feature_mentions** | [**Array&lt;AllegroFeatureMention&gt;**](AllegroFeatureMention.md) |  | [optional] |
| **helpful_percent** | **Float** |  | [optional] |
| **unhelpful_percent** | **Float** |  | [optional] |
| **flags** | **Array&lt;String&gt;** |  |  |
| **translated_body** | **String** |  |  |
| **translated_pros** | **String** |  |  |
| **translated_cons** | **String** |  |  |
| **id** | **String** |  |  |
| **rating_percent** | **Integer** |  |  |
| **pros** | **String** |  |  |
| **cons** | **String** |  |  |
| **language** | **String** |  |  |
| **source** | **String** |  |  |
| **seller** | **String** |  |  |
| **helpful** | **Integer** |  |  |
| **unhelpful** | **Integer** |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::AllegroOpinion.new(
  rating: null,
  body: null,
  published_at: null,
  published_utc: null,
  feature_mentions: null,
  helpful_percent: null,
  unhelpful_percent: null,
  flags: null,
  translated_body: null,
  translated_pros: null,
  translated_cons: null,
  id: null,
  rating_percent: null,
  pros: null,
  cons: null,
  language: null,
  source: null,
  seller: null,
  helpful: null,
  unhelpful: null
)
```

