# ScrapeBadger::KayakFlightLeg

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **departure_airport** | [**KayakAirport**](KayakAirport.md) |  |  |
| **arrival_airport** | [**KayakAirport**](KayakAirport.md) |  |  |
| **departure_time** | **String** | Local time of the airport, without an offset. |  |
| **arrival_time** | **String** | Local time of the airport, without an offset. |  |
| **duration_minutes** | **Integer** |  |  |
| **stops** | **Integer** |  |  |
| **segments** | [**Array&lt;KayakFlightSegment&gt;**](KayakFlightSegment.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakFlightLeg.new(
  departure_airport: null,
  arrival_airport: null,
  departure_time: null,
  arrival_time: null,
  duration_minutes: null,
  stops: null,
  segments: null
)
```

