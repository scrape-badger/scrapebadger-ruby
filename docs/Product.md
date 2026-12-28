# ScrapeBadger::Product

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **name** | **String** |  |  |
| **product_code** | **Object** |  | [optional] |
| **brand_name** | **String** |  | [optional] |
| **brand_id** | **Integer** |  | [optional] |
| **colour** | **String** |  | [optional] |
| **colour_way_id** | **Integer** |  | [optional] |
| **price** | [**Price**](Price.md) |  | [optional] |
| **url** | **String** |  | [optional] |
| **image_url** | **String** |  | [optional] |
| **additional_image_urls** | **Array&lt;String&gt;** |  | [optional] |
| **images** | **Array&lt;Hash&lt;String, Object&gt;&gt;** |  | [optional] |
| **variants** | [**Array&lt;Variant&gt;**](Variant.md) |  | [optional] |
| **is_selling_fast** | **Boolean** |  | [optional] |
| **is_restocking_soon** | **Boolean** |  | [optional] |
| **is_in_stock** | **Boolean** |  | [optional] |
| **gender** | **String** |  | [optional] |
| **description** | **Hash&lt;String, Object&gt;** |  | [optional] |
| **ratings** | **Hash&lt;String, Object&gt;** |  | [optional] |
| **breadcrumbs** | **Array&lt;Hash&lt;String, Object&gt;&gt;** |  | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::Product.new(
  id: null,
  name: null,
  product_code: null,
  brand_name: null,
  brand_id: null,
  colour: null,
  colour_way_id: null,
  price: null,
  url: null,
  image_url: null,
  additional_image_urls: null,
  images: null,
  variants: null,
  is_selling_fast: null,
  is_restocking_soon: null,
  is_in_stock: null,
  gender: null,
  description: null,
  ratings: null,
  breadcrumbs: null
)
```

