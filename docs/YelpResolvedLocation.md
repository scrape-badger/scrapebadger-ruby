# ScrapeBadger::YelpResolvedLocation

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **city** | **String** |  | [optional] |
| **state** | **String** |  | [optional] |
| **country** | **String** |  | [optional] |
| **latitude** | **Float** | Search centre, not a business. | [optional] |
| **longitude** | **Float** |  | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::YelpResolvedLocation.new(
  city: null,
  state: null,
  country: null,
  latitude: null,
  longitude: null
)
```

