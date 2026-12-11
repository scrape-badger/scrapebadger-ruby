# ScrapeBadger::PortalApiRoutersV1TrustpilotSearchResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **query** | **String** |  |  |
| **country** | **String** |  |  |
| **page** | **Integer** |  |  |
| **total_pages** | **Integer** |  |  |
| **total_results** | **Integer** |  |  |
| **has_more** | **Boolean** |  |  |
| **businesses** | [**Array&lt;SearchBusiness&gt;**](SearchBusiness.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::PortalApiRoutersV1TrustpilotSearchResponse.new(
  query: null,
  country: null,
  page: null,
  total_pages: null,
  total_results: null,
  has_more: null,
  businesses: null
)
```

