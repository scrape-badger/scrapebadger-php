# # GrokAskRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt** | **string** | Prompt to send to Grok (max 4000 characters). |
**conversation_id** | **string** | The &#x60;conversation_id&#x60; of an earlier answer, to continue that conversation. | [optional]
**mode** | **string** | Assistant mode: auto (answers in fast mode), fast, or expert. expert can answer 503 (not billed) asking you to retry with mode&#x3D;fast. | [optional] [default to 'auto']
**web_search** | **string** | Web and X search: auto, force, or off. | [optional] [default to 'auto']

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
