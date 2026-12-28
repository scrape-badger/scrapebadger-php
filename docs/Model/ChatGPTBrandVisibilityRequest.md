# # ChatGPTBrandVisibilityRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt** | **string** | The prompt to ask ChatGPT. |
**brand** | **string** | Brand name to look for in the answer. |
**domain** | **string** | Brand domain, for citation matching. | [optional]
**aliases** | **string[]** | Other names of the brand to count as mentions. | [optional]
**competitors** | **string[]** | Competitor brand names to compare with. | [optional]
**country** | **string** | ISO-3166 alpha-2 country to ask from. | [optional]
**web_search** | **string** | auto | force | off | [optional] [default to 'force']

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
