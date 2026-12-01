# ScrapeBadger::BravePagedResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **query** | **String** |  |  |
| **country** | **String** |  |  |
| **ui_language** | **String** |  |  |
| **safe_search** | **String** |  |  |
| **result_count** | **Integer** |  |  |
| **results** | [**Array&lt;BraveResult&gt;**](BraveResult.md) |  |  |
| **query_info** | **Hash&lt;String, Object&gt;** | How Brave read the query (original and altered query, spellcheck, related queries, operators, safesearch) and the &#x60;applied_preferences&#x60;. |  |
| **source_url** | **String** | The Brave Search results page for the same request. |  |
| **fetched_at** | **String** |  |  |
| **fetched_utc** | **Float** |  |  |
| **page** | **Integer** |  |  |
| **has_next** | **Boolean** |  |  |
| **next_page** | [**NextPage**](NextPage.md) |  | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::BravePagedResponse.new(
  query: null,
  country: null,
  ui_language: null,
  safe_search: null,
  result_count: null,
  results: null,
  query_info: null,
  source_url: null,
  fetched_at: null,
  fetched_utc: null,
  page: null,
  has_next: null,
  next_page: null
)
```

