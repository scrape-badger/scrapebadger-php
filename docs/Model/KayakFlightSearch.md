# # KayakFlightSearch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**market** | **string** | The country site asked. |
**currency** | **string** | The currency of every price, as ISO 4217. |
**trip_type** | **string** |  |
**legs** | [**\ScrapeBadger\Model\KayakSearchedLeg[]**](KayakSearchedLeg.md) | The directions of the trip, in order. |
**passengers** | [**\ScrapeBadger\Model\KayakPassengers**](KayakPassengers.md) | The travelers Kayak searched for. |
**price_basis** | **string** | What &#x60;price&#x60; counts: &#x60;per_person&#x60;, or &#x60;total&#x60; for all travelers, which Kayak uses when a lap infant travels. |
**price_trend** | **string** | Kayak&#39;s advice: buy, wait or undecided; null without one. |
**complete** | **bool** | False when Kayak was still adding flights at the time limit (&#x60;max_wait&#x60;). |
**total_results** | **int** | Results of the search before filters. |
**filtered_results** | **int** | Results left by the filters. |
**page** | **int** | The page, from 1. |
**limit** | **int** |  |
**price_summary** | [**\ScrapeBadger\Model\KayakPriceSummary**](KayakPriceSummary.md) |  |
**flights** | [**\ScrapeBadger\Model\KayakFlight[]**](KayakFlight.md) |  |
**filters** | [**\ScrapeBadger\Model\KayakFlightFilters**](KayakFlightFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. |
**url** | **string** | The same page on Kayak. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
