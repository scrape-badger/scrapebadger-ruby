# ScrapeBadger::AllegroDetail

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **offer_id** | **String** |  |  |
| **product_id** | **String** |  |  |
| **title** | **String** |  |  |
| **url** | **String** |  |  |
| **price** | **String** |  |  |
| **currency** | **String** |  |  |
| **seller** | **String** |  |  |
| **seller_id** | **String** |  |  |
| **super_seller** | **Boolean** |  |  |
| **rating** | **Float** |  |  |
| **rating_count** | **Integer** |  |  |
| **parameters** | **Hash&lt;String, Array&lt;String&gt;&gt;** |  |  |
| **offer_status** | **String** |  | [optional][default to &#39;&#39;] |
| **original_title** | **String** |  | [optional][default to &#39;&#39;] |
| **buy_now** | **Boolean** |  | [optional] |
| **buyer_count** | **Integer** |  | [optional] |
| **offer_count** | **Integer** |  | [optional] |
| **product_offers_url** | **String** |  | [optional][default to &#39;&#39;] |
| **dispatch_country** | **String** |  | [optional][default to &#39;&#39;] |
| **dispatch_country_name** | **String** |  | [optional][default to &#39;&#39;] |
| **foreign_dispatch** | **Boolean** |  | [optional] |
| **handling_time_label** | **String** |  | [optional][default to &#39;&#39;] |
| **cheapest_delivery_price** | **String** |  | [optional] |
| **price_with_delivery_label** | **String** |  | [optional][default to &#39;&#39;] |
| **warranty_period_label** | **String** |  | [optional][default to &#39;&#39;] |
| **warranty_type_label** | **String** |  | [optional][default to &#39;&#39;] |
| **implied_warranty_period_label** | **String** |  | [optional][default to &#39;&#39;] |
| **business_implied_warranty_period_label** | **String** |  | [optional][default to &#39;&#39;] |
| **withdrawal_period_label** | **String** |  | [optional][default to &#39;&#39;] |
| **return_cost_label** | **String** |  | [optional][default to &#39;&#39;] |
| **seller_company_verified** | **Boolean** |  | [optional] |
| **seller_positive_count_last_year** | **Integer** |  | [optional] |
| **seller_negative_count_last_year** | **Integer** |  | [optional] |
| **seller_positive_percent_last_year** | **Float** |  | [optional] |
| **seller_negative_percent_last_year** | **Float** |  | [optional] |
| **started_at** | **String** |  | [optional] |
| **started_utc** | **Float** |  | [optional] |
| **ending_at** | **String** |  | [optional] |
| **ending_utc** | **Float** |  | [optional] |
| **ended_at** | **String** |  | [optional] |
| **ended_utc** | **Float** |  | [optional] |
| **product_name** | **String** |  | [optional][default to &#39;&#39;] |
| **seller_logo** | **String** |  | [optional][default to &#39;&#39;] |
| **pharmacy** | **Boolean** |  | [optional] |
| **auction** | **Boolean** |  | [optional] |
| **category_id** | **String** |  | [optional][default to &#39;&#39;] |
| **category_name** | **String** |  | [optional][default to &#39;&#39;] |
| **shipping_country** | **String** |  | [optional][default to &#39;&#39;] |
| **gallery** | [**Array&lt;AllegroGalleryImage&gt;**](AllegroGalleryImage.md) |  | [optional] |
| **shipping_options** | [**Array&lt;AllegroShippingOption&gt;**](AllegroShippingOption.md) |  |  |
| **return_policy_url** | **String** |  |  |
| **return_policy_category** | **String** |  |  |
| **return_methods** | **Array&lt;String&gt;** |  |  |
| **popularity** | **String** |  |  |
| **popularity_tooltip** | **String** |  |  |
| **stock_label** | **String** |  |  |
| **stock_type** | **String** |  |  |
| **stock_hidden** | **Boolean** |  |  |
| **purchase_limit** | **Integer** |  |  |
| **verified_international_seller** | **Boolean** |  |  |
| **rating_label** | **String** |  |  |
| **review_count** | **Integer** |  |  |
| **deleted_rating_count** | **Integer** |  |  |
| **rating_distribution** | [**Hash&lt;String, AllegroRatingBucket&gt;**](AllegroRatingBucket.md) |  |  |
| **features** | [**Array&lt;AllegroFeature&gt;**](AllegroFeature.md) |  |  |
| **breadcrumbs** | [**Array&lt;AllegroBreadcrumb&gt;**](AllegroBreadcrumb.md) |  |  |
| **delivery_cost_label** | **String** |  |  |
| **seller_url** | **String** |  |  |
| **private_seller** | **Boolean** |  |  |
| **market** | **String** |  |  |
| **gtin** | **String** |  |  |
| **brand** | **String** |  |  |
| **description** | **String** |  |  |
| **images** | **Array&lt;String&gt;** |  |  |
| **condition** | **String** |  |  |
| **availability** | **String** |  |  |
| **stock** | **Integer** |  |  |
| **return_days** | **Integer** |  |  |
| **seller_rating** | **String** |  |  |
| **reviews** | [**Array&lt;AllegroReview&gt;**](AllegroReview.md) |  |  |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::AllegroDetail.new(
  offer_id: null,
  product_id: null,
  title: null,
  url: null,
  price: null,
  currency: null,
  seller: null,
  seller_id: null,
  super_seller: null,
  rating: null,
  rating_count: null,
  parameters: null,
  offer_status: null,
  original_title: null,
  buy_now: null,
  buyer_count: null,
  offer_count: null,
  product_offers_url: null,
  dispatch_country: null,
  dispatch_country_name: null,
  foreign_dispatch: null,
  handling_time_label: null,
  cheapest_delivery_price: null,
  price_with_delivery_label: null,
  warranty_period_label: null,
  warranty_type_label: null,
  implied_warranty_period_label: null,
  business_implied_warranty_period_label: null,
  withdrawal_period_label: null,
  return_cost_label: null,
  seller_company_verified: null,
  seller_positive_count_last_year: null,
  seller_negative_count_last_year: null,
  seller_positive_percent_last_year: null,
  seller_negative_percent_last_year: null,
  started_at: null,
  started_utc: null,
  ending_at: null,
  ending_utc: null,
  ended_at: null,
  ended_utc: null,
  product_name: null,
  seller_logo: null,
  pharmacy: null,
  auction: null,
  category_id: null,
  category_name: null,
  shipping_country: null,
  gallery: null,
  shipping_options: null,
  return_policy_url: null,
  return_policy_category: null,
  return_methods: null,
  popularity: null,
  popularity_tooltip: null,
  stock_label: null,
  stock_type: null,
  stock_hidden: null,
  purchase_limit: null,
  verified_international_seller: null,
  rating_label: null,
  review_count: null,
  deleted_rating_count: null,
  rating_distribution: null,
  features: null,
  breadcrumbs: null,
  delivery_cost_label: null,
  seller_url: null,
  private_seller: null,
  market: null,
  gtin: null,
  brand: null,
  description: null,
  images: null,
  condition: null,
  availability: null,
  stock: null,
  return_days: null,
  seller_rating: null,
  reviews: null
)
```

