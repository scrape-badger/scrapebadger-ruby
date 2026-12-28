# ScrapeBadger::GoogleResolveResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **results** | [**Array&lt;GoogleResolveRow&gt;**](GoogleResolveRow.md) | One row for each result sent, in the order sent. |  |
| **retry_after_seconds** | **Integer** | The smallest &#x60;retry_after_seconds&#x60; among the rows that are not ready. Null when every row is resolved or failed. | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::GoogleResolveResponse.new(
  results: null,
  retry_after_seconds: null
)
```

