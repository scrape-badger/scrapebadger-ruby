# ScrapeBadger::KayakBagAllowance

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | Included, fee, not_allowed or unknown. |  |
| **price** | **Float** | The fee for the first bag, null without one. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakBagAllowance.new(
  status: null,
  price: null
)
```

