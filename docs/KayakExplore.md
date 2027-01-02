# ScrapeBadger::KayakExplore

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** | The country site asked. |  |
| **currency** | **String** | The currency of every price, as ISO 4217. |  |
| **origin** | **String** |  |  |
| **total_results** | **Integer** | Results of the search before filters. |  |
| **destinations** | [**Array&lt;KayakExploreDestination&gt;**](KayakExploreDestination.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakExplore.new(
  market: null,
  currency: null,
  origin: null,
  total_results: null,
  destinations: null
)
```

