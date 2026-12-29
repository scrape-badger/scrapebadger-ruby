# ScrapeBadger::WebScrapeRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | The URL to scrape. Must be a valid HTTP or HTTPS URL. |  |
| **method** | **String** | HTTP method. POST/PUT/PATCH require request_body. Default: GET. | [optional] |
| **request_body** | **String** | Raw body for POST/PUT/PATCH, as a string. There is no form_data parameter — set content_type to match. | [optional] |
| **content_type** | **String** | Content-Type for request_body. Defaults to application/json when a body is present. | [optional] |
| **proxy_tier** | **String** | Proxy pool to route through: simple &#x3D; standard shared pool (cheapest, fewest guarantees about IP type), premium &#x3D; residential IPs, ultra &#x3D; residential IPs from our highest-trust providers. Its surcharge is added to EVERY request: simple +1, premium +3, ultra +8 credits. Default: simple. | [optional] |
| **eval_js** | **String** | JavaScript evaluated in the loaded page after navigation and waits; its return value replaces the page HTML in content. Browser engines only. Blocking is judged on the page as the script left it (a challenge page is a 422 blocking_page_detected); with wait_for set it runs only once the selector appeared; one that does not finish in the time the render has left fails with 422 eval_js_timeout. Nothing is charged for any of these. Use it to read what the HTML does not carry, e.g. document.cookie (non-HttpOnly cookies only, and anti-bot cookies are bound to the IP and TLS fingerprint that minted them). | [optional] |
| **engine** | **String** | Scraping engine tier to use. Default: auto. | [optional] |
| **format** | **String** | Output format for the scraped content. Default: html. | [optional] |
| **render_js** | **Boolean** | Render the page in a browser. Default: false. | [optional][default to false] |
| **wait_for** | **String** | CSS selector or XPath to wait for before extracting. | [optional] |
| **wait_timeout** | **Integer** | Max wait time in ms for wait_for selector. Default: 30000. | [optional] |
| **wait_after_load** | **Integer** | Additional ms to wait after page load. | [optional] |
| **js_scenario** | **Array&lt;Hash&lt;String, Object&gt;&gt;** | Browser actions to perform before extracting. | [optional] |
| **session_id** | **String** | Your name for a browsing session: requests with the same session_id share one exit IP, fingerprint, cookies and browser storage. Scoped to your API key; lasts 30 minutes after its last successful request; a blocked IP moves the session to a new one. | [optional] |
| **retry_count** | **Integer** | Max retry attempts on blocking detection. Default: 3. | [optional] |
| **retry_on_block** | **Boolean** | Auto-retry on blocking page detection. Default: true. | [optional][default to true] |
| **country** | **String** | ISO 3166-1 alpha-2 country code for the proxy exit; the request goes out from an IP in that country (default US). Any alpha-2 code is accepted, with no allow-list. Targeting is country-level, not city-level. If no exit is available in that country the scrape fails (HTTP 200, success&#x3D;false, error&#x3D;fetch_failed) and is not billed; it never falls back to another country. A host whose preset enforces a country keeps it; the response&#39;s preset.used.country is the country used. Measured coverage per proxy tier: https://docs.scrapebadger.com/web-scraping/proxy-countries | [optional] |
| **custom_headers** | **Hash&lt;String, String&gt;** | Additional HTTP headers for the target request. | [optional] |
| **screenshot** | **Boolean** | Capture a full-page PNG screenshot. Default: false. | [optional][default to false] |
| **video** | **Boolean** | Record browser session as animated GIF. No extra charge. Default: false. | [optional][default to false] |
| **anti_bot** | **Boolean** | Attempt anti-bot bypass when blocking detected. Default: false. | [optional][default to false] |
| **escalate** | **Boolean** | Allow auto-escalation to stronger engines. Default: false. | [optional][default to false] |
| **max_cost** | **Integer** | Maximum credits budget for this request. | [optional] |
| **ai_extract** | **Boolean** | Run AI extraction on scraped content. Default: false. | [optional][default to false] |
| **ai_prompt** | **String** | Natural language instruction for AI extraction. | [optional] |
| **wait_until** | **String** | Browser rendering only (set render_js: true): the page event to wait for before reading the page. networkidle waits until the page has made no network request for 500 ms, for pages that load their content late; it is the slowest. Default: domcontentloaded. | [optional] |
| **follow_redirects** | **Boolean** | false returns the target&#39;s first answer (a 301 or 302 with its Location header) instead of following it. It is always an HTTP fetch, so it cannot be combined with render_js or other browser options. Default: true. | [optional][default to true] |
| **block_detection** | **Boolean** | false returns whatever the target answered, including a page that looks blocked or empty, as a normal billed result. Use it for a site whose real pages are mistaken for a block. Default: true. | [optional][default to true] |
| **preset** | **String** | How to use the host&#39;s preset, the settings we found to work best there (GET /v1/web/presets/{host} shows them). auto: parameters you set to something other than their default win, the preset fills in the rest. prefer: the preset wins over your engine, render_js, proxy_tier, country and headers. off: only your own parameters. On a host whose preset is enforced the enforced settings always apply; the response&#39;s preset.ignored lists the parameters that were not used. Default: auto. | [optional][default to &#39;auto&#39;] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::WebScrapeRequest.new(
  url: null,
  method: null,
  request_body: null,
  content_type: null,
  proxy_tier: null,
  eval_js: null,
  engine: null,
  format: null,
  render_js: null,
  wait_for: null,
  wait_timeout: null,
  wait_after_load: null,
  js_scenario: null,
  session_id: null,
  retry_count: null,
  retry_on_block: null,
  country: null,
  custom_headers: null,
  screenshot: null,
  video: null,
  anti_bot: null,
  escalate: null,
  max_cost: null,
  ai_extract: null,
  ai_prompt: null,
  wait_until: null,
  follow_redirects: null,
  block_detection: null,
  preset: null
)
```

