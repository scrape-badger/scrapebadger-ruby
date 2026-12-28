# ScrapeBadger::GrokBrandVisibilityRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **prompt** | **String** | Buyer or category prompt to send to Grok. |  |
| **brand** | **String** | Brand name to measure. |  |
| **competitors** | **Array&lt;String&gt;** | Competitor brand names. | [optional] |
| **brand_domain** | **String** | Brand domain for citation rank. | [optional] |
| **mode** | **String** | Assistant mode: auto (answers in fast mode), fast, or expert. expert can answer 503 (not billed) asking you to retry with mode&#x3D;fast. | [optional][default to &#39;auto&#39;] |
| **web_search** | **String** | Web and X search mode. | [optional][default to &#39;force&#39;] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::GrokBrandVisibilityRequest.new(
  prompt: null,
  brand: null,
  competitors: null,
  brand_domain: null,
  mode: null,
  web_search: null
)
```

