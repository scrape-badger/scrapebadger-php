# # VintedItemDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**title** | **string** |  |
**price** | [**\ScrapeBadger\Model\VintedPrice**](VintedPrice.md) |  |
**brand_title** | **string** |  | [optional]
**display_title** | **string** |  | [optional]
**display_subtitle** | **string** |  | [optional]
**size_title** | **string** |  | [optional]
**status** | **string** |  | [optional]
**url** | **string** |  |
**path** | **string** |  | [optional]
**is_visible** | **bool** |  | [optional] [default to true]
**promoted** | **bool** |  | [optional] [default to false]
**favourite_count** | **int** |  | [optional] [default to 0]
**view_count** | **int** |  | [optional] [default to 0]
**service_fee** | **string** |  | [optional]
**total_item_price** | **string** |  | [optional]
**content_source** | **string** |  | [optional]
**seller_country_code** | **string** | Physical country of the seller, ISO-2 upper-case. Populated only when a search requests seller-country enrichment via the seller_country filter. | [optional]
**similarity_score** | **float** | Visual similarity to the query image, on Vinted&#39;s own scale, which has no fixed range and can change without notice. Use it only to rank items within the same response, never against a fixed threshold or across responses. Set only by search_by_image, and only when Vinted ranks the call; null otherwise, which says nothing about the item. | [optional]
**user** | [**\ScrapeBadger\Model\VintedUserSummary**](VintedUserSummary.md) |  | [optional]
**photo** | [**\ScrapeBadger\Model\VintedPhoto**](VintedPhoto.md) |  | [optional]
**photos** | [**\ScrapeBadger\Model\VintedPhoto[]**](VintedPhoto.md) |  | [optional]
**description** | **string** |  | [optional]
**catalog_id** | **int** |  | [optional]
**color1** | **string** |  | [optional]
**color2** | **string** |  | [optional]
**package_size_id** | **int** |  | [optional]
**is_favourite** | **bool** |  | [optional] [default to false]
**can_buy** | **bool** |  | [optional] [default to true]
**can_bundle** | **bool** |  | [optional] [default to false]
**can_reserve** | **bool** |  | [optional] [default to false]
**instant_buy** | **bool** |  | [optional] [default to false]
**is_hidden** | **bool** |  | [optional] [default to false]
**is_reserved** | **bool** |  | [optional] [default to false]
**is_closed** | **bool** |  | [optional] [default to false]
**seller** | [**\ScrapeBadger\Model\VintedSellerSummary**](VintedSellerSummary.md) |  | [optional]
**size_id** | **int** |  | [optional]
**status_id** | **int** |  | [optional]
**brand_id** | **int** |  | [optional]
**category** | **string[]** |  | [optional]
**upload_date** | **string** | Vinted&#39;s own &#39;listed&#39; wording, localised and relative (&#39;9 uur geleden&#39;, &#39;Il y a 2 heures&#39;). Some markets render it with no number at all (&#39;godziny&#39;), so it cannot be parsed into a date -- use uploaded_at. | [optional]
**uploaded_at** | **string** | Approximate absolute upload time, ISO 8601 UTC (e.g. &#39;2026-09-23T11:28:44Z&#39;), derived from the earliest photo Vinted timestamps, since the listing itself carries no creation time. It is approximate in both directions: replacing a photo after listing moves it later, and a photo uploaded before publishing can predate the listing by about 30 minutes. Null when Vinted stamps no photo. Item detail only -- search and image search responses carry no photo timestamps. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
