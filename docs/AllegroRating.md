# ScrapeBadger::AllegroRating

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **translated_comment** | **String** |  | [optional][default to &#39;&#39;] |
| **translation_language** | **String** |  | [optional][default to &#39;&#39;] |
| **seller_reply** | [**AllegroSellerReply**](AllegroSellerReply.md) |  | [optional] |
| **edited_at** | **String** |  | [optional] |
| **edited_utc** | **Float** |  | [optional] |
| **exclusion_code** | **String** |  | [optional][default to &#39;&#39;] |
| **exclusion_description** | **String** |  | [optional][default to &#39;&#39;] |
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
  translated_comment: null,
  translation_language: null,
  seller_reply: null,
  edited_at: null,
  edited_utc: null,
  exclusion_code: null,
  exclusion_description: null,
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

