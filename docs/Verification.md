# ScrapeBadger::Verification

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **verified_user_identity** | **Boolean** |  |  |
| **verified_payment_method** | **Boolean** |  |  |
| **verified_by_google** | **Boolean** |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::Verification.new(
  verified_user_identity: null,
  verified_payment_method: null,
  verified_by_google: null
)
```

