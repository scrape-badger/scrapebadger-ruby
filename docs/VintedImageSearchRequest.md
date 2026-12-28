# ScrapeBadger::VintedImageSearchRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **image_url** | **String** | Public HTTP(S) image URL. Supply exactly one of image_url or image_base64. | [optional] |
| **image_base64** | **String** | JPEG, PNG or WebP, at most 5 MiB decoded. Bare base64 or a data:image/...;base64 URL. | [optional] |
| **market** | **String** | Vinted market code; uk aliases gb | [optional][default to &#39;fr&#39;] |
| **page** | **Integer** |  | [optional][default to 1] |
| **per_page** | **Integer** |  | [optional][default to 20] |
| **price_from** | **Float** |  | [optional] |
| **price_to** | **Float** |  | [optional] |
| **brand_ids** | **String** | Comma-separated brand IDs | [optional] |
| **catalog_ids** | **String** | Comma-separated category IDs | [optional] |
| **color_ids** | **String** | Comma-separated color IDs | [optional] |
| **size_ids** | **String** | Comma-separated size IDs | [optional] |
| **material_ids** | **String** | Comma-separated material IDs | [optional] |
| **status_ids** | **String** | Comma-separated condition IDs | [optional] |
| **time** | **Integer** | Pagination time from the preceding page | [optional] |
| **search_session_id** | **String** | Reuse across pages of one search | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::VintedImageSearchRequest.new(
  image_url: null,
  image_base64: null,
  market: null,
  page: null,
  per_page: null,
  price_from: null,
  price_to: null,
  brand_ids: null,
  catalog_ids: null,
  color_ids: null,
  size_ids: null,
  material_ids: null,
  status_ids: null,
  time: null,
  search_session_id: null
)
```

