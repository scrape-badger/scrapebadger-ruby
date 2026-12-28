# ScrapeBadger::GeminiAskRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **prompt** | **String** | The prompt to send to Gemini (max 4096 characters). |  |
| **country** | **String** | ISO-3166 alpha-2 country to ask from, e.g. &#39;US&#39;, &#39;GB&#39;, &#39;DE&#39;. | [optional] |
| **web_search** | **String** | auto (let Gemini decide) | force (ask it to browse) | off (answer from memory). &#x60;web_search_triggered&#x60; in the response always reports what actually happened. | [optional][default to &#39;auto&#39;] |
| **image_url** | **String** | UNAVAILABLE: Gemini does not answer image questions through this API, so this returns 422 immediately (not billed). Use /v1/chatgpt/ask for image input. | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::GeminiAskRequest.new(
  prompt: null,
  country: null,
  web_search: null,
  image_url: null
)
```

