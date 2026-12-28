# # VintedItemSummary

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

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
