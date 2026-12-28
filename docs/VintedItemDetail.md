# ScrapeBadger::VintedItemDetail

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **Integer** |  |  |
| **title** | **String** |  |  |
| **price** | [**VintedPrice**](VintedPrice.md) |  |  |
| **brand_title** | **String** |  | [optional] |
| **display_title** | **String** |  | [optional] |
| **display_subtitle** | **String** |  | [optional] |
| **size_title** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **url** | **String** |  |  |
| **path** | **String** |  | [optional] |
| **is_visible** | **Boolean** |  | [optional][default to true] |
| **promoted** | **Boolean** |  | [optional][default to false] |
| **favourite_count** | **Integer** |  | [optional][default to 0] |
| **view_count** | **Integer** |  | [optional][default to 0] |
| **service_fee** | **String** |  | [optional] |
| **total_item_price** | **String** |  | [optional] |
| **content_source** | **String** |  | [optional] |
| **seller_country_code** | **String** | Physical country of the seller, ISO-2 upper-case. Populated only when a search requests seller-country enrichment via the seller_country filter. | [optional] |
| **similarity_score** | **Float** | Visual similarity to the query image, on Vinted&#39;s own scale, which has no fixed range and can change without notice. Use it only to rank items within the same response, never against a fixed threshold or across responses. Set only by search_by_image, and only when Vinted ranks the call; null otherwise, which says nothing about the item. | [optional] |
| **user** | [**VintedUserSummary**](VintedUserSummary.md) |  | [optional] |
| **photo** | [**VintedPhoto**](VintedPhoto.md) |  | [optional] |
| **photos** | [**Array&lt;VintedPhoto&gt;**](VintedPhoto.md) |  | [optional] |
| **description** | **String** |  | [optional] |
| **catalog_id** | **Integer** |  | [optional] |
| **color1** | **String** |  | [optional] |
| **color2** | **String** |  | [optional] |
| **package_size_id** | **Integer** |  | [optional] |
| **is_favourite** | **Boolean** |  | [optional][default to false] |
| **can_buy** | **Boolean** |  | [optional][default to true] |
| **can_bundle** | **Boolean** |  | [optional][default to false] |
| **can_reserve** | **Boolean** |  | [optional][default to false] |
| **instant_buy** | **Boolean** |  | [optional][default to false] |
| **is_hidden** | **Boolean** |  | [optional][default to false] |
| **is_reserved** | **Boolean** |  | [optional][default to false] |
| **is_closed** | **Boolean** |  | [optional][default to false] |
| **seller** | [**VintedSellerSummary**](VintedSellerSummary.md) |  | [optional] |
| **size_id** | **Integer** |  | [optional] |
| **status_id** | **Integer** |  | [optional] |
| **brand_id** | **Integer** |  | [optional] |
| **category** | **Array&lt;String&gt;** |  | [optional] |
| **upload_date** | **String** | Vinted&#39;s own &#39;listed&#39; wording, localised and relative (&#39;9 uur geleden&#39;, &#39;Il y a 2 heures&#39;). Some markets render it with no number at all (&#39;godziny&#39;), so it cannot be parsed into a date -- use uploaded_at. | [optional] |
| **uploaded_at** | **String** | Approximate absolute upload time, ISO 8601 UTC (e.g. &#39;2026-09-23T11:28:44Z&#39;), derived from the earliest photo Vinted timestamps, since the listing itself carries no creation time. It is approximate in both directions: replacing a photo after listing moves it later, and a photo uploaded before publishing can predate the listing by about 30 minutes. Null when Vinted stamps no photo. Item detail only -- search and image search responses carry no photo timestamps. | [optional] |

## Example

```ruby
require 'scrapebadger'

instance = ScrapeBadger::VintedItemDetail.new(
  id: null,
  title: null,
  price: null,
  brand_title: null,
  display_title: null,
  display_subtitle: null,
  size_title: null,
  status: null,
  url: null,
  path: null,
  is_visible: null,
  promoted: null,
  favourite_count: null,
  view_count: null,
  service_fee: null,
  total_item_price: null,
  content_source: null,
  seller_country_code: null,
  similarity_score: null,
  user: null,
  photo: null,
  photos: null,
  description: null,
  catalog_id: null,
  color1: null,
  color2: null,
  package_size_id: null,
  is_favourite: null,
  can_buy: null,
  can_bundle: null,
  can_reserve: null,
  instant_buy: null,
  is_hidden: null,
  is_reserved: null,
  is_closed: null,
  seller: null,
  size_id: null,
  status_id: null,
  brand_id: null,
  category: null,
  upload_date: null,
  uploaded_at: null
)
```

