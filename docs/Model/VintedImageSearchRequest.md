# # VintedImageSearchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**image_url** | **string** | Public HTTP(S) image URL. Supply exactly one of image_url or image_base64. | [optional]
**image_base64** | **string** | JPEG, PNG or WebP, at most 5 MiB decoded. Bare base64 or a data:image/...;base64 URL. | [optional]
**market** | **string** | Vinted market code; uk aliases gb | [optional] [default to 'fr']
**page** | **int** |  | [optional] [default to 1]
**per_page** | **int** |  | [optional] [default to 20]
**price_from** | **float** |  | [optional]
**price_to** | **float** |  | [optional]
**brand_ids** | **string** | Comma-separated brand IDs | [optional]
**catalog_ids** | **string** | Comma-separated category IDs | [optional]
**color_ids** | **string** | Comma-separated color IDs | [optional]
**size_ids** | **string** | Comma-separated size IDs | [optional]
**material_ids** | **string** | Comma-separated material IDs | [optional]
**status_ids** | **string** | Comma-separated condition IDs | [optional]
**time** | **int** | Pagination time from the preceding page | [optional]
**search_session_id** | **string** | Reuse across pages of one search | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
