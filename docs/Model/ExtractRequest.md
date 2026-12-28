# # ExtractRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | The page to fetch. |
**wait_for** | **string** | CSS selector to wait for before capturing (browser render). | [optional]
**country** | **string** | Proxy exit country (ISO code). | [optional]
**proxy_tier** | **string** | Proxy pool: simple, premium or ultra. | [optional] [default to 'simple']
**extract_rules** | **array<string,mixed>** | Field -&gt; CSS/XPath selector, e.g. {\&quot;title\&quot;: \&quot;h1\&quot;, \&quot;links\&quot;: {\&quot;selector\&quot;: \&quot;a::attr(href)\&quot;, \&quot;all\&quot;: true}}. A selector starting with \&quot;/\&quot; or \&quot;(\&quot; is XPath. | [optional]
**ai_extract_rules** | **array<string,string>** | Field -&gt; description for the AI, e.g. {\&quot;price\&quot;: \&quot;product price\&quot;}. | [optional]
**ai_query** | **string** | Freeform question about the page. | [optional]
**render_js** | **bool** | Render the page in a browser first. | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
