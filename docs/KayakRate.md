# ScrapeBadger::KayakRate

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **provider** | **String** |  |  |
| **provider_code** | **String** |  |  |
| **price_per_night** | **Float** | Price of a night, before taxes. |  |
| **total_price** | **Float** |  |  |
| **freebies** | [**Array&lt;KayakNamedCode&gt;**](KayakNamedCode.md) |  |  |
| **book_direct** | **Boolean** | The provider is the airline or the hotel itself. |  |
| **sign_in_required** | **Boolean** | SignInRequired: Kayak shows this price to its members only. |  |
| **booking_url** | **String** |  |  |
| **room** | **String** |  |  |
| **beds** | [**Array&lt;KayakBed&gt;**](KayakBed.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakRate.new(
  provider: null,
  provider_code: null,
  price_per_night: null,
  total_price: null,
  freebies: null,
  book_direct: null,
  sign_in_required: null,
  booking_url: null,
  room: null,
  beds: null
)
```

