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

