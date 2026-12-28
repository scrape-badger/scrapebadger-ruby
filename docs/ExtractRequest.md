# ScrapeBadger::ExtractRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | The page to fetch. |  |
| **wait_for** | **String** | CSS selector to wait for before capturing (browser render). | [optional] |
| **country** | **String** | Proxy exit country (ISO code). | [optional] |
| **proxy_tier** | **String** | Proxy pool: simple, premium or ultra. | [optional][default to &#39;simple&#39;] |
| **extract_rules** | **Hash&lt;String, Object&gt;** | Field -&gt; CSS/XPath selector, e.g. {\&quot;title\&quot;: \&quot;h1\&quot;, \&quot;links\&quot;: {\&quot;selector\&quot;: \&quot;a::attr(href)\&quot;, \&quot;all\&quot;: true}}. A selector starting with \&quot;/\&quot; or \&quot;(\&quot; is XPath. | [optional] |
| **ai_extract_rules** | **Hash&lt;String, String&gt;** | Field -&gt; description for the AI, e.g. {\&quot;price\&quot;: \&quot;product price\&quot;}. | [optional] |
| **ai_query** | **String** | Freeform question about the page. | [optional] |
| **render_js** | **Boolean** | Render the page in a browser first. | [optional][default to false] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::ExtractRequest.new(
  url: null,
  wait_for: null,
  country: null,
  proxy_tier: null,
  extract_rules: null,
  ai_extract_rules: null,
  ai_query: null,
  render_js: null
)
```

