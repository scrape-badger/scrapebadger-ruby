# ScrapeBadger::KayakApi

All URIs are relative to *https://scrapebadger.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**kayak_explore_destinations**](KayakApi.md#kayak_explore_destinations) | **GET** /v1/kayak/flights/explore | Explore destinations |
| [**kayak_find_places**](KayakApi.md#kayak_find_places) | **GET** /v1/kayak/places | Find places |
| [**kayak_get_car_price_calendar**](KayakApi.md#kayak_get_car_price_calendar) | **GET** /v1/kayak/cars/calendar | Get car price calendar |
| [**kayak_get_flight_price_calendar**](KayakApi.md#kayak_get_flight_price_calendar) | **GET** /v1/kayak/flights/calendar | Get flight price calendar |
| [**kayak_get_hotel**](KayakApi.md#kayak_get_hotel) | **GET** /v1/kayak/hotels/{hotel_id} | Get hotel |
| [**kayak_get_hotel_calendar**](KayakApi.md#kayak_get_hotel_calendar) | **GET** /v1/kayak/hotels/calendar | Get hotel calendar |
| [**kayak_get_hotel_rates**](KayakApi.md#kayak_get_hotel_rates) | **GET** /v1/kayak/hotels/{hotel_id}/rates | Get hotel rates |
| [**kayak_get_hotel_reviews**](KayakApi.md#kayak_get_hotel_reviews) | **GET** /v1/kayak/hotels/{hotel_id}/reviews | Get hotel reviews |
| [**kayak_kayak_scraper_health_check**](KayakApi.md#kayak_kayak_scraper_health_check) | **GET** /v1/kayak/health | Kayak scraper health check |
| [**kayak_kayak_scraper_health_check_head**](KayakApi.md#kayak_kayak_scraper_health_check_head) | **HEAD** /v1/kayak/health | Kayak scraper health check |
| [**kayak_list_markets**](KayakApi.md#kayak_list_markets) | **GET** /v1/kayak/markets | List markets |
| [**kayak_search_flights**](KayakApi.md#kayak_search_flights) | **GET** /v1/kayak/flights/search | Search flights |
| [**kayak_search_hotels**](KayakApi.md#kayak_search_hotels) | **GET** /v1/kayak/hotels/search | Search hotels |
| [**kayak_search_rental_cars**](KayakApi.md#kayak_search_rental_cars) | **GET** /v1/kayak/cars/search | Search rental cars |


## kayak_explore_destinations

> <KayakExplore> kayak_explore_destinations(origin, opts)

Explore destinations

Everywhere one can fly from an airport and the lowest price Kayak knows for each place, cheapest first, with its dates, airline and stops. 5 credits; empty results free.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
origin = 'origin_example' # String | Airport or city code to leave from.
opts = {
  departure_date: Date.parse('2013-10-20'), # Date | First day of the period to travel in; with `return_date`. As YYYY-MM-DD, at most a year ahead.
  return_date: Date.parse('2013-10-20'), # Date | Last day of the period; with `departure_date`. As YYYY-MM-DD, at most a year ahead.
  min_days: 789, # Integer | Shortest trip, in days.
  max_days: 789, # Integer | Longest trip, in days.
  max_price: 789, # Integer | Highest price, in the market's currency.
  nonstop: true, # Boolean | Only nonstop flights.
  limit: 789, # Integer | Destinations in the answer.
  market: 'market_example', # String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # Explore destinations
  result = api_instance.kayak_explore_destinations(origin, opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_explore_destinations: #{e}"
end
```

#### Using the kayak_explore_destinations_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakExplore>, Integer, Hash)> kayak_explore_destinations_with_http_info(origin, opts)

```ruby
begin
  # Explore destinations
  data, status_code, headers = api_instance.kayak_explore_destinations_with_http_info(origin, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakExplore>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_explore_destinations_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **origin** | **String** | Airport or city code to leave from. |  |
| **departure_date** | **Date** | First day of the period to travel in; with &#x60;return_date&#x60;. As YYYY-MM-DD, at most a year ahead. | [optional] |
| **return_date** | **Date** | Last day of the period; with &#x60;departure_date&#x60;. As YYYY-MM-DD, at most a year ahead. | [optional] |
| **min_days** | **Integer** | Shortest trip, in days. | [optional] |
| **max_days** | **Integer** | Longest trip, in days. | [optional] |
| **max_price** | **Integer** | Highest price, in the market&#39;s currency. | [optional] |
| **nonstop** | **Boolean** | Only nonstop flights. | [optional][default to false] |
| **limit** | **Integer** | Destinations in the answer. | [optional][default to 100] |
| **market** | **String** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional][default to &#39;us&#39;] |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakExplore**](KayakExplore.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_find_places

> <KayakPlaces> kayak_find_places(query, opts)

Find places

The airports, cities, regions, landmarks and hotels that match a text, with their codes: `airport_code` for flights, `place_id` for hotels and cars. 2 credits; empty results free.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
query = 'query_example' # String | A place's name or an airport code.
opts = {
  type: 'any', # String | Only airports, or only cities.
  market: 'market_example', # String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # Find places
  result = api_instance.kayak_find_places(query, opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_find_places: #{e}"
end
```

#### Using the kayak_find_places_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakPlaces>, Integer, Hash)> kayak_find_places_with_http_info(query, opts)

```ruby
begin
  # Find places
  data, status_code, headers = api_instance.kayak_find_places_with_http_info(query, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakPlaces>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_find_places_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **query** | **String** | A place&#39;s name or an airport code. |  |
| **type** | **String** | Only airports, or only cities. | [optional][default to &#39;any&#39;] |
| **market** | **String** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional][default to &#39;us&#39;] |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakPlaces**](KayakPlaces.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_get_car_price_calendar

> <KayakCalendar> kayak_get_car_price_calendar(location, opts)

Get car price calendar

What a rental car costs on each day of the coming year in a place, with a low, medium or high mark. 5 credits; empty results free.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
location = 'location_example' # String | An airport code, a `place_id` of `/v1/kayak/places` (airport or city), or a name.
opts = {
  market: 'market_example', # String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # Get car price calendar
  result = api_instance.kayak_get_car_price_calendar(location, opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_car_price_calendar: #{e}"
end
```

#### Using the kayak_get_car_price_calendar_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakCalendar>, Integer, Hash)> kayak_get_car_price_calendar_with_http_info(location, opts)

```ruby
begin
  # Get car price calendar
  data, status_code, headers = api_instance.kayak_get_car_price_calendar_with_http_info(location, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakCalendar>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_car_price_calendar_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **location** | **String** | An airport code, a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; (airport or city), or a name. |  |
| **market** | **String** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional][default to &#39;us&#39;] |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakCalendar**](KayakCalendar.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_get_flight_price_calendar

> <KayakCalendar> kayak_get_flight_price_calendar(origin, destination, opts)

Get flight price calendar

What a route costs on each day of the coming year, as Kayak shows it in its date picker, with a low, medium or high mark. Use it to find the cheap days before a search. 5 credits; empty results free.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
origin = 'origin_example' # String | Airport or city code to leave from.
destination = 'destination_example' # String | Airport or city code to fly to.
opts = {
  trip_type: 'round_trip', # String | Prices of a round trip or of one way.
  market: 'market_example', # String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # Get flight price calendar
  result = api_instance.kayak_get_flight_price_calendar(origin, destination, opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_flight_price_calendar: #{e}"
end
```

#### Using the kayak_get_flight_price_calendar_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakCalendar>, Integer, Hash)> kayak_get_flight_price_calendar_with_http_info(origin, destination, opts)

```ruby
begin
  # Get flight price calendar
  data, status_code, headers = api_instance.kayak_get_flight_price_calendar_with_http_info(origin, destination, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakCalendar>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_flight_price_calendar_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **origin** | **String** | Airport or city code to leave from. |  |
| **destination** | **String** | Airport or city code to fly to. |  |
| **trip_type** | **String** | Prices of a round trip or of one way. | [optional][default to &#39;round_trip&#39;] |
| **market** | **String** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional][default to &#39;us&#39;] |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakCalendar**](KayakCalendar.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_get_hotel

> <KayakHotelDetails> kayak_get_hotel(hotel_id, opts)

Get hotel

One hotel: address, coordinates, stars, phone, check-in times, policies, all amenities, photos, and the landmarks, transport and airports around it. 5 credits.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
hotel_id = 789 # Integer | The hotel's id, `hotel_id` of a hotel search, such as 25341.
opts = {
  market: 'market_example', # String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # Get hotel
  result = api_instance.kayak_get_hotel(hotel_id, opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_hotel: #{e}"
end
```

#### Using the kayak_get_hotel_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakHotelDetails>, Integer, Hash)> kayak_get_hotel_with_http_info(hotel_id, opts)

```ruby
begin
  # Get hotel
  data, status_code, headers = api_instance.kayak_get_hotel_with_http_info(hotel_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakHotelDetails>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_hotel_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **hotel_id** | **Integer** | The hotel&#39;s id, &#x60;hotel_id&#x60; of a hotel search, such as 25341. |  |
| **market** | **String** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional][default to &#39;us&#39;] |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakHotelDetails**](KayakHotelDetails.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_get_hotel_calendar

> <KayakHotelCalendar> kayak_get_hotel_calendar(destination, opts)

Get hotel calendar

Which days of the coming year are low, medium or high for hotels in a city, as Kayak rates them. Levels only, no prices, and only for the days Kayak has rated: usually 100 to 340 of them, depending on the city and the market. 5 credits; empty results free.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
destination = 'destination_example' # String | A city: a `place_id` of `/v1/kayak/places` such as `city:28501`, or a name such as `London`, for which the first match is taken. Kayak has no such calendar for a region, an airport or a landmark.
opts = {
  market: 'market_example', # String | The country site to ask, as a two-letter code: each has a calendar of its own. All of them: `/v1/kayak/markets`.
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # Get hotel calendar
  result = api_instance.kayak_get_hotel_calendar(destination, opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_hotel_calendar: #{e}"
end
```

#### Using the kayak_get_hotel_calendar_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakHotelCalendar>, Integer, Hash)> kayak_get_hotel_calendar_with_http_info(destination, opts)

```ruby
begin
  # Get hotel calendar
  data, status_code, headers = api_instance.kayak_get_hotel_calendar_with_http_info(destination, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakHotelCalendar>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_hotel_calendar_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **destination** | **String** | A city: a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; such as &#x60;city:28501&#x60;, or a name such as &#x60;London&#x60;, for which the first match is taken. Kayak has no such calendar for a region, an airport or a landmark. |  |
| **market** | **String** | The country site to ask, as a two-letter code: each has a calendar of its own. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional][default to &#39;us&#39;] |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakHotelCalendar**](KayakHotelCalendar.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_get_hotel_rates

> <KayakHotelRates> kayak_get_hotel_rates(hotel_id, check_in, check_out, opts)

Get hotel rates

Every rate Kayak has for one hotel and one stay, by provider and room, cheapest first. `sign_in_required` marks prices that Kayak shows to its members only. 5 credits; empty results free.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
hotel_id = 789 # Integer | The hotel's id, `hotel_id` of a hotel search, such as 25341.
check_in = Date.parse('2013-10-20') # Date | First night. As YYYY-MM-DD, at most a year ahead.
check_out = Date.parse('2013-10-20') # Date | Day of departure. As YYYY-MM-DD, at most a year ahead.
opts = {
  adults: 789, # Integer | Adults in all rooms.
  rooms: 789, # Integer | Rooms.
  children_ages: 'children_ages_example', # String | Ages of the children, separated by commas, such as `4,9`.
  market: 'market_example', # String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # Get hotel rates
  result = api_instance.kayak_get_hotel_rates(hotel_id, check_in, check_out, opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_hotel_rates: #{e}"
end
```

#### Using the kayak_get_hotel_rates_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakHotelRates>, Integer, Hash)> kayak_get_hotel_rates_with_http_info(hotel_id, check_in, check_out, opts)

```ruby
begin
  # Get hotel rates
  data, status_code, headers = api_instance.kayak_get_hotel_rates_with_http_info(hotel_id, check_in, check_out, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakHotelRates>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_hotel_rates_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **hotel_id** | **Integer** | The hotel&#39;s id, &#x60;hotel_id&#x60; of a hotel search, such as 25341. |  |
| **check_in** | **Date** | First night. As YYYY-MM-DD, at most a year ahead. |  |
| **check_out** | **Date** | Day of departure. As YYYY-MM-DD, at most a year ahead. |  |
| **adults** | **Integer** | Adults in all rooms. | [optional][default to 2] |
| **rooms** | **Integer** | Rooms. | [optional][default to 1] |
| **children_ages** | **String** | Ages of the children, separated by commas, such as &#x60;4,9&#x60;. | [optional] |
| **market** | **String** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional][default to &#39;us&#39;] |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakHotelRates**](KayakHotelRates.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_get_hotel_reviews

> <KayakHotelReviews> kayak_get_hotel_reviews(hotel_id, opts)

Get hotel reviews

Guest reviews of a hotel from several sites, 10 a page, with the text, score and source. The first page also has what the reviews say together: pros, cons, topics and who travels there. 5 credits; empty results free.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
hotel_id = 789 # Integer | The hotel's id, `hotel_id` of a hotel search, such as 25341.
opts = {
  traveler_type: 'couples', # String | Only reviews by these travelers.
  min_score: 789, # Integer | Lowest score out of 10.
  max_score: 789, # Integer | Highest score out of 10.
  months: 'months_example', # String | Only stays in these months, as numbers separated by commas: `6,7,8`.
  query: 'query_example', # String | Only reviews with this text.
  page: 789, # Integer | The page, from 1.
  market: 'market_example', # String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # Get hotel reviews
  result = api_instance.kayak_get_hotel_reviews(hotel_id, opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_hotel_reviews: #{e}"
end
```

#### Using the kayak_get_hotel_reviews_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakHotelReviews>, Integer, Hash)> kayak_get_hotel_reviews_with_http_info(hotel_id, opts)

```ruby
begin
  # Get hotel reviews
  data, status_code, headers = api_instance.kayak_get_hotel_reviews_with_http_info(hotel_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakHotelReviews>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_get_hotel_reviews_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **hotel_id** | **Integer** | The hotel&#39;s id, &#x60;hotel_id&#x60; of a hotel search, such as 25341. |  |
| **traveler_type** | **String** | Only reviews by these travelers. | [optional] |
| **min_score** | **Integer** | Lowest score out of 10. | [optional][default to 0] |
| **max_score** | **Integer** | Highest score out of 10. | [optional][default to 10] |
| **months** | **String** | Only stays in these months, as numbers separated by commas: &#x60;6,7,8&#x60;. | [optional] |
| **query** | **String** | Only reviews with this text. | [optional] |
| **page** | **Integer** | The page, from 1. | [optional][default to 1] |
| **market** | **String** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional][default to &#39;us&#39;] |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakHotelReviews**](KayakHotelReviews.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_kayak_scraper_health_check

> Object kayak_kayak_scraper_health_check

Kayak scraper health check

Check health of the Kayak scraper service (accepts HEAD).

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new

begin
  # Kayak scraper health check
  result = api_instance.kayak_kayak_scraper_health_check
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_kayak_scraper_health_check: #{e}"
end
```

#### Using the kayak_kayak_scraper_health_check_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> kayak_kayak_scraper_health_check_with_http_info

```ruby
begin
  # Kayak scraper health check
  data, status_code, headers = api_instance.kayak_kayak_scraper_health_check_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_kayak_scraper_health_check_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**Object**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_kayak_scraper_health_check_head

> Object kayak_kayak_scraper_health_check_head

Kayak scraper health check

Check health of the Kayak scraper service (accepts HEAD).

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new

begin
  # Kayak scraper health check
  result = api_instance.kayak_kayak_scraper_health_check_head
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_kayak_scraper_health_check_head: #{e}"
end
```

#### Using the kayak_kayak_scraper_health_check_head_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Object, Integer, Hash)> kayak_kayak_scraper_health_check_head_with_http_info

```ruby
begin
  # Kayak scraper health check
  data, status_code, headers = api_instance.kayak_kayak_scraper_health_check_head_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Object
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_kayak_scraper_health_check_head_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**Object**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_list_markets

> <KayakMarkets> kayak_list_markets(opts)

List markets

The 59 country sites of Kayak that the `market` parameter takes, with their currency and language. 1 credit.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
opts = {
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # List markets
  result = api_instance.kayak_list_markets(opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_list_markets: #{e}"
end
```

#### Using the kayak_list_markets_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakMarkets>, Integer, Hash)> kayak_list_markets_with_http_info(opts)

```ruby
begin
  # List markets
  data, status_code, headers = api_instance.kayak_list_markets_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakMarkets>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_list_markets_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakMarkets**](KayakMarkets.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_search_flights

> <KayakFlightSearch> kayak_search_flights(opts)

Search flights

Flights for one way, a round trip or up to six legs, with every offer Kayak found: airline and agency prices, bags, change and cancellation terms, and the link to book. The answer also has the price trend, the cheapest, quickest and best price, and the filter values of the whole search. 10 credits; empty results free.  Give `origin`, `destination` and `departure_date` (and `return_date`), or `legs` for a multi-city trip. Airport and city codes both work: `/v1/kayak/places` finds them.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
opts = {
  origin: 'origin_example', # String | Airport or city code to leave from, such as JFK or NYC. Required without `legs`.
  destination: 'destination_example', # String | Airport or city code to fly to. Required without `legs`.
  departure_date: Date.parse('2013-10-20'), # Date | Day of the first flight. Required without `legs`. As YYYY-MM-DD, at most a year ahead.
  return_date: Date.parse('2013-10-20'), # Date | Day of the flight back; leave it out for one way. As YYYY-MM-DD, at most a year ahead.
  legs: 'legs_example', # String | A multi-city trip of 2 to 6 flights instead of the four parameters above: `NYC-LON:2027-03-10,LON-PAR:2027-03-15`.
  flexible_dates: 'exact', # String | Also search the days around.
  nearby_origin_airports: true, # Boolean | Also search airports near the origin.
  nearby_destination_airports: true, # Boolean | Also search airports near the destination.
  cabin_class: 'economy', # String | Cabin.
  adults: 789, # Integer | Travelers of 18 or older. At most 9 travelers in all.
  children_ages: 'children_ages_example', # String | Ages (0 to 17) of the children with a seat of their own, separated by commas, such as `4,9`.
  infants_on_lap: 789, # Integer | Infants under 2 without a seat, at most one for each adult.
  sort: 'best', # String | Order of the results.
  stops: 'any', # String | Most stops in each direction.
  airlines: 'airlines_example', # String | Only these airlines, as IATA codes separated by commas: `BA,AA`.
  exclude_airlines: 'exclude_airlines_example', # String | Not these airlines: `FR,U2`. Not together with `airlines`.
  alliance: 'oneworld', # String | Only airlines of this alliance.
  providers: 'providers_example', # String | Only offers of these providers: ids from `filters.providers`, separated by commas.
  min_price: 789, # Integer | Lowest price, in the market's currency.
  max_price: 789, # Integer | Highest price, in the market's currency.
  max_duration_minutes: 789, # Integer | Longest flight time of a direction, in minutes.
  carry_on_included: true, # Boolean | Only fares with a carry-on bag.
  checked_bag_included: true, # Boolean | Only fares with a checked bag.
  page: 789, # Integer | The page, from 1.
  limit: 789, # Integer | Results on a page.
  max_offers: 789, # Integer | How many offers to list for each result.
  max_wait: 789, # Integer | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with `complete: false`.
  market: 'market_example', # String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # Search flights
  result = api_instance.kayak_search_flights(opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_search_flights: #{e}"
end
```

#### Using the kayak_search_flights_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakFlightSearch>, Integer, Hash)> kayak_search_flights_with_http_info(opts)

```ruby
begin
  # Search flights
  data, status_code, headers = api_instance.kayak_search_flights_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakFlightSearch>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_search_flights_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **origin** | **String** | Airport or city code to leave from, such as JFK or NYC. Required without &#x60;legs&#x60;. | [optional] |
| **destination** | **String** | Airport or city code to fly to. Required without &#x60;legs&#x60;. | [optional] |
| **departure_date** | **Date** | Day of the first flight. Required without &#x60;legs&#x60;. As YYYY-MM-DD, at most a year ahead. | [optional] |
| **return_date** | **Date** | Day of the flight back; leave it out for one way. As YYYY-MM-DD, at most a year ahead. | [optional] |
| **legs** | **String** | A multi-city trip of 2 to 6 flights instead of the four parameters above: &#x60;NYC-LON:2027-03-10,LON-PAR:2027-03-15&#x60;. | [optional] |
| **flexible_dates** | **String** | Also search the days around. | [optional][default to &#39;exact&#39;] |
| **nearby_origin_airports** | **Boolean** | Also search airports near the origin. | [optional][default to false] |
| **nearby_destination_airports** | **Boolean** | Also search airports near the destination. | [optional][default to false] |
| **cabin_class** | **String** | Cabin. | [optional][default to &#39;economy&#39;] |
| **adults** | **Integer** | Travelers of 18 or older. At most 9 travelers in all. | [optional][default to 1] |
| **children_ages** | **String** | Ages (0 to 17) of the children with a seat of their own, separated by commas, such as &#x60;4,9&#x60;. | [optional] |
| **infants_on_lap** | **Integer** | Infants under 2 without a seat, at most one for each adult. | [optional][default to 0] |
| **sort** | **String** | Order of the results. | [optional][default to &#39;best&#39;] |
| **stops** | **String** | Most stops in each direction. | [optional][default to &#39;any&#39;] |
| **airlines** | **String** | Only these airlines, as IATA codes separated by commas: &#x60;BA,AA&#x60;. | [optional] |
| **exclude_airlines** | **String** | Not these airlines: &#x60;FR,U2&#x60;. Not together with &#x60;airlines&#x60;. | [optional] |
| **alliance** | **String** | Only airlines of this alliance. | [optional] |
| **providers** | **String** | Only offers of these providers: ids from &#x60;filters.providers&#x60;, separated by commas. | [optional] |
| **min_price** | **Integer** | Lowest price, in the market&#39;s currency. | [optional] |
| **max_price** | **Integer** | Highest price, in the market&#39;s currency. | [optional] |
| **max_duration_minutes** | **Integer** | Longest flight time of a direction, in minutes. | [optional] |
| **carry_on_included** | **Boolean** | Only fares with a carry-on bag. | [optional][default to false] |
| **checked_bag_included** | **Boolean** | Only fares with a checked bag. | [optional][default to false] |
| **page** | **Integer** | The page, from 1. | [optional][default to 1] |
| **limit** | **Integer** | Results on a page. | [optional][default to 20] |
| **max_offers** | **Integer** | How many offers to list for each result. | [optional][default to 5] |
| **max_wait** | **Integer** | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with &#x60;complete: false&#x60;. | [optional][default to 30] |
| **market** | **String** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional][default to &#39;us&#39;] |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakFlightSearch**](KayakFlightSearch.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_search_hotels

> <KayakHotelSearch> kayak_search_hotels(destination, check_in, check_out, opts)

Search hotels

Hotels, apartments and hostels in a city, region or country, or near an airport or landmark, for a stay: prices at every provider, guest score, photos, amenities and the filter values of the whole search. About 25 hotels a page. 10 credits; empty results free.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
destination = 'destination_example' # String | Where: a `place_id` of `/v1/kayak/places` such as `city:28501`, an airport code, or a name such as `London`, for which the first match is taken.
check_in = Date.parse('2013-10-20') # Date | First night. As YYYY-MM-DD, at most a year ahead.
check_out = Date.parse('2013-10-20') # Date | Day of departure. As YYYY-MM-DD, at most a year ahead.
opts = {
  adults: 789, # Integer | Adults in all rooms.
  rooms: 789, # Integer | Rooms.
  children_ages: 'children_ages_example', # String | Ages of the children, separated by commas, such as `4,9`.
  sort: 'recommended', # String | Order of the results.
  min_stars: 789, # Integer | Fewest stars.
  min_rating: 789, # Integer | Lowest guest score out of 10.
  min_price: 789, # Integer | Lowest price, in the market's currency.
  max_price: 789, # Integer | Highest price, in the market's currency.
  free_cancellation: true, # Boolean | Only offers with free cancellation.
  free_breakfast: true, # Boolean | Only offers with breakfast.
  free_parking: true, # Boolean | Only hotels with free parking.
  pay_later: true, # Boolean | Only offers paid at the hotel.
  amenities: 'amenities_example', # String | Only hotels with these amenities: ids from `filters.amenities`, separated by commas, such as `wifi,pool`.
  property_types: 'property_types_example', # String | Only these types: ids from `filters.property_types`, such as `hotel,hostel`.
  neighborhoods: 'neighborhoods_example', # String | Only these neighborhoods: ids from `filters.neighborhoods`.
  providers: 'providers_example', # String | Only offers of these providers: ids from `filters.providers`.
  page: 789, # Integer | The page, from 1.
  max_offers: 789, # Integer | How many offers to list for each result.
  max_wait: 789, # Integer | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with `complete: false`.
  market: 'market_example', # String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # Search hotels
  result = api_instance.kayak_search_hotels(destination, check_in, check_out, opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_search_hotels: #{e}"
end
```

#### Using the kayak_search_hotels_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakHotelSearch>, Integer, Hash)> kayak_search_hotels_with_http_info(destination, check_in, check_out, opts)

```ruby
begin
  # Search hotels
  data, status_code, headers = api_instance.kayak_search_hotels_with_http_info(destination, check_in, check_out, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakHotelSearch>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_search_hotels_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **destination** | **String** | Where: a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; such as &#x60;city:28501&#x60;, an airport code, or a name such as &#x60;London&#x60;, for which the first match is taken. |  |
| **check_in** | **Date** | First night. As YYYY-MM-DD, at most a year ahead. |  |
| **check_out** | **Date** | Day of departure. As YYYY-MM-DD, at most a year ahead. |  |
| **adults** | **Integer** | Adults in all rooms. | [optional][default to 2] |
| **rooms** | **Integer** | Rooms. | [optional][default to 1] |
| **children_ages** | **String** | Ages of the children, separated by commas, such as &#x60;4,9&#x60;. | [optional] |
| **sort** | **String** | Order of the results. | [optional][default to &#39;recommended&#39;] |
| **min_stars** | **Integer** | Fewest stars. | [optional] |
| **min_rating** | **Integer** | Lowest guest score out of 10. | [optional] |
| **min_price** | **Integer** | Lowest price, in the market&#39;s currency. | [optional] |
| **max_price** | **Integer** | Highest price, in the market&#39;s currency. | [optional] |
| **free_cancellation** | **Boolean** | Only offers with free cancellation. | [optional][default to false] |
| **free_breakfast** | **Boolean** | Only offers with breakfast. | [optional][default to false] |
| **free_parking** | **Boolean** | Only hotels with free parking. | [optional][default to false] |
| **pay_later** | **Boolean** | Only offers paid at the hotel. | [optional][default to false] |
| **amenities** | **String** | Only hotels with these amenities: ids from &#x60;filters.amenities&#x60;, separated by commas, such as &#x60;wifi,pool&#x60;. | [optional] |
| **property_types** | **String** | Only these types: ids from &#x60;filters.property_types&#x60;, such as &#x60;hotel,hostel&#x60;. | [optional] |
| **neighborhoods** | **String** | Only these neighborhoods: ids from &#x60;filters.neighborhoods&#x60;. | [optional] |
| **providers** | **String** | Only offers of these providers: ids from &#x60;filters.providers&#x60;. | [optional] |
| **page** | **Integer** | The page, from 1. | [optional][default to 1] |
| **max_offers** | **Integer** | How many offers to list for each result. | [optional][default to 5] |
| **max_wait** | **Integer** | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with &#x60;complete: false&#x60;. | [optional][default to 30] |
| **market** | **String** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional][default to &#39;us&#39;] |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakHotelSearch**](KayakHotelSearch.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## kayak_search_rental_cars

> <KayakCarSearch> kayak_search_rental_cars(pick_up_location, pick_up_date, drop_off_date, opts)

Search rental cars

Rental cars at an airport or in a city, with the price at every provider, the rental company, seats, bags, transmission, fuel policy, mileage and deposit, and the filter values of the whole search. 10 credits; empty results free.

### Examples

```ruby
require 'time'
require 'scrapebadger'
# setup authorization
ScrapeBadger.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['X-API-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-API-Key'] = 'Bearer'
end

api_instance = ScrapeBadger::KayakApi.new
pick_up_location = 'pick_up_location_example' # String | Where to pick the car up: an airport code such as LAX, a `place_id` of `/v1/kayak/places` (airport or city), or a name.
pick_up_date = Date.parse('2013-10-20') # Date | Day of the pick-up. As YYYY-MM-DD, at most a year ahead.
drop_off_date = Date.parse('2013-10-20') # Date | Day of the return. As YYYY-MM-DD, at most a year ahead.
opts = {
  drop_off_location: 'drop_off_location_example', # String | Where to return it, when elsewhere.
  pick_up_time: 'pick_up_time_example', # String | Local time, on the hour or half hour.
  drop_off_time: 'drop_off_time_example', # String | Local time, on the hour or half hour.
  driver_age: 789, # Integer | The driver's age: young and old drivers pay more.
  sort: 'recommended', # String | Order of the results.
  car_classes: 'car_classes_example', # String | Only these classes: ids from `filters.classes`, separated by commas, such as `small,suv`.
  agencies: 'agencies_example', # String | Only these rental companies: ids from `filters.agencies`, such as `avis,hertz`.
  transmission: 'automatic', # String | Only this transmission.
  fuel_types: 'fuel_types_example', # String | Only these: ids from `filters.fuel_types`, such as `Hybrid,Electric`.
  payment_types: 'payment_types_example', # String | Only these: ids from `filters.payment_types`, such as `POSTPAY`.
  providers: 'providers_example', # String | Only offers of these providers: ids from `filters.providers`.
  free_cancellation: true, # Boolean | Only offers with free cancellation.
  min_price: 789, # Integer | Lowest price, in the market's currency.
  max_price: 789, # Integer | Highest price, in the market's currency.
  page: 789, # Integer | The page, from 1.
  limit: 789, # Integer | Results on a page.
  max_offers: 789, # Integer | How many offers to list for each result.
  max_wait: 789, # Integer | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with `complete: false`.
  market: 'market_example', # String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
  prefer: 'respond-async, wait=25', # String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
  x_callback_url: 'x_callback_url_example', # String | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
  idempotency_key: 'idempotency_key_example', # String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
  async: true, # Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
  async_wait: 789, # Integer | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
  callback_url: 'callback_url_example', # String | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
  idempotency_key2: 'idempotency_key_example' # String | Query form of `Idempotency-Key`. Not sent to the scraper.
}

begin
  # Search rental cars
  result = api_instance.kayak_search_rental_cars(pick_up_location, pick_up_date, drop_off_date, opts)
  p result
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_search_rental_cars: #{e}"
end
```

#### Using the kayak_search_rental_cars_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<KayakCarSearch>, Integer, Hash)> kayak_search_rental_cars_with_http_info(pick_up_location, pick_up_date, drop_off_date, opts)

```ruby
begin
  # Search rental cars
  data, status_code, headers = api_instance.kayak_search_rental_cars_with_http_info(pick_up_location, pick_up_date, drop_off_date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <KayakCarSearch>
rescue ScrapeBadger::ApiError => e
  puts "Error when calling KayakApi->kayak_search_rental_cars_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **pick_up_location** | **String** | Where to pick the car up: an airport code such as LAX, a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; (airport or city), or a name. |  |
| **pick_up_date** | **Date** | Day of the pick-up. As YYYY-MM-DD, at most a year ahead. |  |
| **drop_off_date** | **Date** | Day of the return. As YYYY-MM-DD, at most a year ahead. |  |
| **drop_off_location** | **String** | Where to return it, when elsewhere. | [optional] |
| **pick_up_time** | **String** | Local time, on the hour or half hour. | [optional][default to &#39;12:00&#39;] |
| **drop_off_time** | **String** | Local time, on the hour or half hour. | [optional][default to &#39;12:00&#39;] |
| **driver_age** | **Integer** | The driver&#39;s age: young and old drivers pay more. | [optional] |
| **sort** | **String** | Order of the results. | [optional][default to &#39;recommended&#39;] |
| **car_classes** | **String** | Only these classes: ids from &#x60;filters.classes&#x60;, separated by commas, such as &#x60;small,suv&#x60;. | [optional] |
| **agencies** | **String** | Only these rental companies: ids from &#x60;filters.agencies&#x60;, such as &#x60;avis,hertz&#x60;. | [optional] |
| **transmission** | **String** | Only this transmission. | [optional] |
| **fuel_types** | **String** | Only these: ids from &#x60;filters.fuel_types&#x60;, such as &#x60;Hybrid,Electric&#x60;. | [optional] |
| **payment_types** | **String** | Only these: ids from &#x60;filters.payment_types&#x60;, such as &#x60;POSTPAY&#x60;. | [optional] |
| **providers** | **String** | Only offers of these providers: ids from &#x60;filters.providers&#x60;. | [optional] |
| **free_cancellation** | **Boolean** | Only offers with free cancellation. | [optional][default to false] |
| **min_price** | **Integer** | Lowest price, in the market&#39;s currency. | [optional] |
| **max_price** | **Integer** | Highest price, in the market&#39;s currency. | [optional] |
| **page** | **Integer** | The page, from 1. | [optional][default to 1] |
| **limit** | **Integer** | Results on a page. | [optional][default to 15] |
| **max_offers** | **Integer** | How many offers to list for each result. | [optional][default to 5] |
| **max_wait** | **Integer** | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with &#x60;complete: false&#x60;. | [optional][default to 30] |
| **market** | **String** | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional][default to &#39;us&#39;] |
| **prefer** | **String** | &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **x_callback_url** | **String** | An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotency_key** | **String** | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean** | Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **async_wait** | **Integer** | Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callback_url** | **String** | Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotency_key2** | **String** | Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakCarSearch**](KayakCarSearch.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

