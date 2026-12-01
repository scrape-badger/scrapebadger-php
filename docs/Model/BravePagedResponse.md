# # BravePagedResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** |  |
**country** | **string** |  |
**ui_language** | **string** |  |
**safe_search** | **string** |  |
**result_count** | **int** |  |
**results** | [**\ScrapeBadger\Model\BraveResult[]**](BraveResult.md) |  |
**query_info** | **array<string,mixed>** | How Brave read the query (original and altered query, spellcheck, related queries, operators, safesearch) and the &#x60;applied_preferences&#x60;. |
**source_url** | **string** | The Brave Search results page for the same request. |
**fetched_at** | **string** |  |
**fetched_utc** | **float** |  |
**page** | **int** |  |
**has_next** | **bool** |  |
**next_page** | [**\ScrapeBadger\Model\NextPage**](NextPage.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
