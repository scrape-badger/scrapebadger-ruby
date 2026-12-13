# ScrapeBadger::AllegroRating

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **recommended** | **Boolean** |  |  |
| **comment** | **String** |  |  |
| **language** | **String** |  |  |
| **rated_again** | **Boolean** |  |  |
| **excluded** | **Boolean** |  |  |
| **reasons** | **Array&lt;String&gt;** |  |  |
| **offers** | [**Array&lt;AllegroRatedOffer&gt;**](AllegroRatedOffer.md) |  |  |
| **created_at** | **String** |  |  |
| **created_utc** | **Float** |  |  |
| **updated_at** | **String** |  |  |
| **updated_utc** | **Float** |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::AllegroRating.new(
  id: null,
  recommended: null,
  comment: null,
  language: null,
  rated_again: null,
  excluded: null,
  reasons: null,
  offers: null,
  created_at: null,
  created_utc: null,
  updated_at: null,
  updated_utc: null
)
```

