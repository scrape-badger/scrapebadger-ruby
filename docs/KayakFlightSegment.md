# ScrapeBadger::KayakFlightSegment

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **airline** | [**KayakAirline**](KayakAirline.md) |  |  |
| **flight_number** | **String** |  |  |
| **operated_by** | **String** |  |  |
| **departure_airport** | [**KayakAirport**](KayakAirport.md) |  |  |
| **arrival_airport** | [**KayakAirport**](KayakAirport.md) |  |  |
| **departure_time** | **String** | Local time of the airport, without an offset. |  |
| **arrival_time** | **String** | Local time of the airport, without an offset. |  |
| **duration_minutes** | **Integer** |  |  |
| **aircraft** | **String** |  |  |
| **overnight** | **Boolean** |  |  |
| **layover_minutes** | **Integer** | The wait before the next segment, null on the last one. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::KayakFlightSegment.new(
  airline: null,
  flight_number: null,
  operated_by: null,
  departure_airport: null,
  arrival_airport: null,
  departure_time: null,
  arrival_time: null,
  duration_minutes: null,
  aircraft: null,
  overnight: null,
  layover_minutes: null
)
```

