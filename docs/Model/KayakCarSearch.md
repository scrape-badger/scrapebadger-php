# # KayakCarSearch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**market** | **string** | The country site asked. |
**currency** | **string** | The currency of every price, as ISO 4217. |
**pick_up** | [**\ScrapeBadger\Model\KayakPlaceRef**](KayakPlaceRef.md) |  |
**drop_off** | [**\ScrapeBadger\Model\KayakPlaceRef**](KayakPlaceRef.md) |  |
**pick_up_at** | **string** |  |
**drop_off_at** | **string** |  |
**days** | **int** | Days of the rental. |
**complete** | **bool** |  |
**total_results** | **int** | Results of the search before filters. |
**filtered_results** | **int** | Results left by the filters. |
**page** | **int** | The page, from 1. |
**limit** | **int** |  |
**cars** | [**\ScrapeBadger\Model\KayakCar[]**](KayakCar.md) |  |
**filters** | [**\ScrapeBadger\Model\KayakCarFilters**](KayakCarFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. |
**url** | **string** | The same page on Kayak. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
