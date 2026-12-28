# # GrokBrandVisibilityRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt** | **string** | Buyer or category prompt to send to Grok. |
**brand** | **string** | Brand name to measure. |
**competitors** | **string[]** | Competitor brand names. | [optional]
**brand_domain** | **string** | Brand domain for citation rank. | [optional]
**mode** | **string** | Assistant mode: auto (answers in fast mode), fast, or expert. expert can answer 503 (not billed) asking you to retry with mode&#x3D;fast. | [optional] [default to 'auto']
**web_search** | **string** | Web and X search mode. | [optional] [default to 'force']

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
