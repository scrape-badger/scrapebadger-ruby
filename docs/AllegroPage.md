# ScrapeBadger::AllegroPage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **suggested_category_path** | [**Array&lt;AllegroCategoryNode&gt;**](AllegroCategoryNode.md) | Localized suggested category hierarchy, from root to leaf. | [optional] |
| **search_phrase** | **String** |  |  |
| **order** | **String** |  |  |
| **available_count** | **Integer** |  |  |
| **products_count** | **Integer** |  |  |
| **applied_filters_count** | **Integer** |  |  |
| **products_listing** | **Boolean** |  |  |
| **result_set_too_large** | **Boolean** |  |  |
| **market** | **String** |  |  |
| **page** | **Integer** |  |  |
| **total_results** | **Integer** |  |  |
| **total_pages** | **Integer** |  |  |
| **next_page** | **Integer** |  |  |
| **items** | [**Array&lt;AllegroItem&gt;**](AllegroItem.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::AllegroPage.new(
  suggested_category_path: null,
  search_phrase: null,
  order: null,
  available_count: null,
  products_count: null,
  applied_filters_count: null,
  products_listing: null,
  result_set_too_large: null,
  market: null,
  page: null,
  total_results: null,
  total_pages: null,
  next_page: null,
  items: null
)
```

