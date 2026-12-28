# ScrapeBadger::GitHubNamedLink

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  |  |
| **link** | **String** |  |  |
| **repository_count** | **Integer** | Star lists only: how many repositories the list holds. | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::GitHubNamedLink.new(
  name: null,
  link: null,
  repository_count: null
)
```

