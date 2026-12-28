# ScrapeBadger::ChatGPTAskRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **prompt** | **String** | The prompt to send to ChatGPT (max 4096 characters). |  |
| **country** | **String** | ISO-3166 alpha-2 country to ask from, e.g. &#39;US&#39;, &#39;GB&#39;, &#39;DE&#39;. | [optional] |
| **web_search** | **String** | auto (let ChatGPT decide) | force (ask it to browse) | off (answer from memory). &#x60;web_search_triggered&#x60; in the response always reports what actually happened. | [optional][default to &#39;auto&#39;] |
| **image_url** | **String** | Public http(s) URL of an image to attach to the prompt. ChatGPT reads it and answers about it. POST also accepts &#x60;image_base64&#x60;. Exactly one of the two. | [optional] |
| **image_base64** | **String** | The picture to attach, base64-encoded, instead of image_url. | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::ChatGPTAskRequest.new(
  prompt: null,
  country: null,
  web_search: null,
  image_url: null,
  image_base64: null
)
```

