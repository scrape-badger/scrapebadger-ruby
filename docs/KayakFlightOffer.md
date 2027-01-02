# ScrapeBadger::KayakFlightOffer

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **provider** | **String** |  |  |
| **provider_code** | **String** |  |  |
| **price** | **Float** |  |  |
| **total_price** | **Float** | Price for all travelers. |  |
| **cabin** | **String** |  |  |
| **carry_on_bag** | [**KayakBagAllowance**](KayakBagAllowance.md) |  |  |
| **checked_bag** | [**KayakBagAllowance**](KayakBagAllowance.md) |  |  |
| **changes** | **String** | Included, fee, not_allowed or unknown. |  |
| **free_cancellation** | **Boolean** |  |  |
| **book_direct** | **Boolean** | The provider is the airline or the hotel itself. |  |
| **seats_remaining** | **Integer** |  |  |
| **separate_tickets** | **Boolean** | The offer is several tickets. |  |
| **booking_url** | **String** |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakFlightOffer.new(
  provider: null,
  provider_code: null,
  price: null,
  total_price: null,
  cabin: null,
  carry_on_bag: null,
  checked_bag: null,
  changes: null,
  free_cancellation: null,
  book_direct: null,
  seats_remaining: null,
  separate_tickets: null,
  booking_url: null
)
```

