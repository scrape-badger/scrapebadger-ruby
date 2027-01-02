# ScrapeBadger::KayakCarOffer

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **provider** | **String** |  |  |
| **provider_code** | **String** |  |  |
| **price_per_day** | **Float** |  |  |
| **total_price** | **Float** |  |  |
| **payment_type** | **String** |  |  |
| **free_cancellation** | **Boolean** |  |  |
| **cancellation** | **String** |  |  |
| **mileage** | **String** |  |  |
| **fuel_policy** | **String** |  |  |
| **deposit** | **Float** | The deposit asked at the desk. |  |
| **booking_url** | **String** |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakCarOffer.new(
  provider: null,
  provider_code: null,
  price_per_day: null,
  total_price: null,
  payment_type: null,
  free_cancellation: null,
  cancellation: null,
  mileage: null,
  fuel_policy: null,
  deposit: null,
  booking_url: null
)
```

