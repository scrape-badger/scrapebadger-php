# # KayakCar

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**name** | **string** |  |
**class** | **string** |  |
**class_code** | **string** |  |
**sipp_code** | **string** | The rental class as an ACRISS code. |
**price_per_day** | **float** |  |
**total_price** | **float** |  |
**currency** | **string** | The currency of every price, as ISO 4217. |
**agency** | [**\ScrapeBadger\Model\KayakNamedCode**](KayakNamedCode.md) |  |
**seats** | **int** |  |
**bags** | **int** |  |
**doors** | **int** |  |
**transmission** | **string** |  |
**air_conditioning** | **bool** |  |
**fuel_type** | **string** |  |
**image_url** | **string** |  |
**pick_up** | [**\ScrapeBadger\Model\KayakCarLocation**](KayakCarLocation.md) |  |
**drop_off** | [**\ScrapeBadger\Model\KayakCarLocation**](KayakCarLocation.md) |  |
**offers_count** | **int** | How many offers there are in all. |
**offers** | [**\ScrapeBadger\Model\KayakCarOffer[]**](KayakCarOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
