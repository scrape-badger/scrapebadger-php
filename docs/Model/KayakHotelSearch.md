# # KayakHotelSearch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**market** | **string** | The country site asked. |
**currency** | **string** | The currency of every price, as ISO 4217. |
**destination** | [**\ScrapeBadger\Model\KayakPlaceRef**](KayakPlaceRef.md) |  |
**check_in** | **string** |  |
**check_out** | **string** |  |
**nights** | **int** | Nights of the stay. |
**complete** | **bool** |  |
**total_results** | **int** | Results of the search before filters. |
**filtered_results** | **int** | Results left by the filters. |
**page** | **int** | The page, from 1. |
**hotels** | [**\ScrapeBadger\Model\KayakHotel[]**](KayakHotel.md) |  |
**filters** | [**\ScrapeBadger\Model\KayakHotelFilters**](KayakHotelFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. |
**url** | **string** | The same page on Kayak. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
