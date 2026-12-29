# # WebScrapeRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | The URL to scrape. Must be a valid HTTP or HTTPS URL. |
**method** | **string** | HTTP method. POST/PUT/PATCH require request_body. Default: GET. | [optional]
**request_body** | **string** | Raw body for POST/PUT/PATCH, as a string. There is no form_data parameter — set content_type to match. | [optional]
**content_type** | **string** | Content-Type for request_body. Defaults to application/json when a body is present. | [optional]
**proxy_tier** | **string** | Proxy pool to route through: simple &#x3D; standard shared pool (cheapest, fewest guarantees about IP type), premium &#x3D; residential IPs, ultra &#x3D; residential IPs from our highest-trust providers. Its surcharge is added to EVERY request: simple +1, premium +3, ultra +8 credits. Default: simple. | [optional]
**eval_js** | **string** | JavaScript evaluated in the loaded page after navigation and waits; its return value replaces the page HTML in content. Browser engines only. Blocking is judged on the page as the script left it (a challenge page is a 422 blocking_page_detected); with wait_for set it runs only once the selector appeared; one that does not finish in the time the render has left fails with 422 eval_js_timeout. Nothing is charged for any of these. Use it to read what the HTML does not carry, e.g. document.cookie (non-HttpOnly cookies only, and anti-bot cookies are bound to the IP and TLS fingerprint that minted them). | [optional]
**engine** | **string** | Scraping engine tier to use. Default: auto. | [optional]
**format** | **string** | Output format for the scraped content. Default: html. | [optional]
**render_js** | **bool** | Render the page in a browser. Default: false. | [optional] [default to false]
**wait_for** | **string** | CSS selector or XPath to wait for before extracting. | [optional]
**wait_timeout** | **int** | Max wait time in ms for wait_for selector. Default: 30000. | [optional]
**wait_after_load** | **int** | Additional ms to wait after page load. | [optional]
**js_scenario** | **array<string,mixed>[]** | Browser actions to perform before extracting. | [optional]
**session_id** | **string** | Your name for a browsing session: requests with the same session_id share one exit IP, fingerprint, cookies and browser storage. Scoped to your API key; lasts 30 minutes after its last successful request; a blocked IP moves the session to a new one. | [optional]
**retry_count** | **int** | Max retry attempts on blocking detection. Default: 3. | [optional]
**retry_on_block** | **bool** | Auto-retry on blocking page detection. Default: true. | [optional] [default to true]
**country** | **string** | ISO 3166-1 alpha-2 country code for the proxy exit; the request goes out from an IP in that country (default US). Any alpha-2 code is accepted, with no allow-list. Targeting is country-level, not city-level. If no exit is available in that country the scrape fails (HTTP 200, success&#x3D;false, error&#x3D;fetch_failed) and is not billed; it never falls back to another country. A host whose preset enforces a country keeps it; the response&#39;s preset.used.country is the country used. Measured coverage per proxy tier: https://docs.scrapebadger.com/web-scraping/proxy-countries | [optional]
**custom_headers** | **array<string,string>** | Additional HTTP headers for the target request. | [optional]
**screenshot** | **bool** | Capture a full-page PNG screenshot. Default: false. | [optional] [default to false]
**video** | **bool** | Record browser session as animated GIF. No extra charge. Default: false. | [optional] [default to false]
**anti_bot** | **bool** | Attempt anti-bot bypass when blocking detected. Default: false. | [optional] [default to false]
**escalate** | **bool** | Allow auto-escalation to stronger engines. Default: false. | [optional] [default to false]
**max_cost** | **int** | Maximum credits budget for this request. | [optional]
**ai_extract** | **bool** | Run AI extraction on scraped content. Default: false. | [optional] [default to false]
**ai_prompt** | **string** | Natural language instruction for AI extraction. | [optional]
**wait_until** | **string** | Browser rendering only (set render_js: true): the page event to wait for before reading the page. networkidle waits until the page has made no network request for 500 ms, for pages that load their content late; it is the slowest. Default: domcontentloaded. | [optional]
**follow_redirects** | **bool** | false returns the target&#39;s first answer (a 301 or 302 with its Location header) instead of following it. It is always an HTTP fetch, so it cannot be combined with render_js or other browser options. Default: true. | [optional] [default to true]
**block_detection** | **bool** | false returns whatever the target answered, including a page that looks blocked or empty, as a normal billed result. Use it for a site whose real pages are mistaken for a block. Default: true. | [optional] [default to true]
**preset** | **string** | How to use the host&#39;s preset, the settings we found to work best there (GET /v1/web/presets/{host} shows them). auto: parameters you set to something other than their default win, the preset fills in the rest. prefer: the preset wins over your engine, render_js, proxy_tier, country and headers. off: only your own parameters. On a host whose preset is enforced the enforced settings always apply; the response&#39;s preset.ignored lists the parameters that were not used. Default: auto. | [optional] [default to 'auto']

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
