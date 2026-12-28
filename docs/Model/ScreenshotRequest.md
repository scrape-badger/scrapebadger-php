# # ScreenshotRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | The page to fetch. |
**wait_for** | **string** | CSS selector to wait for before capturing (browser render). | [optional]
**country** | **string** | Proxy exit country (ISO code). | [optional]
**proxy_tier** | **string** | Proxy pool: simple, premium or ultra. | [optional] [default to 'simple']
**full_page** | **bool** | Capture the whole scrollable page instead of the viewport. | [optional] [default to false]
**width** | **int** | Viewport width in pixels. | [optional]
**height** | **int** | Viewport height in pixels. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
