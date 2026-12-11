# ScrapeBadger::AppliedFilters

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **languages** | **String** |  |  |
| **stars** | **Array&lt;Integer&gt;** |  |  |
| **date** | **String** |  | [optional] |
| **sort** | **String** |  |  |
| **verified** | **Boolean** |  |  |
| **replies** | **Boolean** |  |  |
| **search** | **String** |  | [optional] |
| **topics** | **Array&lt;String&gt;** |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::AppliedFilters.new(
  languages: null,
  stars: null,
  date: null,
  sort: null,
  verified: null,
  replies: null,
  search: null,
  topics: null
)
```

