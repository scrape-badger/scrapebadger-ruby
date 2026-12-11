# ScrapeBadger::SearchBusiness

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
| **country_code** | **String** |  | [optional] |
| **is_verified** | **Boolean** |  |  |
| **categories** | [**Array&lt;Category&gt;**](Category.md) |  |  |
| **address** | [**Address**](Address.md) |  |  |
| **phone** | **String** |  | [optional] |
| **email** | **String** |  | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::SearchBusiness.new(
  id: null,
  name: null,
  domain: null,
  trustpilot_url: null,
  website_url: null,
  logo_url: null,
  trust_score: null,
  stars: null,
  review_count: null,
  country_code: null,
  is_verified: null,
  categories: null,
  address: null,
  phone: null,
  email: null
)
```

