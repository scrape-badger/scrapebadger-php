# # KayakFlight

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**price** | **float** | Price of the best offer, counted as &#x60;price_basis&#x60; of the search says. |
**total_price** | **float** | Price for all travelers. |
**currency** | **string** | The currency of every price, as ISO 4217. |
**is_best** | **bool** |  |
**is_cheapest** | **bool** |  |
**duration_minutes** | **int** |  |
**self_transfer** | **bool** | Connecting flights are on separate bookings, so baggage has to be checked in again. |
**legs** | [**\ScrapeBadger\Model\KayakFlightLeg[]**](KayakFlightLeg.md) | The directions of the trip, in order. |
**offers_count** | **int** | How many offers there are in all. |
**offers** | [**\ScrapeBadger\Model\KayakFlightOffer[]**](KayakFlightOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. |
**url** | **string** | The same page on Kayak. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
