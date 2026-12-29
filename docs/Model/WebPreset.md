# # WebPreset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** | The host the preset is for. |
**mode** | **string** | none: no preset. recommended: your own parameters win over it. enforced: the settings in locked always apply. |
**locked** | **string[]** | The groups of settings a request cannot change on this host. |
**preset** | [**\ScrapeBadger\Model\WebPresetSettings**](WebPresetSettings.md) | The recommended settings, or null when there is no preset. |
**rendering** | [**\ScrapeBadger\Model\WebPresetSettings**](WebPresetSettings.md) | What a request that renders runs on instead, on a host whose preset is a plain request; null when nothing special is known. | [optional]
**success_rate** | **float** | Share of recent requests with this preset that returned the page (0 to 1), or null when there were too few. |
**requests** | **int** | How many recent requests success_rate is over; 0 when it is null. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
