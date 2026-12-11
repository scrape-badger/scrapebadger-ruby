# ScrapeBadger::CategoryInfo

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **name** | **String** |  |  |
| **parent_id** | **String** |  | [optional] |
| **business_count** | **Integer** |  | [optional] |
| **subcategories** | [**Array&lt;CategoryLevel&gt;**](CategoryLevel.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::CategoryInfo.new(
  id: null,
  name: null,
  parent_id: null,
  business_count: null,
  subcategories: null
)
```

