# ScrapeBadger::AllegroSellerSummary

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **market** | **String** |  |  |
| **seller_id** | **String** |  |  |
| **login** | **String** |  |  |
| **company** | **Boolean** |  |  |
| **super_seller** | **Boolean** |  |  |
| **recommended** | **Integer** |  |  |
| **not_recommended** | **Integer** |  |  |
| **unique_recommended** | **Integer** |  |  |
| **unique_not_recommended** | **Integer** |  |  |
| **recommended_percent** | **Float** |  |  |
| **received** | **Integer** |  |  |
| **removed** | **Integer** |  |  |
| **removed_by_admin** | **Integer** |  |  |
| **removed_by_buyer** | **Integer** |  |  |
| **removed_after_compensation** | **Integer** |  |  |
| **excluded** | **Integer** |  |  |
| **created_at** | **String** |  |  |
| **created_utc** | **Float** |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::AllegroSellerSummary.new(
  market: null,
  seller_id: null,
  login: null,
  company: null,
  super_seller: null,
  recommended: null,
  not_recommended: null,
  unique_recommended: null,
  unique_not_recommended: null,
  recommended_percent: null,
  received: null,
  removed: null,
  removed_by_admin: null,
  removed_by_buyer: null,
  removed_after_compensation: null,
  excluded: null,
  created_at: null,
  created_utc: null
)
```

