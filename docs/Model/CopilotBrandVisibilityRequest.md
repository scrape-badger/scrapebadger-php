# # CopilotBrandVisibilityRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt** | **string** | The prompt to ask Copilot. |
**brand** | **string** | Brand name to look for in the answer. |
**domain** | **string** | Brand domain, for citation matching. | [optional]
**aliases** | **string[]** | Other names of the brand to count as mentions. | [optional]
**competitors** | **string[]** | Competitor brand names to compare with. | [optional]
**country** | **string** | ISO-3166 alpha-2 country to ask from, e.g. &#39;JP&#39;, &#39;US&#39;, &#39;KR&#39;. Also selects the initial Bing market unless you specify one. | [optional]
**market** | **string** | Initial Bing market, e.g. &#39;ja-JP&#39;. If Bing&#39;s regional page is missing, Copilot may retry in the same language on the US market. Check the returned &#x60;market&#x60;. Set &#x60;country&#x60;, &#x60;market&#x60; and &#x60;strict_country&#x3D;true&#x60; to require an exact market. | [optional]
**strict_country** | **bool** | Keep the request in the specified &#x60;country&#x60; (required). Set &#x60;market&#x60; too to require both. An unavailable country returns an unbilled 503 &#x60;country_unavailable&#x60;. | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
