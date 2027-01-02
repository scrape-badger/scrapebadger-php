# # KayakHotel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hotel_id** | **int** |  |
**name** | **string** |  |
**property_type** | **string** |  |
**stars** | **float** |  |
**rating** | [**\ScrapeBadger\Model\KayakRating**](KayakRating.md) |  |
**price_per_night** | **float** | Price of a night, before taxes. |
**total_price** | **float** | Price of the whole stay, with taxes and fees. |
**highest_price_per_night** | **float** | The highest price Kayak has seen for this hotel, null when it has none. |
**savings_percent** | **float** | How far Kayak says the price is below the usual one, null when it is not. |
**currency** | **string** | The currency of every price, as ISO 4217. |
**latitude** | **float** |  |
**longitude** | **float** |  |
**city** | **string** |  |
**neighborhood** | **string** |  |
**distance** | **string** | Distance as the site writes it. |
**brand** | **string** |  |
**phone** | **string** |  |
**website_url** | **string** |  |
**description** | **string** |  |
**amenities** | [**\ScrapeBadger\Model\KayakNamedCode[]**](KayakNamedCode.md) |  |
**images** | **string[]** |  |
**offers_count** | **int** | How many offers there are in all. |
**offers** | [**\ScrapeBadger\Model\KayakHotelOffer[]**](KayakHotelOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. |
**url** | **string** | The same page on Kayak. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
