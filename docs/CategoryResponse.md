# ScrapeBadger::CategoryResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **category** | [**CategoryInfo**](CategoryInfo.md) |  |  |
| **country** | **String** |  |  |
| **page** | **Integer** |  |  |
| **total_pages** | **Integer** |  |  |
| **total_results** | **Integer** |  |  |
| **has_more** | **Boolean** |  |  |
| **businesses** | [**Array&lt;CategoryBusiness&gt;**](CategoryBusiness.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::CategoryResponse.new(
  category: null,
  country: null,
  page: null,
  total_pages: null,
  total_results: null,
  has_more: null,
  businesses: null
)
```

