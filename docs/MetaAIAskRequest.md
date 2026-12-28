# ScrapeBadger::MetaAIAskRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **prompt** | **String** | The prompt to send to Meta AI (max 4000 characters). |  |
| **country** | **String** | ISO-3166 alpha-2 country to ask from, e.g. &#39;US&#39;, &#39;GB&#39;, &#39;DE&#39;. | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::MetaAIAskRequest.new(
  prompt: null,
  country: null
)
```

