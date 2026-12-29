# ScrapeBadger::WebPresetSettings

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **engine** | **String** | http is a plain request; browser renders the page. |  |
| **proxy_tier** | **String** | Proxy tier. |  |
| **country** | **String** | ISO 3166-1 alpha-2 proxy country, or null when any works. |  |
| **anti_bot** | **Boolean** | Whether anti-bot bypass is on. |  |
| **credits** | **Integer** | What a plain request with these settings usually costs. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::WebPresetSettings.new(
  engine: null,
  proxy_tier: null,
  country: null,
  anti_bot: null,
  credits: null
)
```

