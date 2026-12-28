# ScrapeBadger::ChatGPTBrandVisibilityRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **prompt** | **String** | The prompt to ask ChatGPT. |  |
| **brand** | **String** | Brand name to look for in the answer. |  |
| **domain** | **String** | Brand domain, for citation matching. | [optional] |
| **aliases** | **Array&lt;String&gt;** | Other names of the brand to count as mentions. | [optional] |
| **competitors** | **Array&lt;String&gt;** | Competitor brand names to compare with. | [optional] |
| **country** | **String** | ISO-3166 alpha-2 country to ask from. | [optional] |
| **web_search** | **String** | auto | force | off | [optional][default to &#39;force&#39;] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::ChatGPTBrandVisibilityRequest.new(
  prompt: null,
  brand: null,
  domain: null,
  aliases: null,
  competitors: null,
  country: null,
  web_search: null
)
```

