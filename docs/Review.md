# ScrapeBadger::Review

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **url** | **String** |  |  |
| **title** | **String** |  | [optional] |
| **text** | **String** |  |  |
| **rating** | **Integer** |  |  |
| **language** | **String** |  | [optional] |
| **published_at** | **String** |  | [optional] |
| **experienced_at** | **String** |  | [optional] |
| **updated_at** | **String** |  | [optional] |
| **likes** | **Integer** |  |  |
| **source** | **String** |  | [optional] |
| **is_verified** | **Boolean** |  |  |
| **verification_level** | **String** |  | [optional] |
| **verification_source** | **String** |  | [optional] |
| **consumer** | [**Consumer**](Consumer.md) |  |  |
| **reply** | [**Reply**](Reply.md) |  | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::Review.new(
  id: null,
  url: null,
  title: null,
  text: null,
  rating: null,
  language: null,
  published_at: null,
  experienced_at: null,
  updated_at: null,
  likes: null,
  source: null,
  is_verified: null,
  verification_level: null,
  verification_source: null,
  consumer: null,
  reply: null
)
```

