# # ReviewsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**business** | [**\ScrapeBadger\Model\BusinessRef**](BusinessRef.md) |  |
**reviews** | [**\ScrapeBadger\Model\Review[]**](Review.md) |  |
**page** | **int** |  |
**total_pages** | **int** | Pages reachable, at most 10. |
**total_reviews** | **int** | Reviews matching the filters. |
**has_more** | **bool** |  |
**filters** | [**\ScrapeBadger\Model\AppliedFilters**](AppliedFilters.md) | The filters Trustpilot applied. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
