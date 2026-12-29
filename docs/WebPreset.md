# ScrapeBadger::WebPreset

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **host** | **String** | The host the preset is for. |  |
| **mode** | **String** | none: no preset. recommended: your own parameters win over it. enforced: the settings in locked always apply. |  |
| **locked** | **Array&lt;String&gt;** | The groups of settings a request cannot change on this host. |  |
| **preset** | [**WebPresetSettings**](WebPresetSettings.md) | The recommended settings, or null when there is no preset. |  |
| **rendering** | [**WebPresetSettings**](WebPresetSettings.md) | What a request that renders runs on instead, on a host whose preset is a plain request; null when nothing special is known. | [optional] |
| **success_rate** | **Float** | Share of recent requests with this preset that returned the page (0 to 1), or null when there were too few. |  |
| **requests** | **Integer** | How many recent requests success_rate is over; 0 when it is null. |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::WebPreset.new(
  host: null,
  mode: null,
  locked: null,
  preset: null,
  rendering: null,
  success_rate: null,
  requests: null
)
```

