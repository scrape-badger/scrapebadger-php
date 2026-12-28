# # GeminiAskRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt** | **string** | The prompt to send to Gemini (max 4096 characters). |
**country** | **string** | ISO-3166 alpha-2 country to ask from, e.g. &#39;US&#39;, &#39;GB&#39;, &#39;DE&#39;. | [optional]
**web_search** | **string** | auto (let Gemini decide) | force (ask it to browse) | off (answer from memory). &#x60;web_search_triggered&#x60; in the response always reports what actually happened. | [optional] [default to 'auto']
**image_url** | **string** | UNAVAILABLE: Gemini does not answer image questions through this API, so this returns 422 immediately (not billed). Use /v1/chatgpt/ask for image input. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
