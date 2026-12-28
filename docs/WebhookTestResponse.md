# ScrapeBadger::WebhookTestResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** |  |  |
| **status_code** | **Integer** | HTTP status code from the webhook URL | [optional] |
| **response_time_ms** | **Float** | Round-trip time in milliseconds |  |
| **error** | **String** | Error message if delivery failed | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::WebhookTestResponse.new(
  success: null,
  status_code: null,
  response_time_ms: null,
  error: null
)
```

