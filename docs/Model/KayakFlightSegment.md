# # KayakFlightSegment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**airline** | [**\ScrapeBadger\Model\KayakAirline**](KayakAirline.md) |  |
**flight_number** | **string** |  |
**operated_by** | **string** |  |
**departure_airport** | [**\ScrapeBadger\Model\KayakAirport**](KayakAirport.md) |  |
**arrival_airport** | [**\ScrapeBadger\Model\KayakAirport**](KayakAirport.md) |  |
**departure_time** | **string** | Local time of the airport, without an offset. |
**arrival_time** | **string** | Local time of the airport, without an offset. |
**duration_minutes** | **int** |  |
**aircraft** | **string** |  |
**overnight** | **bool** |  |
**layover_minutes** | **int** | The wait before the next segment, null on the last one. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
