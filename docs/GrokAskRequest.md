# ScrapeBadger::GrokAskRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **prompt** | **String** | Prompt to send to Grok (max 4000 characters). |  |
| **conversation_id** | **String** | The &#x60;conversation_id&#x60; of an earlier answer, to continue that conversation. | [optional] |
| **mode** | **String** | Assistant mode: auto (answers in fast mode), fast, or expert. expert can answer 503 (not billed) asking you to retry with mode&#x3D;fast. | [optional][default to &#39;auto&#39;] |
| **web_search** | **String** | Web and X search: auto, force, or off. | [optional][default to &#39;auto&#39;] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::GrokAskRequest.new(
  prompt: null,
  conversation_id: null,
  mode: null,
  web_search: null
)
```

