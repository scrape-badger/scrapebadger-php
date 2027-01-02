<p align="center">
  <img src="https://scrapebadger.com/logo-dark.png" alt="ScrapeBadger" width="400">
</p>

<h1 align="center">ScrapeBadger PHP SDK</h1>

<p align="center">
  <a href="https://packagist.org/packages/scrape-badger/scrapebadger-php"><img src="https://img.shields.io/packagist/v/scrape-badger/scrapebadger-php" alt="version"></a>
  <a href="https://github.com/scrape-badger/scrapebadger-php/actions"><img src="https://img.shields.io/github/actions/workflow/status/scrape-badger/scrapebadger-php/ci.yml?label=CI" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="license"></a>
</p>

Official **PHP** SDK for [ScrapeBadger](https://scrapebadger.com/?utm_source=sdk-readme&utm_medium=referral&utm_campaign=scrapebadger-php) — one API key for
30+ scraping APIs: Twitter/X, Reddit, Facebook, Instagram, TikTok, YouTube, Amazon, eBay,
Walmart, Vinted, Google (18 products), Bing, Yahoo, ChatGPT, Gemini, real estate, and
any URL via the general Web Scraping API. Generated from the ScrapeBadger OpenAPI spec —
always in sync with the API. ⚠️ This repository is regenerated automatically; don't send
PRs here, request changes via the [roadmap](https://github.com/scrape-badger/roadmap).

📚 [API docs](https://docs.scrapebadger.com) · 🧰 [All SDKs](https://scrapebadger.com/sdks?utm_source=sdk-readme&utm_medium=referral&utm_campaign=scrapebadger-php) · 🔑 [Get an API key](https://scrapebadger.com/auth/signup?utm_source=sdk-readme&utm_medium=referral&utm_campaign=scrapebadger-php) — 1,000 free credits

## 🚀 Install

```
composer require scrape-badger/scrapebadger-php
```

## ⚡ Quick start

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$config = ScrapeBadger\Configuration::getDefaultConfiguration()
    ->setApiKey('X-API-Key', 'YOUR_API_KEY');

$twitter = new ScrapeBadger\Api\TwitterApi(config: $config);
$user = $twitter->twitterGetUserByUsername('elonmusk');
var_dump($user);
```

Every scraper is available as its own API class (`TwitterApi`, `AmazonApi`, `GoogleApi`, …)
with one method per endpoint — the full list is in the reference below.

## 🛠 Development

```sh
composer install                     # deps
composer validate --strict           # manifest lint
find lib -name '*.php' | xargs -n1 php -l   # syntax
./vendor/bin/phpunit                 # tests
```

---

# OpenAPIClient-php

Unified credit-based scraping API. https://docs.scrapebadger.com


## Installation & Usage

### Requirements

PHP 7.4 and later.
Should also work with PHP 8.0.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/scrape-badger/scrapebadger-php.git"
    }
  ],
  "require": {
    "scrape-badger/scrapebadger-php": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/OpenAPIClient-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure API key authorization: ApiKeyAuth
$config = ScrapeBadger\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = ScrapeBadger\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');


$apiInstance = new ScrapeBadger\Api\ASOSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$product_id = 56; // int
$market = 'uk'; // string | Storefront: uk, us, au, de, fr, it, es, nl, se, dk, pl
$store = 'store_example'; // string | Override store, e.g. COM or US
$country = 'country_example'; // string | ISO country override
$currency = 'currency_example'; // string | Currency override
$language = 'language_example'; // string | Locale override, e.g. en-GB
$prefer = respond-async, wait=25; // string | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
$x_callback_url = 'x_callback_url_example'; // string | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
$idempotency_key = 'idempotency_key_example'; // string | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
$async = True; // bool | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
$async_wait = 56; // int | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
$callback_url = 'callback_url_example'; // string | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
$idempotency_key2 = 'idempotency_key_example'; // string | Query form of `Idempotency-Key`. Not sent to the scraper.

try {
    $result = $apiInstance->asosGetProductDetail($product_id, $market, $store, $country, $currency, $language, $prefer, $x_callback_url, $idempotency_key, $async, $async_wait, $callback_url, $idempotency_key2);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ASOSApi->asosGetProductDetail: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://scrapebadger.com*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*ASOSApi* | [**asosGetProductDetail**](docs/Api/ASOSApi.md#asosgetproductdetail) | **GET** /v1/asos/products/{product_id} | Get product detail
*ASOSApi* | [**asosGetStockAndPrices**](docs/Api/ASOSApi.md#asosgetstockandprices) | **GET** /v1/asos/stock-price | Get stock and prices
*ASOSApi* | [**asosListCategories**](docs/Api/ASOSApi.md#asoslistcategories) | **GET** /v1/asos/categories | List categories
*ASOSApi* | [**asosListMarkets**](docs/Api/ASOSApi.md#asoslistmarkets) | **GET** /v1/asos/markets | List markets
*ASOSApi* | [**asosListSearchFilters**](docs/Api/ASOSApi.md#asoslistsearchfilters) | **GET** /v1/asos/filters | List search filters
*ASOSApi* | [**asosSearchProducts**](docs/Api/ASOSApi.md#asossearchproducts) | **GET** /v1/asos/search | Search products
*ASOSApi* | [**asosSearchSuggestions**](docs/Api/ASOSApi.md#asossearchsuggestions) | **GET** /v1/asos/autocomplete | Search suggestions
*AccountApi* | [**accountGetAccountInfo**](docs/Api/AccountApi.md#accountgetaccountinfo) | **GET** /v1/account/me | Get account info
*AccountApi* | [**accountGetTheWebhookSigningSecret**](docs/Api/AccountApi.md#accountgetthewebhooksigningsecret) | **GET** /v1/account/webhook-secret | Get the webhook signing secret
*AccountApi* | [**accountRotateTheWebhookSigningSecret**](docs/Api/AccountApi.md#accountrotatethewebhooksigningsecret) | **POST** /v1/account/webhook-secret/rotate | Rotate the webhook signing secret
*AccountApi* | [**accountWebhookDeliveries**](docs/Api/AccountApi.md#accountwebhookdeliveries) | **GET** /v1/account/webhook-deliveries | Webhook deliveries
*AirbnbApi* | [**airbnbAirbnbScraperHealthCheck**](docs/Api/AirbnbApi.md#airbnbairbnbscraperhealthcheck) | **GET** /v1/airbnb/health | Airbnb scraper health check
*AirbnbApi* | [**airbnbAirbnbScraperHealthCheckHead**](docs/Api/AirbnbApi.md#airbnbairbnbscraperhealthcheckhead) | **HEAD** /v1/airbnb/health | Airbnb scraper health check
*AirbnbApi* | [**airbnbGetAvailabilityCalendar**](docs/Api/AirbnbApi.md#airbnbgetavailabilitycalendar) | **GET** /v1/airbnb/listings/{room_id}/calendar | Get availability calendar
*AirbnbApi* | [**airbnbGetExperienceDetail**](docs/Api/AirbnbApi.md#airbnbgetexperiencedetail) | **GET** /v1/airbnb/experiences/{experience_id} | Get experience detail
*AirbnbApi* | [**airbnbGetListingDetail**](docs/Api/AirbnbApi.md#airbnbgetlistingdetail) | **GET** /v1/airbnb/listings/{room_id} | Get listing detail
*AirbnbApi* | [**airbnbGetListingReviews**](docs/Api/AirbnbApi.md#airbnbgetlistingreviews) | **GET** /v1/airbnb/listings/{room_id}/reviews | Get listing reviews
*AirbnbApi* | [**airbnbSearchExperiences**](docs/Api/AirbnbApi.md#airbnbsearchexperiences) | **GET** /v1/airbnb/experiences | Search experiences
*AirbnbApi* | [**airbnbSearchStays**](docs/Api/AirbnbApi.md#airbnbsearchstays) | **GET** /v1/airbnb/search | Search stays
*AliExpressApi* | [**aliexpressGetCategoryNavigation**](docs/Api/AliExpressApi.md#aliexpressgetcategorynavigation) | **GET** /v1/aliexpress/categories | Get category navigation
*AliExpressApi* | [**aliexpressGetProductDetail**](docs/Api/AliExpressApi.md#aliexpressgetproductdetail) | **GET** /v1/aliexpress/products/{product_id} | Get product detail
*AliExpressApi* | [**aliexpressGetProductReviews**](docs/Api/AliExpressApi.md#aliexpressgetproductreviews) | **GET** /v1/aliexpress/products/{product_id}/reviews | Get product reviews
*AliExpressApi* | [**aliexpressGetSearchSuggestions**](docs/Api/AliExpressApi.md#aliexpressgetsearchsuggestions) | **GET** /v1/aliexpress/autocomplete | Get search suggestions
*AliExpressApi* | [**aliexpressGetStoreProductCategories**](docs/Api/AliExpressApi.md#aliexpressgetstoreproductcategories) | **GET** /v1/aliexpress/stores/{store_id}/categories | Get store product categories
*AliExpressApi* | [**aliexpressGetStoreProducts**](docs/Api/AliExpressApi.md#aliexpressgetstoreproducts) | **GET** /v1/aliexpress/stores/{store_id}/products | Get store products
*AliExpressApi* | [**aliexpressGetStoreProfile**](docs/Api/AliExpressApi.md#aliexpressgetstoreprofile) | **GET** /v1/aliexpress/stores/{store_id} | Get store profile
*AliExpressApi* | [**aliexpressSearchProducts**](docs/Api/AliExpressApi.md#aliexpresssearchproducts) | **GET** /v1/aliexpress/search | Search products
*AllegroApi* | [**allegroBrowseCategory**](docs/Api/AllegroApi.md#allegrobrowsecategory) | **GET** /v1/allegro/categories/{category} | Browse category
*AllegroApi* | [**allegroGetOffer**](docs/Api/AllegroApi.md#allegrogetoffer) | **GET** /v1/allegro/offers/{offer_id} | Get offer
*AllegroApi* | [**allegroGetProductOffers**](docs/Api/AllegroApi.md#allegrogetproductoffers) | **GET** /v1/allegro/products/{product}/offers | Get product offers
*AllegroApi* | [**allegroGetProductReviews**](docs/Api/AllegroApi.md#allegrogetproductreviews) | **GET** /v1/allegro/offers/{offer_id}/reviews | Get product reviews
*AllegroApi* | [**allegroGetRepresentativeOffer**](docs/Api/AllegroApi.md#allegrogetrepresentativeoffer) | **GET** /v1/allegro/products/{product_id}/representative-offer | Get representative offer
*AllegroApi* | [**allegroGetSellerOffers**](docs/Api/AllegroApi.md#allegrogetselleroffers) | **GET** /v1/allegro/sellers/{login}/offers | Get seller offers
*AllegroApi* | [**allegroGetSellerShop**](docs/Api/AllegroApi.md#allegrogetsellershop) | **GET** /v1/allegro/sellers/{login}/shop | Get seller shop
*AllegroApi* | [**allegroGetSellerSummary**](docs/Api/AllegroApi.md#allegrogetsellersummary) | **GET** /v1/allegro/sellers/{login}/summary | Get seller summary
*AllegroApi* | [**allegroGetSuggestions**](docs/Api/AllegroApi.md#allegrogetsuggestions) | **GET** /v1/allegro/suggestions | Get suggestions
*AllegroApi* | [**allegroListProductReviews**](docs/Api/AllegroApi.md#allegrolistproductreviews) | **GET** /v1/allegro/products/{product_id}/reviews | List product reviews
*AllegroApi* | [**allegroListSellerRatings**](docs/Api/AllegroApi.md#allegrolistsellerratings) | **GET** /v1/allegro/sellers/{seller_id}/ratings | List seller ratings
*AllegroApi* | [**allegroSearchOffers**](docs/Api/AllegroApi.md#allegrosearchoffers) | **GET** /v1/allegro/search | Search offers
*AmazonApi* | [**amazonAmazonScraperHealthCheck**](docs/Api/AmazonApi.md#amazonamazonscraperhealthcheck) | **GET** /v1/amazon/health | Amazon scraper health check
*AmazonApi* | [**amazonAmazonScraperHealthCheckHead**](docs/Api/AmazonApi.md#amazonamazonscraperhealthcheckhead) | **HEAD** /v1/amazon/health | Amazon scraper health check
*AmazonApi* | [**amazonBestsellersByCategory**](docs/Api/AmazonApi.md#amazonbestsellersbycategory) | **GET** /v1/amazon/bestsellers | Bestsellers by category
*AmazonApi* | [**amazonBrowseNodeCategoryListing**](docs/Api/AmazonApi.md#amazonbrowsenodecategorylisting) | **GET** /v1/amazon/category | Browse-node category listing
*AmazonApi* | [**amazonGetAllSellerOffersBuybox**](docs/Api/AmazonApi.md#amazongetallselleroffersbuybox) | **GET** /v1/amazon/products/{asin}/offers | Get all seller offers (buybox)
*AmazonApi* | [**amazonGetProductDetail**](docs/Api/AmazonApi.md#amazongetproductdetail) | **GET** /v1/amazon/products/{asin} | Get product detail
*AmazonApi* | [**amazonGetProductReviews**](docs/Api/AmazonApi.md#amazongetproductreviews) | **GET** /v1/amazon/products/{asin}/reviews | Get product reviews
*AmazonApi* | [**amazonGetSellerFeedback**](docs/Api/AmazonApi.md#amazongetsellerfeedback) | **GET** /v1/amazon/sellers/{seller_id}/feedback | Get seller feedback
*AmazonApi* | [**amazonGetSellerProfile**](docs/Api/AmazonApi.md#amazongetsellerprofile) | **GET** /v1/amazon/sellers/{seller_id} | Get seller profile
*AmazonApi* | [**amazonGetSellerStorefrontProducts**](docs/Api/AmazonApi.md#amazongetsellerstorefrontproducts) | **GET** /v1/amazon/sellers/{seller_id}/products | Get seller storefront products
*AmazonApi* | [**amazonKeywordSuggestions**](docs/Api/AmazonApi.md#amazonkeywordsuggestions) | **GET** /v1/amazon/autocomplete | Keyword suggestions
*AmazonApi* | [**amazonListCategoryAliases**](docs/Api/AmazonApi.md#amazonlistcategoryaliases) | **GET** /v1/amazon/categories | List category aliases
*AmazonApi* | [**amazonListMarketplaces**](docs/Api/AmazonApi.md#amazonlistmarketplaces) | **GET** /v1/amazon/markets | List marketplaces
*AmazonApi* | [**amazonNewReleasesByCategory**](docs/Api/AmazonApi.md#amazonnewreleasesbycategory) | **GET** /v1/amazon/new-releases | New releases by category
*AmazonApi* | [**amazonSearchAmazonProducts**](docs/Api/AmazonApi.md#amazonsearchamazonproducts) | **GET** /v1/amazon/search | Search Amazon products
*AmazonApi* | [**amazonTodaySDeals**](docs/Api/AmazonApi.md#amazontodaysdeals) | **GET** /v1/amazon/deals | Today&#39;s deals
*ApartmentsApi* | [**apartmentsApartmentsScraperHealthCheck**](docs/Api/ApartmentsApi.md#apartmentsapartmentsscraperhealthcheck) | **GET** /v1/apartments/health | Apartments scraper health check
*ApartmentsApi* | [**apartmentsApartmentsScraperHealthCheckHead**](docs/Api/ApartmentsApi.md#apartmentsapartmentsscraperhealthcheckhead) | **HEAD** /v1/apartments/health | Apartments scraper health check
*ApartmentsApi* | [**apartmentsGetPropertyDetailBySlugId**](docs/Api/ApartmentsApi.md#apartmentsgetpropertydetailbyslugid) | **GET** /v1/apartments/properties/{slug}/{property_id} | Get property detail by slug + id
*ApartmentsApi* | [**apartmentsGetPropertyDetailByUrl**](docs/Api/ApartmentsApi.md#apartmentsgetpropertydetailbyurl) | **GET** /v1/apartments/property | Get property detail by URL
*ApartmentsApi* | [**apartmentsSearchRentalListings**](docs/Api/ApartmentsApi.md#apartmentssearchrentallistings) | **GET** /v1/apartments/search | Search rental listings
*AppStoreApi* | [**appStoreGetAppDetail**](docs/Api/AppStoreApi.md#appstoregetappdetail) | **GET** /v1/app-store/apps/{app_id} | Get app detail
*AppStoreApi* | [**appStoreGetAppReviews**](docs/Api/AppStoreApi.md#appstoregetappreviews) | **GET** /v1/app-store/apps/{app_id}/reviews | Get app reviews
*AppStoreApi* | [**appStoreGetDeveloperApps**](docs/Api/AppStoreApi.md#appstoregetdeveloperapps) | **GET** /v1/app-store/developers/{artist_id} | Get developer apps
*AppStoreApi* | [**appStoreListGenres**](docs/Api/AppStoreApi.md#appstorelistgenres) | **GET** /v1/app-store/genres | List genres
*AppStoreApi* | [**appStoreListMarkets**](docs/Api/AppStoreApi.md#appstorelistmarkets) | **GET** /v1/app-store/markets | List markets
*AppStoreApi* | [**appStoreSearchApps**](docs/Api/AppStoreApi.md#appstoresearchapps) | **GET** /v1/app-store/search | Search apps
*AppStoreApi* | [**appStoreTopCharts**](docs/Api/AppStoreApi.md#appstoretopcharts) | **GET** /v1/app-store/charts | Top charts
*AutoScout24Api* | [**autoscout24CheckAutoscout24Health**](docs/Api/AutoScout24Api.md#autoscout24checkautoscout24health) | **GET** /v1/autoscout24/health | Check AutoScout24 health
*AutoScout24Api* | [**autoscout24GetListing**](docs/Api/AutoScout24Api.md#autoscout24getlisting) | **GET** /v1/autoscout24/listing | Get listing
*AutoScout24Api* | [**autoscout24ListMarkets**](docs/Api/AutoScout24Api.md#autoscout24listmarkets) | **GET** /v1/autoscout24/markets | List markets
*AutoScout24Api* | [**autoscout24ListSearchFilters**](docs/Api/AutoScout24Api.md#autoscout24listsearchfilters) | **GET** /v1/autoscout24/filters | List search filters
*AutoScout24Api* | [**autoscout24SearchVehicles**](docs/Api/AutoScout24Api.md#autoscout24searchvehicles) | **GET** /v1/autoscout24/search | Search vehicles
*BaiduApi* | [**baiduBaiduImageSearch**](docs/Api/BaiduApi.md#baidubaiduimagesearch) | **GET** /v1/baidu/images | Baidu image search
*BaiduApi* | [**baiduBaiduNewsSearch**](docs/Api/BaiduApi.md#baidubaidunewssearch) | **GET** /v1/baidu/news | Baidu news search
*BaiduApi* | [**baiduBaiduScraperHealthCheck**](docs/Api/BaiduApi.md#baidubaiduscraperhealthcheck) | **GET** /v1/baidu/health | Baidu scraper health check
*BaiduApi* | [**baiduBaiduScraperHealthCheckHead**](docs/Api/BaiduApi.md#baidubaiduscraperhealthcheckhead) | **HEAD** /v1/baidu/health | Baidu scraper health check
*BaiduApi* | [**baiduBaiduWebSearch**](docs/Api/BaiduApi.md#baidubaiduwebsearch) | **GET** /v1/baidu/search | Baidu web search
*BaiduApi* | [**baiduSearchSuggestions**](docs/Api/BaiduApi.md#baidusearchsuggestions) | **GET** /v1/baidu/autocomplete | Search suggestions
*BatchApi* | [**batchSubmitABatchOfAsyncRequests**](docs/Api/BatchApi.md#batchsubmitabatchofasyncrequests) | **POST** /v1/batch | Submit a batch of async requests
*BestBuyApi* | [**bestbuyBrowseACategory**](docs/Api/BestBuyApi.md#bestbuybrowseacategory) | **GET** /v1/bestbuy/category | Browse a category
*BestBuyApi* | [**bestbuyGetCategories**](docs/Api/BestBuyApi.md#bestbuygetcategories) | **GET** /v1/bestbuy/categories | Get categories
*BestBuyApi* | [**bestbuyGetLaptopAndComputerDeals**](docs/Api/BestBuyApi.md#bestbuygetlaptopandcomputerdeals) | **GET** /v1/bestbuy/deals | Get laptop and computer deals
*BestBuyApi* | [**bestbuyGetProductAvailability**](docs/Api/BestBuyApi.md#bestbuygetproductavailability) | **GET** /v1/bestbuy/products/{sku}/availability | Get product availability
*BestBuyApi* | [**bestbuyGetProductDetail**](docs/Api/BestBuyApi.md#bestbuygetproductdetail) | **GET** /v1/bestbuy/products/{sku} | Get product detail
*BestBuyApi* | [**bestbuyGetProductQuestions**](docs/Api/BestBuyApi.md#bestbuygetproductquestions) | **GET** /v1/bestbuy/products/{sku}/questions | Get product questions
*BestBuyApi* | [**bestbuyGetProductReviews**](docs/Api/BestBuyApi.md#bestbuygetproductreviews) | **GET** /v1/bestbuy/products/{sku}/reviews | Get product reviews
*BestBuyApi* | [**bestbuyGetSearchSuggestions**](docs/Api/BestBuyApi.md#bestbuygetsearchsuggestions) | **GET** /v1/bestbuy/autocomplete | Get search suggestions
*BestBuyApi* | [**bestbuyListSupportedMarkets**](docs/Api/BestBuyApi.md#bestbuylistsupportedmarkets) | **GET** /v1/bestbuy/markets | List supported markets
*BestBuyApi* | [**bestbuySearchProducts**](docs/Api/BestBuyApi.md#bestbuysearchproducts) | **GET** /v1/bestbuy/search | Search products
*BingApi* | [**bingBingScraperHealthCheck**](docs/Api/BingApi.md#bingbingscraperhealthcheck) | **GET** /v1/bing/health | Bing scraper health check
*BingApi* | [**bingBingScraperHealthCheckHead**](docs/Api/BingApi.md#bingbingscraperhealthcheckhead) | **HEAD** /v1/bing/health | Bing scraper health check
*BingApi* | [**bingImageSearch**](docs/Api/BingApi.md#bingimagesearch) | **GET** /v1/bing/images | Image search
*BingApi* | [**bingListSupportedMarkets**](docs/Api/BingApi.md#binglistsupportedmarkets) | **GET** /v1/bing/markets | List supported markets
*BingApi* | [**bingNewsSearch**](docs/Api/BingApi.md#bingnewssearch) | **GET** /v1/bing/news | News search
*BingApi* | [**bingSearchSuggestions**](docs/Api/BingApi.md#bingsearchsuggestions) | **GET** /v1/bing/autocomplete | Search suggestions
*BingApi* | [**bingVideoSearch**](docs/Api/BingApi.md#bingvideosearch) | **GET** /v1/bing/videos | Video search
*BingApi* | [**bingWebSearch**](docs/Api/BingApi.md#bingwebsearch) | **GET** /v1/bing/search | Web search
*BookingApi* | [**bookingBookingScraperHealthCheck**](docs/Api/BookingApi.md#bookingbookingscraperhealthcheck) | **GET** /v1/booking/health | Booking scraper health check
*BookingApi* | [**bookingBookingScraperHealthCheckHead**](docs/Api/BookingApi.md#bookingbookingscraperhealthcheckhead) | **HEAD** /v1/booking/health | Booking scraper health check
*BookingApi* | [**bookingGetPropertyDetail**](docs/Api/BookingApi.md#bookinggetpropertydetail) | **GET** /v1/booking/properties/{country_code}/{slug} | Get property detail
*BookingApi* | [**bookingGetPropertyReviews**](docs/Api/BookingApi.md#bookinggetpropertyreviews) | **GET** /v1/booking/properties/{country_code}/{slug}/reviews | Get property reviews
*BookingApi* | [**bookingGetRoomTypesAndLiveRates**](docs/Api/BookingApi.md#bookinggetroomtypesandliverates) | **GET** /v1/booking/properties/{country_code}/{slug}/rooms | Get room types and live rates
*BookingApi* | [**bookingSearchDestinations**](docs/Api/BookingApi.md#bookingsearchdestinations) | **GET** /v1/booking/destinations | Search destinations
*BookingApi* | [**bookingSearchProperties**](docs/Api/BookingApi.md#bookingsearchproperties) | **GET** /v1/booking/search | Search properties
*BraveApi* | [**braveAutocomplete**](docs/Api/BraveApi.md#braveautocomplete) | **GET** /v1/brave/autocomplete | Autocomplete
*BraveApi* | [**braveImageSearch**](docs/Api/BraveApi.md#braveimagesearch) | **GET** /v1/brave/images | Image search
*BraveApi* | [**braveListSupportedLocales**](docs/Api/BraveApi.md#bravelistsupportedlocales) | **GET** /v1/brave/locales | List supported locales
*BraveApi* | [**braveNewsSearch**](docs/Api/BraveApi.md#bravenewssearch) | **GET** /v1/brave/news | News search
*BraveApi* | [**braveVideoSearch**](docs/Api/BraveApi.md#bravevideosearch) | **GET** /v1/brave/videos | Video search
*BraveApi* | [**braveWebSearch**](docs/Api/BraveApi.md#bravewebsearch) | **GET** /v1/brave/search | Web search
*ChatGPTApi* | [**chatgptAskChatgptAQuestion**](docs/Api/ChatGPTApi.md#chatgptaskchatgptaquestion) | **GET** /v1/chatgpt/ask | Ask ChatGPT a question
*ChatGPTApi* | [**chatgptAskChatgptAQuestionPost**](docs/Api/ChatGPTApi.md#chatgptaskchatgptaquestionpost) | **POST** /v1/chatgpt/ask | Ask ChatGPT a question (POST)
*ChatGPTApi* | [**chatgptChatgptScraperHealthCheck**](docs/Api/ChatGPTApi.md#chatgptchatgptscraperhealthcheck) | **GET** /v1/chatgpt/health | ChatGPT scraper health check
*ChatGPTApi* | [**chatgptChatgptScraperHealthCheckHead**](docs/Api/ChatGPTApi.md#chatgptchatgptscraperhealthcheckhead) | **HEAD** /v1/chatgpt/health | ChatGPT scraper health check
*ChatGPTApi* | [**chatgptListChatgptModels**](docs/Api/ChatGPTApi.md#chatgptlistchatgptmodels) | **GET** /v1/chatgpt/models | List ChatGPT models
*ChatGPTApi* | [**chatgptMeasureABrandSVisibilityInAChatgptAnswer**](docs/Api/ChatGPTApi.md#chatgptmeasureabrandsvisibilityinachatgptanswer) | **GET** /v1/chatgpt/brand-visibility | Measure a brand&#39;s visibility in a ChatGPT answer
*ChatGPTApi* | [**chatgptMeasureABrandSVisibilityInAChatgptAnswerPost**](docs/Api/ChatGPTApi.md#chatgptmeasureabrandsvisibilityinachatgptanswerpost) | **POST** /v1/chatgpt/brand-visibility | Measure a brand&#39;s visibility in a ChatGPT answer (POST)
*CopilotApi* | [**copilotAskCopilotAQuestion**](docs/Api/CopilotApi.md#copilotaskcopilotaquestion) | **GET** /v1/copilot/ask | Ask Copilot a question
*CopilotApi* | [**copilotAskCopilotAQuestionPost**](docs/Api/CopilotApi.md#copilotaskcopilotaquestionpost) | **POST** /v1/copilot/ask | Ask Copilot a question (POST)
*CopilotApi* | [**copilotCopilotScraperHealthCheck**](docs/Api/CopilotApi.md#copilotcopilotscraperhealthcheck) | **GET** /v1/copilot/health | Copilot scraper health check
*CopilotApi* | [**copilotCopilotScraperHealthCheckHead**](docs/Api/CopilotApi.md#copilotcopilotscraperhealthcheckhead) | **HEAD** /v1/copilot/health | Copilot scraper health check
*CopilotApi* | [**copilotListCopilotMarkets**](docs/Api/CopilotApi.md#copilotlistcopilotmarkets) | **GET** /v1/copilot/markets | List Copilot markets
*CopilotApi* | [**copilotMeasureABrandSVisibilityInACopilotAnswer**](docs/Api/CopilotApi.md#copilotmeasureabrandsvisibilityinacopilotanswer) | **GET** /v1/copilot/brand-visibility | Measure a brand&#39;s visibility in a Copilot answer
*CopilotApi* | [**copilotMeasureABrandSVisibilityInACopilotAnswerPost**](docs/Api/CopilotApi.md#copilotmeasureabrandsvisibilityinacopilotanswerpost) | **POST** /v1/copilot/brand-visibility | Measure a brand&#39;s visibility in a Copilot answer (POST)
*DepopApi* | [**depopDepopScraperHealthCheck**](docs/Api/DepopApi.md#depopdepopscraperhealthcheck) | **GET** /v1/depop/health | Depop scraper health check
*DepopApi* | [**depopDepopScraperHealthCheckHead**](docs/Api/DepopApi.md#depopdepopscraperhealthcheckhead) | **HEAD** /v1/depop/health | Depop scraper health check
*DepopApi* | [**depopGetAUserSProducts**](docs/Api/DepopApi.md#depopgetausersproducts) | **GET** /v1/depop/users/{username}/products | Get a user&#39;s products
*DepopApi* | [**depopGetProductDetail**](docs/Api/DepopApi.md#depopgetproductdetail) | **GET** /v1/depop/products/{product_id} | Get product detail
*DepopApi* | [**depopGetShopUserProfile**](docs/Api/DepopApi.md#depopgetshopuserprofile) | **GET** /v1/depop/users/{username} | Get shop/user profile
*DepopApi* | [**depopListMarkets**](docs/Api/DepopApi.md#depoplistmarkets) | **GET** /v1/depop/markets | List markets
*DepopApi* | [**depopSearchDepopProducts**](docs/Api/DepopApi.md#depopsearchdepopproducts) | **GET** /v1/depop/search | Search Depop products
*DuckDuckGoApi* | [**duckduckgoDuckduckgoScraperHealthCheck**](docs/Api/DuckDuckGoApi.md#duckduckgoduckduckgoscraperhealthcheck) | **GET** /v1/duckduckgo/health | DuckDuckGo scraper health check
*DuckDuckGoApi* | [**duckduckgoDuckduckgoScraperHealthCheckHead**](docs/Api/DuckDuckGoApi.md#duckduckgoduckduckgoscraperhealthcheckhead) | **HEAD** /v1/duckduckgo/health | DuckDuckGo scraper health check
*DuckDuckGoApi* | [**duckduckgoImageSearch**](docs/Api/DuckDuckGoApi.md#duckduckgoimagesearch) | **GET** /v1/duckduckgo/images | Image search
*DuckDuckGoApi* | [**duckduckgoInstantAnswer**](docs/Api/DuckDuckGoApi.md#duckduckgoinstantanswer) | **GET** /v1/duckduckgo/instant | Instant Answer
*DuckDuckGoApi* | [**duckduckgoListSupportedRegions**](docs/Api/DuckDuckGoApi.md#duckduckgolistsupportedregions) | **GET** /v1/duckduckgo/regions | List supported regions
*DuckDuckGoApi* | [**duckduckgoNewsSearch**](docs/Api/DuckDuckGoApi.md#duckduckgonewssearch) | **GET** /v1/duckduckgo/news | News search
*DuckDuckGoApi* | [**duckduckgoSearchSuggestions**](docs/Api/DuckDuckGoApi.md#duckduckgosearchsuggestions) | **GET** /v1/duckduckgo/autocomplete | Search suggestions
*DuckDuckGoApi* | [**duckduckgoVideoSearch**](docs/Api/DuckDuckGoApi.md#duckduckgovideosearch) | **GET** /v1/duckduckgo/videos | Video search
*DuckDuckGoApi* | [**duckduckgoWebSearch**](docs/Api/DuckDuckGoApi.md#duckduckgowebsearch) | **GET** /v1/duckduckgo/search | Web search
*EBayApi* | [**ebayBrowseACategory**](docs/Api/EBayApi.md#ebaybrowseacategory) | **GET** /v1/ebay/categories/{category_id}/items | Browse a category
*EBayApi* | [**ebayCompletedSoldListings**](docs/Api/EBayApi.md#ebaycompletedsoldlistings) | **GET** /v1/ebay/completed | Completed / sold listings
*EBayApi* | [**ebayEbayScraperHealthCheck**](docs/Api/EBayApi.md#ebayebayscraperhealthcheck) | **GET** /v1/ebay/health | eBay scraper health check
*EBayApi* | [**ebayEbayScraperHealthCheckHead**](docs/Api/EBayApi.md#ebayebayscraperhealthcheckhead) | **HEAD** /v1/ebay/health | eBay scraper health check
*EBayApi* | [**ebayGetItemDetail**](docs/Api/EBayApi.md#ebaygetitemdetail) | **GET** /v1/ebay/items/{item_id} | Get item detail
*EBayApi* | [**ebayGetItemReviews**](docs/Api/EBayApi.md#ebaygetitemreviews) | **GET** /v1/ebay/items/{item_id}/reviews | Get item reviews
*EBayApi* | [**ebayGetSellerFeedback**](docs/Api/EBayApi.md#ebaygetsellerfeedback) | **GET** /v1/ebay/sellers/{username}/feedback | Get seller feedback
*EBayApi* | [**ebayGetSellerListings**](docs/Api/EBayApi.md#ebaygetsellerlistings) | **GET** /v1/ebay/sellers/{username}/items | Get seller listings
*EBayApi* | [**ebayGetSellerProfile**](docs/Api/EBayApi.md#ebaygetsellerprofile) | **GET** /v1/ebay/sellers/{username} | Get seller profile
*EBayApi* | [**ebayKeywordSuggestions**](docs/Api/EBayApi.md#ebaykeywordsuggestions) | **GET** /v1/ebay/autocomplete | Keyword suggestions
*EBayApi* | [**ebayListCategories**](docs/Api/EBayApi.md#ebaylistcategories) | **GET** /v1/ebay/categories | List categories
*EBayApi* | [**ebayListMarkets**](docs/Api/EBayApi.md#ebaylistmarkets) | **GET** /v1/ebay/markets | List markets
*EBayApi* | [**ebaySearchByImage**](docs/Api/EBayApi.md#ebaysearchbyimage) | **POST** /v1/ebay/search/by-image | Search by image
*EBayApi* | [**ebaySearchListings**](docs/Api/EBayApi.md#ebaysearchlistings) | **GET** /v1/ebay/search | Search listings
*EtsyApi* | [**etsyGetCategories**](docs/Api/EtsyApi.md#etsygetcategories) | **GET** /v1/etsy/categories | Get categories
*EtsyApi* | [**etsyGetListingDetail**](docs/Api/EtsyApi.md#etsygetlistingdetail) | **GET** /v1/etsy/listings/{listing_id} | Get listing detail
*EtsyApi* | [**etsyGetListingReviews**](docs/Api/EtsyApi.md#etsygetlistingreviews) | **GET** /v1/etsy/listings/{listing_id}/reviews | Get listing reviews
*EtsyApi* | [**etsyGetSearchSuggestions**](docs/Api/EtsyApi.md#etsygetsearchsuggestions) | **GET** /v1/etsy/autocomplete | Get search suggestions
*EtsyApi* | [**etsyGetShopListings**](docs/Api/EtsyApi.md#etsygetshoplistings) | **GET** /v1/etsy/shops/{shop_name}/listings | Get shop listings
*EtsyApi* | [**etsyGetShopProfile**](docs/Api/EtsyApi.md#etsygetshopprofile) | **GET** /v1/etsy/shops/{shop_name} | Get shop profile
*EtsyApi* | [**etsyGetShopReviews**](docs/Api/EtsyApi.md#etsygetshopreviews) | **GET** /v1/etsy/shops/{shop_name}/reviews | Get shop reviews
*EtsyApi* | [**etsySearchListings**](docs/Api/EtsyApi.md#etsysearchlistings) | **GET** /v1/etsy/search | Search listings
*FacebookApi* | [**facebookBrowseAMarketplaceCategory**](docs/Api/FacebookApi.md#facebookbrowseamarketplacecategory) | **GET** /v1/facebook/marketplace/category/{category} | Browse a Marketplace category
*FacebookApi* | [**facebookGetAMarketplaceItem**](docs/Api/FacebookApi.md#facebookgetamarketplaceitem) | **GET** /v1/facebook/marketplace/item/{item_id} | Get a Marketplace item
*FacebookApi* | [**facebookGetAdvertiserPageInfo**](docs/Api/FacebookApi.md#facebookgetadvertiserpageinfo) | **GET** /v1/facebook/ads/pages/{page_id} | Get advertiser page info
*FacebookApi* | [**facebookGetAnAd**](docs/Api/FacebookApi.md#facebookgetanad) | **GET** /v1/facebook/ads/{ad_archive_id} | Get an ad
*FacebookApi* | [**facebookGetGroupDetail**](docs/Api/FacebookApi.md#facebookgetgroupdetail) | **GET** /v1/facebook/groups/{group_id} | Get group detail
*FacebookApi* | [**facebookGetGroupPosts**](docs/Api/FacebookApi.md#facebookgetgroupposts) | **GET** /v1/facebook/groups/{group_id}/posts | Get group posts
*FacebookApi* | [**facebookGetPageDetail**](docs/Api/FacebookApi.md#facebookgetpagedetail) | **GET** /v1/facebook/pages/{identifier} | Get page detail
*FacebookApi* | [**facebookGetPagePosts**](docs/Api/FacebookApi.md#facebookgetpageposts) | **GET** /v1/facebook/pages/{identifier}/posts | Get page posts
*FacebookApi* | [**facebookGetPostComments**](docs/Api/FacebookApi.md#facebookgetpostcomments) | **GET** /v1/facebook/posts/{post_id}/comments | Get post comments
*FacebookApi* | [**facebookGetPostDetail**](docs/Api/FacebookApi.md#facebookgetpostdetail) | **GET** /v1/facebook/posts/{post_id} | Get post detail
*FacebookApi* | [**facebookGetProfileDetail**](docs/Api/FacebookApi.md#facebookgetprofiledetail) | **GET** /v1/facebook/profiles/{identifier} | Get profile detail
*FacebookApi* | [**facebookGetProfilePosts**](docs/Api/FacebookApi.md#facebookgetprofileposts) | **GET** /v1/facebook/profiles/{identifier}/posts | Get profile posts
*FacebookApi* | [**facebookListCategories**](docs/Api/FacebookApi.md#facebooklistcategories) | **GET** /v1/facebook/marketplace/categories | List categories
*FacebookApi* | [**facebookListLocations**](docs/Api/FacebookApi.md#facebooklistlocations) | **GET** /v1/facebook/marketplace/locations | List locations
*FacebookApi* | [**facebookResolveATownPostcodeToAMarketplaceLocation**](docs/Api/FacebookApi.md#facebookresolveatownpostcodetoamarketplacelocation) | **GET** /v1/facebook/marketplace/locations/resolve | Resolve a town/postcode to a Marketplace location
*FacebookApi* | [**facebookSearchAdvertiserPages**](docs/Api/FacebookApi.md#facebooksearchadvertiserpages) | **GET** /v1/facebook/ads/pages/search | Search advertiser pages
*FacebookApi* | [**facebookSearchEvents**](docs/Api/FacebookApi.md#facebooksearchevents) | **GET** /v1/facebook/search/events | Search events
*FacebookApi* | [**facebookSearchEverything**](docs/Api/FacebookApi.md#facebooksearcheverything) | **GET** /v1/facebook/search | Search everything
*FacebookApi* | [**facebookSearchGroups**](docs/Api/FacebookApi.md#facebooksearchgroups) | **GET** /v1/facebook/search/groups | Search groups
*FacebookApi* | [**facebookSearchMarketplace**](docs/Api/FacebookApi.md#facebooksearchmarketplace) | **GET** /v1/facebook/marketplace/search | Search Marketplace
*FacebookApi* | [**facebookSearchPages**](docs/Api/FacebookApi.md#facebooksearchpages) | **GET** /v1/facebook/search/pages | Search Pages
*FacebookApi* | [**facebookSearchPeople**](docs/Api/FacebookApi.md#facebooksearchpeople) | **GET** /v1/facebook/search/people | Search people
*FacebookApi* | [**facebookSearchPlaces**](docs/Api/FacebookApi.md#facebooksearchplaces) | **GET** /v1/facebook/search/places | Search places
*FacebookApi* | [**facebookSearchPosts**](docs/Api/FacebookApi.md#facebooksearchposts) | **GET** /v1/facebook/search/posts | Search posts
*FacebookApi* | [**facebookSearchTheAdLibrary**](docs/Api/FacebookApi.md#facebooksearchtheadlibrary) | **GET** /v1/facebook/ads/search | Search the Ad Library
*FeedbackApi* | [**feedbackReportABugOrSendFeedback**](docs/Api/FeedbackApi.md#feedbackreportabugorsendfeedback) | **POST** /v1/feedback | Report a bug or send feedback
*GeminiApi* | [**geminiAskGeminiAQuestion**](docs/Api/GeminiApi.md#geminiaskgeminiaquestion) | **GET** /v1/gemini/ask | Ask Gemini a question
*GeminiApi* | [**geminiAskGeminiAQuestionPost**](docs/Api/GeminiApi.md#geminiaskgeminiaquestionpost) | **POST** /v1/gemini/ask | Ask Gemini a question (POST)
*GeminiApi* | [**geminiGeminiScraperHealthCheck**](docs/Api/GeminiApi.md#geminigeminiscraperhealthcheck) | **GET** /v1/gemini/health | Gemini scraper health check
*GeminiApi* | [**geminiGeminiScraperHealthCheckHead**](docs/Api/GeminiApi.md#geminigeminiscraperhealthcheckhead) | **HEAD** /v1/gemini/health | Gemini scraper health check
*GeminiApi* | [**geminiMeasureABrandSVisibilityInAGeminiAnswer**](docs/Api/GeminiApi.md#geminimeasureabrandsvisibilityinageminianswer) | **GET** /v1/gemini/brand-visibility | Measure a brand&#39;s visibility in a Gemini answer
*GeminiApi* | [**geminiMeasureABrandSVisibilityInAGeminiAnswerPost**](docs/Api/GeminiApi.md#geminimeasureabrandsvisibilityinageminianswerpost) | **POST** /v1/gemini/brand-visibility | Measure a brand&#39;s visibility in a Gemini answer (POST)
*GitHubApi* | [**githubGetProfile**](docs/Api/GitHubApi.md#githubgetprofile) | **GET** /v1/github/profiles/{username} | Get profile
*GitHubApi* | [**githubGetRepository**](docs/Api/GitHubApi.md#githubgetrepository) | **GET** /v1/github/repositories/{owner}/{repo} | Get repository
*GoogleApi* | [**googleFlightBookingOptions**](docs/Api/GoogleApi.md#googleflightbookingoptions) | **GET** /v1/google/flights/booking_options | Flight booking options
*GoogleApi* | [**googleGetAnAd**](docs/Api/GoogleApi.md#googlegetanad) | **GET** /v1/google/ads/creative | Get an ad
*GoogleApi* | [**googleGetAnAdvertiser**](docs/Api/GoogleApi.md#googlegetanadvertiser) | **GET** /v1/google/ads/advertiser | Get an advertiser
*GoogleApi* | [**googleGetAuthorCitationsPerYearChart**](docs/Api/GoogleApi.md#googlegetauthorcitationsperyearchart) | **GET** /v1/google/scholar/author/citation | Get author citations-per-year chart
*GoogleApi* | [**googleGetBusinessPosts**](docs/Api/GoogleApi.md#googlegetbusinessposts) | **GET** /v1/google/maps/posts | Get business posts
*GoogleApi* | [**googleGetCitationFormatsForAScholarPaper**](docs/Api/GoogleApi.md#googlegetcitationformatsforascholarpaper) | **GET** /v1/google/scholar/cite | Get citation formats for a Scholar paper
*GoogleApi* | [**googleGetPlaceDetails**](docs/Api/GoogleApi.md#googlegetplacedetails) | **GET** /v1/google/maps/place | Get place details
*GoogleApi* | [**googleGetPlacePhotos**](docs/Api/GoogleApi.md#googlegetplacephotos) | **GET** /v1/google/maps/photos | Get place photos
*GoogleApi* | [**googleGetPlaceReviews**](docs/Api/GoogleApi.md#googlegetplacereviews) | **GET** /v1/google/maps/reviews | Get place reviews
*GoogleApi* | [**googleGetScholarAuthorProfile**](docs/Api/GoogleApi.md#googlegetscholarauthorprofile) | **GET** /v1/google/scholar/author | Get Scholar author profile
*GoogleApi* | [**googleGetStockIndexQuote**](docs/Api/GoogleApi.md#googlegetstockindexquote) | **GET** /v1/google/finance/quote | Get stock/index quote
*GoogleApi* | [**googleGoogleAiModeSearch**](docs/Api/GoogleApi.md#googlegoogleaimodesearch) | **GET** /v1/google/ai-mode/search | Google AI Mode search
*GoogleApi* | [**googleGoogleAiOverviewInlineSerpBlock**](docs/Api/GoogleApi.md#googlegoogleaioverviewinlineserpblock) | **GET** /v1/google/ai-overview | Google AI Overview (inline SERP block)
*GoogleApi* | [**googleGoogleFlightsCalendarCheapestFarePerDate**](docs/Api/GoogleApi.md#googlegoogleflightscalendarcheapestfareperdate) | **GET** /v1/google/flights/calendar | Google Flights calendar — cheapest fare per date
*GoogleApi* | [**googleGoogleFlightsSearch**](docs/Api/GoogleApi.md#googlegoogleflightssearch) | **GET** /v1/google/flights/search | Google Flights search
*GoogleApi* | [**googleGoogleLensVisualSearch**](docs/Api/GoogleApi.md#googlegooglelensvisualsearch) | **GET** /v1/google/lens/search | Google Lens visual search
*GoogleApi* | [**googleGoogleLightWebSearch**](docs/Api/GoogleApi.md#googlegooglelightwebsearch) | **GET** /v1/google/light/search | Google Light web search
*GoogleApi* | [**googleGoogleScraperHealthCheck**](docs/Api/GoogleApi.md#googlegooglescraperhealthcheck) | **GET** /v1/google/health | Google scraper health check
*GoogleApi* | [**googleGoogleScraperHealthCheckHead**](docs/Api/GoogleApi.md#googlegooglescraperhealthcheckhead) | **HEAD** /v1/google/health | Google scraper health check
*GoogleApi* | [**googleGoogleSearchSuggestions**](docs/Api/GoogleApi.md#googlegooglesearchsuggestions) | **GET** /v1/google/autocomplete | Google search suggestions
*GoogleApi* | [**googleGoogleShortsSearch**](docs/Api/GoogleApi.md#googlegoogleshortssearch) | **GET** /v1/google/shorts/search | Google Shorts search
*GoogleApi* | [**googleGoogleWebSearch**](docs/Api/GoogleApi.md#googlegooglewebsearch) | **GET** /v1/google/search | Google web search
*GoogleApi* | [**googleHotelDetails**](docs/Api/GoogleApi.md#googlehoteldetails) | **GET** /v1/google/hotels/details | Hotel details
*GoogleApi* | [**googleImmersiveProductDetail**](docs/Api/GoogleApi.md#googleimmersiveproductdetail) | **GET** /v1/google/products/detail | Immersive product detail
*GoogleApi* | [**googleInterestByRegion**](docs/Api/GoogleApi.md#googleinterestbyregion) | **GET** /v1/google/trends/regions | Interest by region
*GoogleApi* | [**googleInterestOverTime**](docs/Api/GoogleApi.md#googleinterestovertime) | **GET** /v1/google/trends/interest | Interest over time
*GoogleApi* | [**googleMultiSellerOffersByBarcode**](docs/Api/GoogleApi.md#googlemultiselleroffersbybarcode) | **GET** /v1/google/shopping/offers | Multi-seller offers by barcode
*GoogleApi* | [**googleNewsByTopic**](docs/Api/GoogleApi.md#googlenewsbytopic) | **GET** /v1/google/news/topics | News by topic
*GoogleApi* | [**googlePatentDetails**](docs/Api/GoogleApi.md#googlepatentdetails) | **GET** /v1/google/patents/detail | Patent details
*GoogleApi* | [**googleRelatedTopicsQueries**](docs/Api/GoogleApi.md#googlerelatedtopicsqueries) | **GET** /v1/google/trends/related | Related topics &amp; queries
*GoogleApi* | [**googleResolve**](docs/Api/GoogleApi.md#googleresolve) | **POST** /v1/google/resolve | Resolve
*GoogleApi* | [**googleSearchAds**](docs/Api/GoogleApi.md#googlesearchads) | **GET** /v1/google/ads/search | Search ads
*GoogleApi* | [**googleSearchAdvertisers**](docs/Api/GoogleApi.md#googlesearchadvertisers) | **GET** /v1/google/ads/advertisers | Search advertisers
*GoogleApi* | [**googleSearchGoogleImages**](docs/Api/GoogleApi.md#googlesearchgoogleimages) | **GET** /v1/google/images/search | Search Google Images
*GoogleApi* | [**googleSearchGoogleJobs**](docs/Api/GoogleApi.md#googlesearchgooglejobs) | **GET** /v1/google/jobs/search | Search Google Jobs
*GoogleApi* | [**googleSearchGoogleMapsPlaces**](docs/Api/GoogleApi.md#googlesearchgooglemapsplaces) | **GET** /v1/google/maps/search | Search Google Maps places
*GoogleApi* | [**googleSearchGoogleNews**](docs/Api/GoogleApi.md#googlesearchgooglenews) | **GET** /v1/google/news/search | Search Google News
*GoogleApi* | [**googleSearchGoogleScholar**](docs/Api/GoogleApi.md#googlesearchgooglescholar) | **GET** /v1/google/scholar/search | Search Google Scholar
*GoogleApi* | [**googleSearchGoogleTrends**](docs/Api/GoogleApi.md#googlesearchgoogletrends) | **GET** /v1/google/trends/search | Search Google Trends
*GoogleApi* | [**googleSearchGoogleVideos**](docs/Api/GoogleApi.md#googlesearchgooglevideos) | **GET** /v1/google/videos/search | Search Google Videos
*GoogleApi* | [**googleSearchHotels**](docs/Api/GoogleApi.md#googlesearchhotels) | **GET** /v1/google/hotels/search | Search hotels
*GoogleApi* | [**googleSearchPatents**](docs/Api/GoogleApi.md#googlesearchpatents) | **GET** /v1/google/patents/search | Search patents
*GoogleApi* | [**googleSearchProducts**](docs/Api/GoogleApi.md#googlesearchproducts) | **GET** /v1/google/shopping/search | Search products
*GoogleApi* | [**googleSearchScholarAuthorProfiles**](docs/Api/GoogleApi.md#googlesearchscholarauthorprofiles) | **GET** /v1/google/scholar/profiles | Search Scholar author profiles
*GoogleApi* | [**googleTrendingNews**](docs/Api/GoogleApi.md#googletrendingnews) | **GET** /v1/google/news/trending | Trending news
*GoogleApi* | [**googleTrendingNow**](docs/Api/GoogleApi.md#googletrendingnow) | **GET** /v1/google/trends/trending-now | Trending now
*GoogleApi* | [**googleTrendingSearches**](docs/Api/GoogleApi.md#googletrendingsearches) | **GET** /v1/google/trends/trending | Trending searches
*GoogleApi* | [**googleTrendsTopicAutocomplete**](docs/Api/GoogleApi.md#googletrendstopicautocomplete) | **GET** /v1/google/trends/autocomplete | Trends topic autocomplete
*GooglePlayApi* | [**googlePlayBrowseACategory**](docs/Api/GooglePlayApi.md#googleplaybrowseacategory) | **GET** /v1/google-play/categories/{category_id} | Browse a category
*GooglePlayApi* | [**googlePlayGetAppDetail**](docs/Api/GooglePlayApi.md#googleplaygetappdetail) | **GET** /v1/google-play/apps/{app_id} | Get app detail
*GooglePlayApi* | [**googlePlayGetAppPermissions**](docs/Api/GooglePlayApi.md#googleplaygetapppermissions) | **GET** /v1/google-play/apps/{app_id}/permissions | Get app permissions
*GooglePlayApi* | [**googlePlayGetAppReviews**](docs/Api/GooglePlayApi.md#googleplaygetappreviews) | **GET** /v1/google-play/apps/{app_id}/reviews | Get app reviews
*GooglePlayApi* | [**googlePlayGetDeveloperApps**](docs/Api/GooglePlayApi.md#googleplaygetdeveloperapps) | **GET** /v1/google-play/developers/{developer} | Get developer apps
*GooglePlayApi* | [**googlePlayGetSimilarApps**](docs/Api/GooglePlayApi.md#googleplaygetsimilarapps) | **GET** /v1/google-play/apps/{app_id}/similar | Get similar apps
*GooglePlayApi* | [**googlePlayListCategories**](docs/Api/GooglePlayApi.md#googleplaylistcategories) | **GET** /v1/google-play/categories | List categories
*GooglePlayApi* | [**googlePlayListMarkets**](docs/Api/GooglePlayApi.md#googleplaylistmarkets) | **GET** /v1/google-play/markets | List markets
*GooglePlayApi* | [**googlePlaySearchApps**](docs/Api/GooglePlayApi.md#googleplaysearchapps) | **GET** /v1/google-play/search | Search apps
*GooglePlayApi* | [**googlePlayTopCharts**](docs/Api/GooglePlayApi.md#googleplaytopcharts) | **GET** /v1/google-play/collections/{collection} | Top charts
*GrokApi* | [**grokAskGrokAQuestion**](docs/Api/GrokApi.md#grokaskgrokaquestion) | **GET** /v1/grok/ask | Ask Grok a question
*GrokApi* | [**grokAskGrokAQuestionPost**](docs/Api/GrokApi.md#grokaskgrokaquestionpost) | **POST** /v1/grok/ask | Ask Grok a question (POST)
*GrokApi* | [**grokGetAGrokConversation**](docs/Api/GrokApi.md#grokgetagrokconversation) | **GET** /v1/grok/conversations/{conversation_id} | Get a Grok conversation
*GrokApi* | [**grokGrokScraperHealthCheck**](docs/Api/GrokApi.md#grokgrokscraperhealthcheck) | **GET** /v1/grok/health | Grok scraper health check
*GrokApi* | [**grokGrokScraperHealthCheckHead**](docs/Api/GrokApi.md#grokgrokscraperhealthcheckhead) | **HEAD** /v1/grok/health | Grok scraper health check
*GrokApi* | [**grokListGrokAssistantModes**](docs/Api/GrokApi.md#groklistgrokassistantmodes) | **GET** /v1/grok/models | List Grok assistant modes
*GrokApi* | [**grokMeasureBrandVisibilityInGrok**](docs/Api/GrokApi.md#grokmeasurebrandvisibilityingrok) | **GET** /v1/grok/brand-visibility | Measure brand visibility in Grok
*GrokApi* | [**grokMeasureBrandVisibilityInGrokPost**](docs/Api/GrokApi.md#grokmeasurebrandvisibilityingrokpost) | **POST** /v1/grok/brand-visibility | Measure brand visibility in Grok (POST)
*GumtreeApi* | [**gumtreeGetListing**](docs/Api/GumtreeApi.md#gumtreegetlisting) | **GET** /v1/gumtree/listings/{listing_id} | Get listing
*GumtreeApi* | [**gumtreeGetSearchFilters**](docs/Api/GumtreeApi.md#gumtreegetsearchfilters) | **GET** /v1/gumtree/search/filters | Get search filters
*GumtreeApi* | [**gumtreeGetSellerListings**](docs/Api/GumtreeApi.md#gumtreegetsellerlistings) | **GET** /v1/gumtree/listings/{listing_id}/seller-listings | Get seller listings
*GumtreeApi* | [**gumtreeGumtreeScraperHealthCheck**](docs/Api/GumtreeApi.md#gumtreegumtreescraperhealthcheck) | **GET** /v1/gumtree/health | Gumtree scraper health check
*GumtreeApi* | [**gumtreeGumtreeScraperHealthCheckHead**](docs/Api/GumtreeApi.md#gumtreegumtreescraperhealthcheckhead) | **HEAD** /v1/gumtree/health | Gumtree scraper health check
*GumtreeApi* | [**gumtreeListCategories**](docs/Api/GumtreeApi.md#gumtreelistcategories) | **GET** /v1/gumtree/categories | List categories
*GumtreeApi* | [**gumtreeListLocations**](docs/Api/GumtreeApi.md#gumtreelistlocations) | **GET** /v1/gumtree/locations | List locations
*GumtreeApi* | [**gumtreeListMarkets**](docs/Api/GumtreeApi.md#gumtreelistmarkets) | **GET** /v1/gumtree/markets | List markets
*GumtreeApi* | [**gumtreeLocationSuggestions**](docs/Api/GumtreeApi.md#gumtreelocationsuggestions) | **GET** /v1/gumtree/locations/autocomplete | Location suggestions
*GumtreeApi* | [**gumtreeSearchListings**](docs/Api/GumtreeApi.md#gumtreesearchlistings) | **GET** /v1/gumtree/search | Search listings
*GumtreeApi* | [**gumtreeSearchSuggestions**](docs/Api/GumtreeApi.md#gumtreesearchsuggestions) | **GET** /v1/gumtree/autocomplete | Search suggestions
*IdealistaApi* | [**idealistaAgencyByPhone**](docs/Api/IdealistaApi.md#idealistaagencybyphone) | **GET** /v1/idealista/agency/by-phone/{phone} | Agency by phone
*IdealistaApi* | [**idealistaAgencyProfileListings**](docs/Api/IdealistaApi.md#idealistaagencyprofilelistings) | **GET** /v1/idealista/agency/{short_name} | Agency profile + listings
*IdealistaApi* | [**idealistaGetListingEngagementStats**](docs/Api/IdealistaApi.md#idealistagetlistingengagementstats) | **GET** /v1/idealista/properties/{property_code}/stats | Get listing engagement stats
*IdealistaApi* | [**idealistaGetPropertyDetail**](docs/Api/IdealistaApi.md#idealistagetpropertydetail) | **GET** /v1/idealista/properties/{property_code} | Get property detail
*IdealistaApi* | [**idealistaIdealistaScraperHealthCheck**](docs/Api/IdealistaApi.md#idealistaidealistascraperhealthcheck) | **GET** /v1/idealista/health | Idealista scraper health check
*IdealistaApi* | [**idealistaIdealistaScraperHealthCheckHead**](docs/Api/IdealistaApi.md#idealistaidealistascraperhealthcheckhead) | **HEAD** /v1/idealista/health | Idealista scraper health check
*IdealistaApi* | [**idealistaListMarkets**](docs/Api/IdealistaApi.md#idealistalistmarkets) | **GET** /v1/idealista/markets | List markets
*IdealistaApi* | [**idealistaResolveLocations**](docs/Api/IdealistaApi.md#idealistaresolvelocations) | **GET** /v1/idealista/suggest | Resolve locations
*IdealistaApi* | [**idealistaSearchAllBeatsResultCap**](docs/Api/IdealistaApi.md#idealistasearchallbeatsresultcap) | **GET** /v1/idealista/search/all | Search all (beats result cap)
*IdealistaApi* | [**idealistaSearchListings**](docs/Api/IdealistaApi.md#idealistasearchlistings) | **GET** /v1/idealista/search | Search listings
*ImmobiliareApi* | [**immobiliareGetAgencyProfile**](docs/Api/ImmobiliareApi.md#immobiliaregetagencyprofile) | **GET** /v1/immobiliare/agencies/{agency_id} | Get agency profile
*ImmobiliareApi* | [**immobiliareGetAnAgencySListings**](docs/Api/ImmobiliareApi.md#immobiliaregetanagencyslistings) | **GET** /v1/immobiliare/agencies/{agency_id}/listings | Get an agency&#39;s listings
*ImmobiliareApi* | [**immobiliareGetListingDetail**](docs/Api/ImmobiliareApi.md#immobiliaregetlistingdetail) | **GET** /v1/immobiliare/listings/{listing_id} | Get listing detail
*ImmobiliareApi* | [**immobiliareImmobiliareScraperHealthCheck**](docs/Api/ImmobiliareApi.md#immobiliareimmobiliarescraperhealthcheck) | **GET** /v1/immobiliare/health | Immobiliare scraper health check
*ImmobiliareApi* | [**immobiliareImmobiliareScraperHealthCheckHead**](docs/Api/ImmobiliareApi.md#immobiliareimmobiliarescraperhealthcheckhead) | **HEAD** /v1/immobiliare/health | Immobiliare scraper health check
*ImmobiliareApi* | [**immobiliareListFilterEnums**](docs/Api/ImmobiliareApi.md#immobiliarelistfilterenums) | **GET** /v1/immobiliare/reference | List filter enums
*ImmobiliareApi* | [**immobiliareListMarkets**](docs/Api/ImmobiliareApi.md#immobiliarelistmarkets) | **GET** /v1/immobiliare/markets | List markets
*ImmobiliareApi* | [**immobiliareLocationAutocomplete**](docs/Api/ImmobiliareApi.md#immobiliarelocationautocomplete) | **GET** /v1/immobiliare/autocomplete | Location autocomplete
*ImmobiliareApi* | [**immobiliarePriceMTimeSeries**](docs/Api/ImmobiliareApi.md#immobiliarepricemtimeseries) | **GET** /v1/immobiliare/market-insights/prices | Price €/m² time series
*ImmobiliareApi* | [**immobiliareSearchListings**](docs/Api/ImmobiliareApi.md#immobiliaresearchlistings) | **GET** /v1/immobiliare/search | Search listings
*InstagramApi* | [**instagramAboutThisAccount**](docs/Api/InstagramApi.md#instagramaboutthisaccount) | **GET** /v1/instagram/users/{username}/about | About this account
*InstagramApi* | [**instagramBlendedTopSearch**](docs/Api/InstagramApi.md#instagramblendedtopsearch) | **GET** /v1/instagram/search/top | Blended top search
*InstagramApi* | [**instagramGetActiveStories**](docs/Api/InstagramApi.md#instagramgetactivestories) | **GET** /v1/instagram/users/{username}/stories | Get active stories
*InstagramApi* | [**instagramGetAudioTrack**](docs/Api/InstagramApi.md#instagramgetaudiotrack) | **GET** /v1/instagram/audio/{audio_id} | Get audio track
*InstagramApi* | [**instagramGetCommentReplies**](docs/Api/InstagramApi.md#instagramgetcommentreplies) | **GET** /v1/instagram/media/{code}/comments/{comment_id}/replies | Get comment replies
*InstagramApi* | [**instagramGetComments**](docs/Api/InstagramApi.md#instagramgetcomments) | **GET** /v1/instagram/media/{code}/comments | Get comments
*InstagramApi* | [**instagramGetFollowers**](docs/Api/InstagramApi.md#instagramgetfollowers) | **GET** /v1/instagram/users/{username}/followers | Get followers
*InstagramApi* | [**instagramGetFollowing**](docs/Api/InstagramApi.md#instagramgetfollowing) | **GET** /v1/instagram/users/{username}/following | Get following
*InstagramApi* | [**instagramGetHashtagInfo**](docs/Api/InstagramApi.md#instagramgethashtaginfo) | **GET** /v1/instagram/hashtags/{tag} | Get hashtag info
*InstagramApi* | [**instagramGetHighlight**](docs/Api/InstagramApi.md#instagramgethighlight) | **GET** /v1/instagram/highlights/{highlight_pk} | Get highlight
*InstagramApi* | [**instagramGetHighlights**](docs/Api/InstagramApi.md#instagramgethighlights) | **GET** /v1/instagram/users/{username}/highlights | Get highlights
*InstagramApi* | [**instagramGetLikers**](docs/Api/InstagramApi.md#instagramgetlikers) | **GET** /v1/instagram/media/{code}/likers | Get likers
*InstagramApi* | [**instagramGetLocation**](docs/Api/InstagramApi.md#instagramgetlocation) | **GET** /v1/instagram/locations/{location_pk} | Get location
*InstagramApi* | [**instagramGetOembed**](docs/Api/InstagramApi.md#instagramgetoembed) | **GET** /v1/instagram/media/{code}/oembed | Get oEmbed
*InstagramApi* | [**instagramGetPinnedPosts**](docs/Api/InstagramApi.md#instagramgetpinnedposts) | **GET** /v1/instagram/users/{username}/pinned | Get pinned posts
*InstagramApi* | [**instagramGetPostReelDetail**](docs/Api/InstagramApi.md#instagramgetpostreeldetail) | **GET** /v1/instagram/media/{code} | Get post/reel detail
*InstagramApi* | [**instagramGetProfile**](docs/Api/InstagramApi.md#instagramgetprofile) | **GET** /v1/instagram/users/{username} | Get profile
*InstagramApi* | [**instagramGetStory**](docs/Api/InstagramApi.md#instagramgetstory) | **GET** /v1/instagram/stories/{story_pk} | Get story
*InstagramApi* | [**instagramGetTaggedPosts**](docs/Api/InstagramApi.md#instagramgettaggedposts) | **GET** /v1/instagram/users/{username}/tagged | Get tagged posts
*InstagramApi* | [**instagramGetUserPosts**](docs/Api/InstagramApi.md#instagramgetuserposts) | **GET** /v1/instagram/users/{username}/posts | Get user posts
*InstagramApi* | [**instagramGetUserReels**](docs/Api/InstagramApi.md#instagramgetuserreels) | **GET** /v1/instagram/users/{username}/reels | Get user reels
*InstagramApi* | [**instagramGetUserVideos**](docs/Api/InstagramApi.md#instagramgetuservideos) | **GET** /v1/instagram/users/{username}/videos | Get user videos
*InstagramApi* | [**instagramHashtagReels**](docs/Api/InstagramApi.md#instagramhashtagreels) | **GET** /v1/instagram/hashtags/{tag}/reels | Hashtag reels
*InstagramApi* | [**instagramHealth**](docs/Api/InstagramApi.md#instagramhealth) | **GET** /v1/instagram/health | Health
*InstagramApi* | [**instagramHealthHead**](docs/Api/InstagramApi.md#instagramhealthhead) | **HEAD** /v1/instagram/health | Health
*InstagramApi* | [**instagramMediaUsingAnAudioTrack**](docs/Api/InstagramApi.md#instagrammediausinganaudiotrack) | **GET** /v1/instagram/audio/{audio_id}/media | Media using an audio track
*InstagramApi* | [**instagramRecentHashtagPosts**](docs/Api/InstagramApi.md#instagramrecenthashtagposts) | **GET** /v1/instagram/hashtags/{tag}/recent | Recent hashtag posts
*InstagramApi* | [**instagramRecentLocationPosts**](docs/Api/InstagramApi.md#instagramrecentlocationposts) | **GET** /v1/instagram/locations/{location_pk}/recent | Recent location posts
*InstagramApi* | [**instagramRelatedProfiles**](docs/Api/InstagramApi.md#instagramrelatedprofiles) | **GET** /v1/instagram/users/{username}/related | Related profiles
*InstagramApi* | [**instagramSearchFollowers**](docs/Api/InstagramApi.md#instagramsearchfollowers) | **GET** /v1/instagram/users/{username}/followers/search | Search followers
*InstagramApi* | [**instagramSearchHashtags**](docs/Api/InstagramApi.md#instagramsearchhashtags) | **GET** /v1/instagram/search/hashtags | Search hashtags
*InstagramApi* | [**instagramSearchLocations**](docs/Api/InstagramApi.md#instagramsearchlocations) | **GET** /v1/instagram/locations/search | Search locations
*InstagramApi* | [**instagramSearchMusic**](docs/Api/InstagramApi.md#instagramsearchmusic) | **GET** /v1/instagram/search/music | Search music
*InstagramApi* | [**instagramSearchReels**](docs/Api/InstagramApi.md#instagramsearchreels) | **GET** /v1/instagram/search/reels | Search reels
*InstagramApi* | [**instagramSearchSuggestions**](docs/Api/InstagramApi.md#instagramsearchsuggestions) | **GET** /v1/instagram/search/autocomplete | Search suggestions
*InstagramApi* | [**instagramSearchUsers**](docs/Api/InstagramApi.md#instagramsearchusers) | **GET** /v1/instagram/search/users | Search users
*InstagramApi* | [**instagramTopHashtagPosts**](docs/Api/InstagramApi.md#instagramtophashtagposts) | **GET** /v1/instagram/hashtags/{tag}/top | Top hashtag posts
*InstagramApi* | [**instagramTopLocationPosts**](docs/Api/InstagramApi.md#instagramtoplocationposts) | **GET** /v1/instagram/locations/{location_pk}/top | Top location posts
*InstagramApi* | [**instagramTrendingAudio**](docs/Api/InstagramApi.md#instagramtrendingaudio) | **GET** /v1/instagram/audio/trending | Trending audio
*KayakApi* | [**kayakExploreDestinations**](docs/Api/KayakApi.md#kayakexploredestinations) | **GET** /v1/kayak/flights/explore | Explore destinations
*KayakApi* | [**kayakFindPlaces**](docs/Api/KayakApi.md#kayakfindplaces) | **GET** /v1/kayak/places | Find places
*KayakApi* | [**kayakGetCarPriceCalendar**](docs/Api/KayakApi.md#kayakgetcarpricecalendar) | **GET** /v1/kayak/cars/calendar | Get car price calendar
*KayakApi* | [**kayakGetFlightPriceCalendar**](docs/Api/KayakApi.md#kayakgetflightpricecalendar) | **GET** /v1/kayak/flights/calendar | Get flight price calendar
*KayakApi* | [**kayakGetHotel**](docs/Api/KayakApi.md#kayakgethotel) | **GET** /v1/kayak/hotels/{hotel_id} | Get hotel
*KayakApi* | [**kayakGetHotelCalendar**](docs/Api/KayakApi.md#kayakgethotelcalendar) | **GET** /v1/kayak/hotels/calendar | Get hotel calendar
*KayakApi* | [**kayakGetHotelRates**](docs/Api/KayakApi.md#kayakgethotelrates) | **GET** /v1/kayak/hotels/{hotel_id}/rates | Get hotel rates
*KayakApi* | [**kayakGetHotelReviews**](docs/Api/KayakApi.md#kayakgethotelreviews) | **GET** /v1/kayak/hotels/{hotel_id}/reviews | Get hotel reviews
*KayakApi* | [**kayakKayakScraperHealthCheck**](docs/Api/KayakApi.md#kayakkayakscraperhealthcheck) | **GET** /v1/kayak/health | Kayak scraper health check
*KayakApi* | [**kayakKayakScraperHealthCheckHead**](docs/Api/KayakApi.md#kayakkayakscraperhealthcheckhead) | **HEAD** /v1/kayak/health | Kayak scraper health check
*KayakApi* | [**kayakListMarkets**](docs/Api/KayakApi.md#kayaklistmarkets) | **GET** /v1/kayak/markets | List markets
*KayakApi* | [**kayakSearchFlights**](docs/Api/KayakApi.md#kayaksearchflights) | **GET** /v1/kayak/flights/search | Search flights
*KayakApi* | [**kayakSearchHotels**](docs/Api/KayakApi.md#kayaksearchhotels) | **GET** /v1/kayak/hotels/search | Search hotels
*KayakApi* | [**kayakSearchRentalCars**](docs/Api/KayakApi.md#kayaksearchrentalcars) | **GET** /v1/kayak/cars/search | Search rental cars
*LeboncoinApi* | [**leboncoinGetASellerSAds**](docs/Api/LeboncoinApi.md#leboncoingetasellersads) | **GET** /v1/leboncoin/sellers/{user_id}/listings | Get a seller&#39;s ads
*LeboncoinApi* | [**leboncoinGetAdDetail**](docs/Api/LeboncoinApi.md#leboncoingetaddetail) | **GET** /v1/leboncoin/ads/{list_id} | Get ad detail
*LeboncoinApi* | [**leboncoinGetSellerProfile**](docs/Api/LeboncoinApi.md#leboncoingetsellerprofile) | **GET** /v1/leboncoin/sellers/{user_id} | Get seller profile
*LeboncoinApi* | [**leboncoinGetSimilarAds**](docs/Api/LeboncoinApi.md#leboncoingetsimilarads) | **GET** /v1/leboncoin/ads/{list_id}/similar | Get similar ads
*LeboncoinApi* | [**leboncoinLeboncoinScraperHealthCheck**](docs/Api/LeboncoinApi.md#leboncoinleboncoinscraperhealthcheck) | **GET** /v1/leboncoin/health | Leboncoin scraper health check
*LeboncoinApi* | [**leboncoinLeboncoinScraperHealthCheckHead**](docs/Api/LeboncoinApi.md#leboncoinleboncoinscraperhealthcheckhead) | **HEAD** /v1/leboncoin/health | Leboncoin scraper health check
*LeboncoinApi* | [**leboncoinListCategories**](docs/Api/LeboncoinApi.md#leboncoinlistcategories) | **GET** /v1/leboncoin/categories | List categories
*LeboncoinApi* | [**leboncoinListDepartments**](docs/Api/LeboncoinApi.md#leboncoinlistdepartments) | **GET** /v1/leboncoin/departments | List departments
*LeboncoinApi* | [**leboncoinListMarkets**](docs/Api/LeboncoinApi.md#leboncoinlistmarkets) | **GET** /v1/leboncoin/markets | List markets
*LeboncoinApi* | [**leboncoinListRegions**](docs/Api/LeboncoinApi.md#leboncoinlistregions) | **GET** /v1/leboncoin/regions | List regions
*LeboncoinApi* | [**leboncoinLocationAutocomplete**](docs/Api/LeboncoinApi.md#leboncoinlocationautocomplete) | **GET** /v1/leboncoin/locations/search | Location autocomplete
*LeboncoinApi* | [**leboncoinSearchLeboncoinAds**](docs/Api/LeboncoinApi.md#leboncoinsearchleboncoinads) | **GET** /v1/leboncoin/search | Search Leboncoin ads
*LinkedInApi* | [**linkedinGetACompanySJobPostings**](docs/Api/LinkedInApi.md#linkedingetacompanysjobpostings) | **GET** /v1/linkedin/companies/{company_id}/jobs | Get a company&#39;s job postings
*LinkedInApi* | [**linkedinGetACourse**](docs/Api/LinkedInApi.md#linkedingetacourse) | **GET** /v1/linkedin/learning/{course_slug} | Get a course
*LinkedInApi* | [**linkedinGetAPublicArticle**](docs/Api/LinkedInApi.md#linkedingetapublicarticle) | **GET** /v1/linkedin/articles/{article_slug} | Get a public article
*LinkedInApi* | [**linkedinGetAPublicPost**](docs/Api/LinkedInApi.md#linkedingetapublicpost) | **GET** /v1/linkedin/posts/{post_slug} | Get a public post
*LinkedInApi* | [**linkedinGetCompany**](docs/Api/LinkedInApi.md#linkedingetcompany) | **GET** /v1/linkedin/companies/{universal_name} | Get company
*LinkedInApi* | [**linkedinGetJobDetail**](docs/Api/LinkedInApi.md#linkedingetjobdetail) | **GET** /v1/linkedin/jobs/{job_id} | Get job detail
*LinkedInApi* | [**linkedinGetPeopleWhoWorkAtACompany**](docs/Api/LinkedInApi.md#linkedingetpeoplewhoworkatacompany) | **GET** /v1/linkedin/companies/{universal_name}/people | Get people who work at a company
*LinkedInApi* | [**linkedinGetPublicProfile**](docs/Api/LinkedInApi.md#linkedingetpublicprofile) | **GET** /v1/linkedin/profiles/{public_id} | Get public profile
*LinkedInApi* | [**linkedinGetSchool**](docs/Api/LinkedInApi.md#linkedingetschool) | **GET** /v1/linkedin/schools/{universal_name} | Get school
*LinkedInApi* | [**linkedinLinkedinScraperHealthCheck**](docs/Api/LinkedInApi.md#linkedinlinkedinscraperhealthcheck) | **GET** /v1/linkedin/health | LinkedIn scraper health check
*LinkedInApi* | [**linkedinLinkedinScraperHealthCheckHead**](docs/Api/LinkedInApi.md#linkedinlinkedinscraperhealthcheckhead) | **HEAD** /v1/linkedin/health | LinkedIn scraper health check
*LinkedInApi* | [**linkedinSearchLinkedinJobs**](docs/Api/LinkedInApi.md#linkedinsearchlinkedinjobs) | **GET** /v1/linkedin/jobs/search | Search LinkedIn jobs
*LinkedInApi* | [**linkedinSuggestLocationGeoIds**](docs/Api/LinkedInApi.md#linkedinsuggestlocationgeoids) | **GET** /v1/linkedin/geo/suggest | Suggest location geo ids
*LoopNetApi* | [**loopnetGetBrokerProfile**](docs/Api/LoopNetApi.md#loopnetgetbrokerprofile) | **GET** /v1/loopnet/brokers/{slug}/{broker_id} | Get broker profile
*LoopNetApi* | [**loopnetGetListingDetail**](docs/Api/LoopNetApi.md#loopnetgetlistingdetail) | **GET** /v1/loopnet/listings/{listing_id} | Get listing detail
*LoopNetApi* | [**loopnetListCoverageMarkets**](docs/Api/LoopNetApi.md#loopnetlistcoveragemarkets) | **GET** /v1/loopnet/markets | List coverage markets
*LoopNetApi* | [**loopnetListPropertyTypes**](docs/Api/LoopNetApi.md#loopnetlistpropertytypes) | **GET** /v1/loopnet/property-types | List property types
*LoopNetApi* | [**loopnetLoopnetScraperHealthCheck**](docs/Api/LoopNetApi.md#loopnetloopnetscraperhealthcheck) | **GET** /v1/loopnet/health | LoopNet scraper health check
*LoopNetApi* | [**loopnetLoopnetScraperHealthCheckHead**](docs/Api/LoopNetApi.md#loopnetloopnetscraperhealthcheckhead) | **HEAD** /v1/loopnet/health | LoopNet scraper health check
*LoopNetApi* | [**loopnetSearchCommercialRealEstate**](docs/Api/LoopNetApi.md#loopnetsearchcommercialrealestate) | **GET** /v1/loopnet/search | Search commercial real estate
*MetaAiApi* | [**metaAiAskMetaAiAQuestion**](docs/Api/MetaAiApi.md#metaaiaskmetaaiaquestion) | **GET** /v1/meta-ai/ask | Ask Meta AI a question
*MetaAiApi* | [**metaAiAskMetaAiAQuestionPost**](docs/Api/MetaAiApi.md#metaaiaskmetaaiaquestionpost) | **POST** /v1/meta-ai/ask | Ask Meta AI a question (POST)
*MetaAiApi* | [**metaAiListMetaAiAssistantModes**](docs/Api/MetaAiApi.md#metaailistmetaaiassistantmodes) | **GET** /v1/meta-ai/models | List Meta AI assistant modes
*MetaAiApi* | [**metaAiMetaAiScraperHealthCheck**](docs/Api/MetaAiApi.md#metaaimetaaiscraperhealthcheck) | **GET** /v1/meta-ai/health | Meta AI scraper health check
*MetaAiApi* | [**metaAiMetaAiScraperHealthCheckHead**](docs/Api/MetaAiApi.md#metaaimetaaiscraperhealthcheckhead) | **HEAD** /v1/meta-ai/health | Meta AI scraper health check
*NaverApi* | [**naverCafeSearch**](docs/Api/NaverApi.md#navercafesearch) | **GET** /v1/naver/cafe | Cafe search
*NaverApi* | [**naverClipSearch**](docs/Api/NaverApi.md#naverclipsearch) | **GET** /v1/naver/clip | Clip search
*NaverApi* | [**naverGetGroupReviewSummary**](docs/Api/NaverApi.md#navergetgroupreviewsummary) | **GET** /v1/naver/product-groups/{group_product_no}/review-summary | Get group review summary
*NaverApi* | [**naverGetLiveBroadcast**](docs/Api/NaverApi.md#navergetlivebroadcast) | **GET** /v1/naver/shopping/live/broadcasts/{broadcast_id} | Get live broadcast
*NaverApi* | [**naverGetLiveBroadcastCounts**](docs/Api/NaverApi.md#navergetlivebroadcastcounts) | **GET** /v1/naver/shopping/live/broadcasts/{broadcast_id}/counts | Get live broadcast counts
*NaverApi* | [**naverGetLiveChannel**](docs/Api/NaverApi.md#navergetlivechannel) | **GET** /v1/naver/shopping/live/channels/{channel_id} | Get live channel
*NaverApi* | [**naverGetLiveShortclip**](docs/Api/NaverApi.md#navergetliveshortclip) | **GET** /v1/naver/shopping/live/shortclips/{shortclip_id} | Get live shortclip
*NaverApi* | [**naverGetPlacePhotos**](docs/Api/NaverApi.md#navergetplacephotos) | **GET** /v1/naver/place/{place_id}/photos | Get place photos
*NaverApi* | [**naverGetProductDetail**](docs/Api/NaverApi.md#navergetproductdetail) | **GET** /v1/naver/products/{product_no} | Get product detail
*NaverApi* | [**naverGetProductGroup**](docs/Api/NaverApi.md#navergetproductgroup) | **GET** /v1/naver/products/{origin_product_no}/group | Get product group
*NaverApi* | [**naverGetProductReviewSummary**](docs/Api/NaverApi.md#navergetproductreviewsummary) | **GET** /v1/naver/products/{origin_product_no}/review-summary | Get product review summary
*NaverApi* | [**naverGetReviewDetail**](docs/Api/NaverApi.md#navergetreviewdetail) | **GET** /v1/naver/reviews/{review_id} | Get review detail
*NaverApi* | [**naverGetReviewPageData**](docs/Api/NaverApi.md#navergetreviewpagedata) | **GET** /v1/naver/reviews/{review_id}/ssr-queries | Get review page data
*NaverApi* | [**naverGetReviewVideoKey**](docs/Api/NaverApi.md#navergetreviewvideokey) | **GET** /v1/naver/reviews/video-inkey | Get review video key
*NaverApi* | [**naverGetStoreBestsellers**](docs/Api/NaverApi.md#navergetstorebestsellers) | **GET** /v1/naver/stores/{store_url}/bestsellers | Get store bestsellers
*NaverApi* | [**naverGetStoreCategories**](docs/Api/NaverApi.md#navergetstorecategories) | **GET** /v1/naver/stores/{store_url}/categories | Get store categories
*NaverApi* | [**naverGetStoreProducts**](docs/Api/NaverApi.md#navergetstoreproducts) | **GET** /v1/naver/stores/{store_url}/products | Get store products
*NaverApi* | [**naverGetStoreProfile**](docs/Api/NaverApi.md#navergetstoreprofile) | **GET** /v1/naver/stores/{store_url} | Get store profile
*NaverApi* | [**naverImageSearch**](docs/Api/NaverApi.md#naverimagesearch) | **GET** /v1/naver/image | Image search
*NaverApi* | [**naverKnowledgeInSearch**](docs/Api/NaverApi.md#naverknowledgeinsearch) | **GET** /v1/naver/kin | Knowledge iN search
*NaverApi* | [**naverListLiveBroadcastProductCategories**](docs/Api/NaverApi.md#naverlistlivebroadcastproductcategories) | **GET** /v1/naver/shopping/live/broadcasts/{broadcast_id}/product-categories | List live broadcast product categories
*NaverApi* | [**naverListLiveBroadcastProducts**](docs/Api/NaverApi.md#naverlistlivebroadcastproducts) | **GET** /v1/naver/shopping/live/broadcasts/{broadcast_id}/products | List live broadcast products
*NaverApi* | [**naverListLiveChannelBroadcasts**](docs/Api/NaverApi.md#naverlistlivechannelbroadcasts) | **GET** /v1/naver/shopping/live/channels/{channel_id}/broadcasts | List live channel broadcasts
*NaverApi* | [**naverListLiveChannelProducts**](docs/Api/NaverApi.md#naverlistlivechannelproducts) | **GET** /v1/naver/shopping/live/channels/{channel_id}/products | List live channel products
*NaverApi* | [**naverListLiveChannelShortclips**](docs/Api/NaverApi.md#naverlistlivechannelshortclips) | **GET** /v1/naver/shopping/live/channels/{channel_id}/shortclips | List live channel shortclips
*NaverApi* | [**naverListLiveReplayProducts**](docs/Api/NaverApi.md#naverlistlivereplayproducts) | **GET** /v1/naver/shopping/live/broadcasts/{broadcast_id}/replay-products | List live replay products
*NaverApi* | [**naverListLiveShortclipProducts**](docs/Api/NaverApi.md#naverlistliveshortclipproducts) | **GET** /v1/naver/shopping/live/shortclips/{shortclip_id}/products | List live shortclip products
*NaverApi* | [**naverListProductQA**](docs/Api/NaverApi.md#naverlistproductqa) | **GET** /v1/naver/products/{origin_product_no}/qnas | List product Q&amp;A
*NaverApi* | [**naverListProductReviews**](docs/Api/NaverApi.md#naverlistproductreviews) | **GET** /v1/naver/products/{origin_product_no}/reviews | List product reviews
*NaverApi* | [**naverNaverBlogSearch**](docs/Api/NaverApi.md#navernaverblogsearch) | **GET** /v1/naver/blog | Naver blog search
*NaverApi* | [**naverNaverDatalabShoppingKeywordInsight**](docs/Api/NaverApi.md#navernaverdatalabshoppingkeywordinsight) | **GET** /v1/naver/shopping/insight | Naver DataLab shopping keyword insight
*NaverApi* | [**naverNaverNewsSearch**](docs/Api/NaverApi.md#navernavernewssearch) | **GET** /v1/naver/news | Naver news search
*NaverApi* | [**naverNaverPlaceDetail**](docs/Api/NaverApi.md#navernaverplacedetail) | **GET** /v1/naver/place/{place_id} | Naver place detail
*NaverApi* | [**naverNaverPlaceLocalSearch**](docs/Api/NaverApi.md#navernaverplacelocalsearch) | **GET** /v1/naver/local | Naver Place/Local search
*NaverApi* | [**naverNaverPlaceVisitorReviews**](docs/Api/NaverApi.md#navernaverplacevisitorreviews) | **GET** /v1/naver/place/{place_id}/reviews | Naver place visitor reviews
*NaverApi* | [**naverNaverScraperHealthCheck**](docs/Api/NaverApi.md#navernaverscraperhealthcheck) | **GET** /v1/naver/health | Naver scraper health check
*NaverApi* | [**naverNaverScraperHealthCheckHead**](docs/Api/NaverApi.md#navernaverscraperhealthcheckhead) | **HEAD** /v1/naver/health | Naver scraper health check
*NaverApi* | [**naverNaverShoppingBestsellerRankings**](docs/Api/NaverApi.md#navernavershoppingbestsellerrankings) | **GET** /v1/naver/shopping/bestsellers | Naver Shopping bestseller rankings
*NaverApi* | [**naverNaverShoppingCategoryReference**](docs/Api/NaverApi.md#navernavershoppingcategoryreference) | **GET** /v1/naver/shopping/categories | Naver Shopping category reference
*NaverApi* | [**naverNaverShoppingTrendingKeywordRankings**](docs/Api/NaverApi.md#navernavershoppingtrendingkeywordrankings) | **GET** /v1/naver/shopping/keywords | Naver Shopping trending keyword rankings
*NaverApi* | [**naverNaverWebSearch**](docs/Api/NaverApi.md#navernaverwebsearch) | **GET** /v1/naver/search | Naver web search
*NaverApi* | [**naverSearchSuggestions**](docs/Api/NaverApi.md#naversearchsuggestions) | **GET** /v1/naver/autocomplete | Search suggestions
*NaverApi* | [**naverShoppingBrandCategories**](docs/Api/NaverApi.md#navershoppingbrandcategories) | **GET** /v1/naver/shopping/brand-categories | Shopping brand categories
*NaverApi* | [**naverShoppingBrandRankings**](docs/Api/NaverApi.md#navershoppingbrandrankings) | **GET** /v1/naver/shopping/brand-rank | Shopping brand rankings
*NaverApi* | [**naverShoppingCatalogSearch**](docs/Api/NaverApi.md#navershoppingcatalogsearch) | **GET** /v1/naver/shopping/search-catalog | Shopping catalog search
*NaverApi* | [**naverShoppingCategoryTree**](docs/Api/NaverApi.md#navershoppingcategorytree) | **GET** /v1/naver/shopping/category-tree | Shopping category tree
*NaverApi* | [**naverShoppingDeals**](docs/Api/NaverApi.md#navershoppingdeals) | **GET** /v1/naver/shopping/deals | Shopping deals
*NaverApi* | [**naverShoppingFilteredSearch**](docs/Api/NaverApi.md#navershoppingfilteredsearch) | **GET** /v1/naver/shopping/search-filtered | Shopping filtered search
*NaverApi* | [**naverShoppingItItems**](docs/Api/NaverApi.md#navershoppingititems) | **GET** /v1/naver/shopping/it-items | Shopping IT items
*NaverApi* | [**naverShoppingKeywordPeriods**](docs/Api/NaverApi.md#navershoppingkeywordperiods) | **GET** /v1/naver/shopping/keyword-periods | Shopping keyword periods
*NaverApi* | [**naverShoppingLiveKeywordRankings**](docs/Api/NaverApi.md#navershoppinglivekeywordrankings) | **GET** /v1/naver/shopping/live/search/keywords | Shopping Live keyword rankings
*NaverApi* | [**naverShoppingPriceCompare**](docs/Api/NaverApi.md#navershoppingpricecompare) | **GET** /v1/naver/shopping/price-compare | Shopping price compare
*NaverApi* | [**naverShoppingProductSearch**](docs/Api/NaverApi.md#navershoppingproductsearch) | **GET** /v1/naver/shopping/search-products | Shopping product search
*NaverApi* | [**naverShoppingSearchFilters**](docs/Api/NaverApi.md#navershoppingsearchfilters) | **GET** /v1/naver/shopping/search-filters | Shopping search filters
*NaverApi* | [**naverShoppingVertical**](docs/Api/NaverApi.md#navershoppingvertical) | **GET** /v1/naver/shopping/verticals/{vertical} | Shopping vertical
*NaverApi* | [**naverVideoSearch**](docs/Api/NaverApi.md#navervideosearch) | **GET** /v1/naver/video | Video search
*NaverApi* | [**naverWebVerticalSearch**](docs/Api/NaverApi.md#naverwebverticalsearch) | **GET** /v1/naver/search/web | Web vertical search
*QuoteApi* | [**quoteQuoteACall**](docs/Api/QuoteApi.md#quotequoteacall) | **POST** /v1/quote | Quote a call
*RealtorApi* | [**realtorGetFullPropertyDetail**](docs/Api/RealtorApi.md#realtorgetfullpropertydetail) | **GET** /v1/realtor/properties/{property_id} | Get full property detail
*RealtorApi* | [**realtorListMarkets**](docs/Api/RealtorApi.md#realtorlistmarkets) | **GET** /v1/realtor/markets | List markets
*RealtorApi* | [**realtorLocationAutocomplete**](docs/Api/RealtorApi.md#realtorlocationautocomplete) | **GET** /v1/realtor/autocomplete | Location autocomplete
*RealtorApi* | [**realtorRealtorScraperHealthCheck**](docs/Api/RealtorApi.md#realtorrealtorscraperhealthcheck) | **GET** /v1/realtor/health | Realtor scraper health check
*RealtorApi* | [**realtorRealtorScraperHealthCheckHead**](docs/Api/RealtorApi.md#realtorrealtorscraperhealthcheckhead) | **HEAD** /v1/realtor/health | Realtor scraper health check
*RealtorApi* | [**realtorSearchPropertyListings**](docs/Api/RealtorApi.md#realtorsearchpropertylistings) | **GET** /v1/realtor/search | Search property listings
*RedditApi* | [**redditGetCrossPosts**](docs/Api/RedditApi.md#redditgetcrossposts) | **GET** /v1/reddit/posts/{post_id}/duplicates | Get cross-posts
*RedditApi* | [**redditGetPostComments**](docs/Api/RedditApi.md#redditgetpostcomments) | **GET** /v1/reddit/posts/{post_id}/comments | Get post comments
*RedditApi* | [**redditGetPostDetail**](docs/Api/RedditApi.md#redditgetpostdetail) | **GET** /v1/reddit/posts/{post_id} | Get post detail
*RedditApi* | [**redditGetPostsByDomain**](docs/Api/RedditApi.md#redditgetpostsbydomain) | **GET** /v1/reddit/domains/{domain}/posts | Get posts by domain
*RedditApi* | [**redditGetSubredditInfo**](docs/Api/RedditApi.md#redditgetsubredditinfo) | **GET** /v1/reddit/subreddits/{subreddit} | Get subreddit info
*RedditApi* | [**redditGetSubredditPosts**](docs/Api/RedditApi.md#redditgetsubredditposts) | **GET** /v1/reddit/subreddits/{subreddit}/posts | Get subreddit posts
*RedditApi* | [**redditGetSubredditRules**](docs/Api/RedditApi.md#redditgetsubredditrules) | **GET** /v1/reddit/subreddits/{subreddit}/rules | Get subreddit rules
*RedditApi* | [**redditGetTrendingPosts**](docs/Api/RedditApi.md#redditgettrendingposts) | **GET** /v1/reddit/posts/trending | Get trending posts
*RedditApi* | [**redditGetUserProfile**](docs/Api/RedditApi.md#redditgetuserprofile) | **GET** /v1/reddit/users/{username} | Get user profile
*RedditApi* | [**redditGetUserSComments**](docs/Api/RedditApi.md#redditgetuserscomments) | **GET** /v1/reddit/users/{username}/comments | Get user&#39;s comments
*RedditApi* | [**redditGetUserSModeratedSubreddits**](docs/Api/RedditApi.md#redditgetusersmoderatedsubreddits) | **GET** /v1/reddit/users/{username}/moderated | Get user&#39;s moderated subreddits
*RedditApi* | [**redditGetUserSPosts**](docs/Api/RedditApi.md#redditgetusersposts) | **GET** /v1/reddit/users/{username}/posts | Get user&#39;s posts
*RedditApi* | [**redditGetUserSTrophies**](docs/Api/RedditApi.md#redditgetuserstrophies) | **GET** /v1/reddit/users/{username}/trophies | Get user&#39;s trophies
*RedditApi* | [**redditGetWikiPageContent**](docs/Api/RedditApi.md#redditgetwikipagecontent) | **GET** /v1/reddit/subreddits/{subreddit}/wiki/{page} | Get wiki page content
*RedditApi* | [**redditListWikiPages**](docs/Api/RedditApi.md#redditlistwikipages) | **GET** /v1/reddit/subreddits/{subreddit}/wiki | List wiki pages
*RedditApi* | [**redditNewSubreddits**](docs/Api/RedditApi.md#redditnewsubreddits) | **GET** /v1/reddit/subreddits/new | New subreddits
*RedditApi* | [**redditPopularSubreddits**](docs/Api/RedditApi.md#redditpopularsubreddits) | **GET** /v1/reddit/subreddits/popular | Popular subreddits
*RedditApi* | [**redditRedditScraperHealthCheck**](docs/Api/RedditApi.md#redditredditscraperhealthcheck) | **GET** /v1/reddit/health | Reddit scraper health check
*RedditApi* | [**redditRedditScraperHealthCheckHead**](docs/Api/RedditApi.md#redditredditscraperhealthcheckhead) | **HEAD** /v1/reddit/health | Reddit scraper health check
*RedditApi* | [**redditSearchRedditPosts**](docs/Api/RedditApi.md#redditsearchredditposts) | **GET** /v1/reddit/search/posts | Search Reddit posts
*RedditApi* | [**redditSearchSubreddits**](docs/Api/RedditApi.md#redditsearchsubreddits) | **GET** /v1/reddit/search/subreddits | Search subreddits
*RedditApi* | [**redditSearchUsers**](docs/Api/RedditApi.md#redditsearchusers) | **GET** /v1/reddit/search/users | Search users
*RedfinApi* | [**redfinGetAgentProfileListings**](docs/Api/RedfinApi.md#redfingetagentprofilelistings) | **GET** /v1/redfin/agent | Get agent profile + listings
*RedfinApi* | [**redfinGetPropertyDetail**](docs/Api/RedfinApi.md#redfingetpropertydetail) | **GET** /v1/redfin/property/{property_id} | Get property detail
*RedfinApi* | [**redfinGetPropertyDetailByUrl**](docs/Api/RedfinApi.md#redfingetpropertydetailbyurl) | **GET** /v1/redfin/property | Get property detail by URL
*RedfinApi* | [**redfinListCoverageMarkets**](docs/Api/RedfinApi.md#redfinlistcoveragemarkets) | **GET** /v1/redfin/markets | List coverage markets
*RedfinApi* | [**redfinRedfinScraperHealthCheck**](docs/Api/RedfinApi.md#redfinredfinscraperhealthcheck) | **GET** /v1/redfin/health | Redfin scraper health check
*RedfinApi* | [**redfinRedfinScraperHealthCheckHead**](docs/Api/RedfinApi.md#redfinredfinscraperhealthcheckhead) | **HEAD** /v1/redfin/health | Redfin scraper health check
*RedfinApi* | [**redfinRegionAddressSuggestions**](docs/Api/RedfinApi.md#redfinregionaddresssuggestions) | **GET** /v1/redfin/autocomplete | Region/address suggestions
*RedfinApi* | [**redfinSearchProperties**](docs/Api/RedfinApi.md#redfinsearchproperties) | **GET** /v1/redfin/search | Search properties
*RequestsApi* | [**requestsCallbackStatus**](docs/Api/RequestsApi.md#requestscallbackstatus) | **GET** /v1/requests/{request_id}/callback | Callback status
*RequestsApi* | [**requestsPollAnAsyncRequest**](docs/Api/RequestsApi.md#requestspollanasyncrequest) | **GET** /v1/requests/{request_id} | Poll an async request
*ResultsApi* | [**resultsReReadAResultRemoved**](docs/Api/ResultsApi.md#resultsrereadaresultremoved) | **GET** /v1/results/{result_id} | Re-read a result (removed)
*TargetApi* | [**targetBrowseACategory**](docs/Api/TargetApi.md#targetbrowseacategory) | **GET** /v1/target/category | Browse a category
*TargetApi* | [**targetFindNearbyStores**](docs/Api/TargetApi.md#targetfindnearbystores) | **GET** /v1/target/stores | Find nearby stores
*TargetApi* | [**targetGetCategories**](docs/Api/TargetApi.md#targetgetcategories) | **GET** /v1/target/categories | Get categories
*TargetApi* | [**targetGetProductAvailability**](docs/Api/TargetApi.md#targetgetproductavailability) | **GET** /v1/target/products/{tcin}/availability | Get product availability
*TargetApi* | [**targetGetProductDetail**](docs/Api/TargetApi.md#targetgetproductdetail) | **GET** /v1/target/products/{tcin} | Get product detail
*TargetApi* | [**targetGetProductQuestions**](docs/Api/TargetApi.md#targetgetproductquestions) | **GET** /v1/target/products/{tcin}/questions | Get product questions
*TargetApi* | [**targetGetProductReviews**](docs/Api/TargetApi.md#targetgetproductreviews) | **GET** /v1/target/products/{tcin}/reviews | Get product reviews
*TargetApi* | [**targetGetSearchSuggestions**](docs/Api/TargetApi.md#targetgetsearchsuggestions) | **GET** /v1/target/autocomplete | Get search suggestions
*TargetApi* | [**targetGetStoreDetail**](docs/Api/TargetApi.md#targetgetstoredetail) | **GET** /v1/target/stores/{store_id} | Get store detail
*TargetApi* | [**targetListSupportedMarkets**](docs/Api/TargetApi.md#targetlistsupportedmarkets) | **GET** /v1/target/markets | List supported markets
*TargetApi* | [**targetSearchProducts**](docs/Api/TargetApi.md#targetsearchproducts) | **GET** /v1/target/search | Search products
*TikTokApi* | [**tiktokBestSellingTiktokShopProducts**](docs/Api/TikTokApi.md#tiktokbestsellingtiktokshopproducts) | **GET** /v1/tiktok/shop/bestsellers | Best-selling TikTok Shop products
*TikTokApi* | [**tiktokGeneralSearch**](docs/Api/TikTokApi.md#tiktokgeneralsearch) | **GET** /v1/tiktok/search | General search
*TikTokApi* | [**tiktokGetCommentReplies**](docs/Api/TikTokApi.md#tiktokgetcommentreplies) | **GET** /v1/tiktok/comments/{comment_id}/replies | Get comment replies
*TikTokApi* | [**tiktokGetComments**](docs/Api/TikTokApi.md#tiktokgetcomments) | **GET** /v1/tiktok/videos/{video_id}/comments | Get comments
*TikTokApi* | [**tiktokGetFollowers**](docs/Api/TikTokApi.md#tiktokgetfollowers) | **GET** /v1/tiktok/users/{username}/followers | Get followers
*TikTokApi* | [**tiktokGetFollowing**](docs/Api/TikTokApi.md#tiktokgetfollowing) | **GET** /v1/tiktok/users/{username}/following | Get following
*TikTokApi* | [**tiktokGetHashtagDetail**](docs/Api/TikTokApi.md#tiktokgethashtagdetail) | **GET** /v1/tiktok/hashtags/{name} | Get hashtag detail
*TikTokApi* | [**tiktokGetHashtagVideos**](docs/Api/TikTokApi.md#tiktokgethashtagvideos) | **GET** /v1/tiktok/hashtags/{name}/videos | Get hashtag videos
*TikTokApi* | [**tiktokGetLikedVideos**](docs/Api/TikTokApi.md#tiktokgetlikedvideos) | **GET** /v1/tiktok/users/{username}/liked | Get liked videos
*TikTokApi* | [**tiktokGetMusicSoundDetail**](docs/Api/TikTokApi.md#tiktokgetmusicsounddetail) | **GET** /v1/tiktok/music/{music_id} | Get music/sound detail
*TikTokApi* | [**tiktokGetMusicVideos**](docs/Api/TikTokApi.md#tiktokgetmusicvideos) | **GET** /v1/tiktok/music/{music_id}/videos | Get music videos
*TikTokApi* | [**tiktokGetNewHashtagVideos**](docs/Api/TikTokApi.md#tiktokgetnewhashtagvideos) | **GET** /v1/tiktok/hashtags/{name}/videos/new | Get new hashtag videos
*TikTokApi* | [**tiktokGetOembedMetadata**](docs/Api/TikTokApi.md#tiktokgetoembedmetadata) | **GET** /v1/tiktok/oembed | Get oEmbed metadata
*TikTokApi* | [**tiktokGetRelatedVideos**](docs/Api/TikTokApi.md#tiktokgetrelatedvideos) | **GET** /v1/tiktok/videos/{video_id}/related | Get related videos
*TikTokApi* | [**tiktokGetReposts**](docs/Api/TikTokApi.md#tiktokgetreposts) | **GET** /v1/tiktok/users/{username}/reposts | Get reposts
*TikTokApi* | [**tiktokGetTiktokAdDetail**](docs/Api/TikTokApi.md#tiktokgettiktokaddetail) | **GET** /v1/tiktok/ads/{ad_id} | Get TikTok ad detail
*TikTokApi* | [**tiktokGetTranscript**](docs/Api/TikTokApi.md#tiktokgettranscript) | **GET** /v1/tiktok/videos/{video_id}/transcript | Get transcript
*TikTokApi* | [**tiktokGetUserProfile**](docs/Api/TikTokApi.md#tiktokgetuserprofile) | **GET** /v1/tiktok/users/{username} | Get user profile
*TikTokApi* | [**tiktokGetUserVideos**](docs/Api/TikTokApi.md#tiktokgetuservideos) | **GET** /v1/tiktok/users/{username}/videos | Get user videos
*TikTokApi* | [**tiktokGetVideoByUrl**](docs/Api/TikTokApi.md#tiktokgetvideobyurl) | **GET** /v1/tiktok/videos/by_url | Get video by URL
*TikTokApi* | [**tiktokGetVideoDetail**](docs/Api/TikTokApi.md#tiktokgetvideodetail) | **GET** /v1/tiktok/videos/{video_id} | Get video detail
*TikTokApi* | [**tiktokHealthCheck**](docs/Api/TikTokApi.md#tiktokhealthcheck) | **GET** /v1/tiktok/health | Health check
*TikTokApi* | [**tiktokHealthCheckHead**](docs/Api/TikTokApi.md#tiktokhealthcheckhead) | **HEAD** /v1/tiktok/health | Health check
*TikTokApi* | [**tiktokListRegions**](docs/Api/TikTokApi.md#tiktoklistregions) | **GET** /v1/tiktok/regions | List regions
*TikTokApi* | [**tiktokSearchHashtags**](docs/Api/TikTokApi.md#tiktoksearchhashtags) | **GET** /v1/tiktok/search/hashtags | Search hashtags
*TikTokApi* | [**tiktokSearchTheTiktokAdLibrary**](docs/Api/TikTokApi.md#tiktoksearchthetiktokadlibrary) | **GET** /v1/tiktok/ads/search | Search the TikTok Ad Library
*TikTokApi* | [**tiktokSearchTiktokAdvertisers**](docs/Api/TikTokApi.md#tiktoksearchtiktokadvertisers) | **GET** /v1/tiktok/ads/advertisers | Search TikTok advertisers
*TikTokApi* | [**tiktokSearchTiktokShopProducts**](docs/Api/TikTokApi.md#tiktoksearchtiktokshopproducts) | **GET** /v1/tiktok/shop/search | Search TikTok Shop products
*TikTokApi* | [**tiktokSearchUsers**](docs/Api/TikTokApi.md#tiktoksearchusers) | **GET** /v1/tiktok/search/users | Search users
*TikTokApi* | [**tiktokSearchVideos**](docs/Api/TikTokApi.md#tiktoksearchvideos) | **GET** /v1/tiktok/search/videos | Search videos
*TikTokApi* | [**tiktokTiktokShopCategoryProducts**](docs/Api/TikTokApi.md#tiktoktiktokshopcategoryproducts) | **GET** /v1/tiktok/shop/categories/{category_id}/products | TikTok Shop category products
*TikTokApi* | [**tiktokTiktokShopCategorySubcategoriesTopProducts**](docs/Api/TikTokApi.md#tiktoktiktokshopcategorysubcategoriestopproducts) | **GET** /v1/tiktok/shop/categories/{category_id} | TikTok Shop category: subcategories + top products
*TikTokApi* | [**tiktokTiktokShopProductDetail**](docs/Api/TikTokApi.md#tiktoktiktokshopproductdetail) | **GET** /v1/tiktok/shop/products/{product_id} | TikTok Shop product detail
*TikTokApi* | [**tiktokTiktokShopProductReviews**](docs/Api/TikTokApi.md#tiktoktiktokshopproductreviews) | **GET** /v1/tiktok/shop/products/{product_id}/reviews | TikTok Shop product reviews
*TikTokApi* | [**tiktokTiktokShopRegionalMallFeed**](docs/Api/TikTokApi.md#tiktoktiktokshopregionalmallfeed) | **GET** /v1/tiktok/shop/mall | TikTok Shop regional mall feed
*TikTokApi* | [**tiktokTiktokShopRootCategories**](docs/Api/TikTokApi.md#tiktoktiktokshoprootcategories) | **GET** /v1/tiktok/shop/categories | TikTok Shop root categories
*TikTokApi* | [**tiktokTiktokShopStoreProducts**](docs/Api/TikTokApi.md#tiktoktiktokshopstoreproducts) | **GET** /v1/tiktok/shop/stores/{seller_id} | TikTok Shop store + products
*TikTokApi* | [**tiktokTiktokShopThemeRanking**](docs/Api/TikTokApi.md#tiktoktiktokshopthemeranking) | **GET** /v1/tiktok/shop/rankings/{rank_id} | TikTok Shop theme ranking
*TikTokApi* | [**tiktokTrendingHashtags**](docs/Api/TikTokApi.md#tiktoktrendinghashtags) | **GET** /v1/tiktok/trending/hashtags | Trending hashtags
*TikTokApi* | [**tiktokTrendingSongs**](docs/Api/TikTokApi.md#tiktoktrendingsongs) | **GET** /v1/tiktok/trending/songs | Trending songs
*TikTokApi* | [**tiktokTrendingVideos**](docs/Api/TikTokApi.md#tiktoktrendingvideos) | **GET** /v1/tiktok/trending/videos | Trending videos
*TrustpilotApi* | [**trustpilotGetBusiness**](docs/Api/TrustpilotApi.md#trustpilotgetbusiness) | **GET** /v1/trustpilot/businesses/{domain} | Get business
*TrustpilotApi* | [**trustpilotGetBusinessReviews**](docs/Api/TrustpilotApi.md#trustpilotgetbusinessreviews) | **GET** /v1/trustpilot/businesses/{domain}/reviews | Get business reviews
*TrustpilotApi* | [**trustpilotGetCategoryBusinesses**](docs/Api/TrustpilotApi.md#trustpilotgetcategorybusinesses) | **GET** /v1/trustpilot/categories/{category_id} | Get category businesses
*TrustpilotApi* | [**trustpilotGetReview**](docs/Api/TrustpilotApi.md#trustpilotgetreview) | **GET** /v1/trustpilot/reviews/{review_id} | Get review
*TrustpilotApi* | [**trustpilotListCategories**](docs/Api/TrustpilotApi.md#trustpilotlistcategories) | **GET** /v1/trustpilot/categories | List categories
*TrustpilotApi* | [**trustpilotSearchBusinesses**](docs/Api/TrustpilotApi.md#trustpilotsearchbusinesses) | **GET** /v1/trustpilot/search | Search businesses
*TwitterApi* | [**twitterAdvancedTweetSearch**](docs/Api/TwitterApi.md#twitteradvancedtweetsearch) | **GET** /v1/twitter/tweets/advanced_search | Advanced tweet search
*TwitterApi* | [**twitterBatchGetUsersByIds**](docs/Api/TwitterApi.md#twitterbatchgetusersbyids) | **GET** /v1/twitter/users/batch_by_ids | Batch get users by IDs
*TwitterApi* | [**twitterBatchGetUsersByUsernames**](docs/Api/TwitterApi.md#twitterbatchgetusersbyusernames) | **GET** /v1/twitter/users/batch_by_usernames | Batch get users by usernames
*TwitterApi* | [**twitterConfigureWebhookOnAMonitor**](docs/Api/TwitterApi.md#twitterconfigurewebhookonamonitor) | **POST** /v1/twitter/stream/webhooks | Configure webhook on a monitor
*TwitterApi* | [**twitterCreateFilterRule**](docs/Api/TwitterApi.md#twittercreatefilterrule) | **POST** /v1/twitter/stream/filter-rules | Create filter rule
*TwitterApi* | [**twitterCreateStreamMonitor**](docs/Api/TwitterApi.md#twittercreatestreammonitor) | **POST** /v1/twitter/stream/monitors | Create stream monitor
*TwitterApi* | [**twitterDeleteFilterRule**](docs/Api/TwitterApi.md#twitterdeletefilterrule) | **DELETE** /v1/twitter/stream/filter-rules/{rule_id} | Delete filter rule
*TwitterApi* | [**twitterDeleteStreamMonitor**](docs/Api/TwitterApi.md#twitterdeletestreammonitor) | **DELETE** /v1/twitter/stream/monitors/{monitor_id} | Delete stream monitor
*TwitterApi* | [**twitterGetAboutThisAccount**](docs/Api/TwitterApi.md#twittergetaboutthisaccount) | **GET** /v1/twitter/users/{username}/about | Get about this account
*TwitterApi* | [**twitterGetArticleById**](docs/Api/TwitterApi.md#twittergetarticlebyid) | **GET** /v1/twitter/tweets/article/{article_id} | Get article by ID
*TwitterApi* | [**twitterGetBroadcastDetails**](docs/Api/TwitterApi.md#twittergetbroadcastdetails) | **GET** /v1/twitter/spaces/broadcast/{broadcast_id} | Get broadcast details
*TwitterApi* | [**twitterGetCommunityDetails**](docs/Api/TwitterApi.md#twittergetcommunitydetails) | **GET** /v1/twitter/communities/{community_id} | Get community details
*TwitterApi* | [**twitterGetCommunityMembers**](docs/Api/TwitterApi.md#twittergetcommunitymembers) | **GET** /v1/twitter/communities/{community_id}/members | Get community members
*TwitterApi* | [**twitterGetCommunityModerators**](docs/Api/TwitterApi.md#twittergetcommunitymoderators) | **GET** /v1/twitter/communities/{community_id}/moderators | Get community moderators
*TwitterApi* | [**twitterGetCommunityNotes**](docs/Api/TwitterApi.md#twittergetcommunitynotes) | **GET** /v1/twitter/tweets/tweet/{tweet_id}/community_notes | Get community notes
*TwitterApi* | [**twitterGetCommunityTweets**](docs/Api/TwitterApi.md#twittergetcommunitytweets) | **GET** /v1/twitter/communities/{community_id}/tweets | Get community tweets
*TwitterApi* | [**twitterGetFilterRule**](docs/Api/TwitterApi.md#twittergetfilterrule) | **GET** /v1/twitter/stream/filter-rules/{rule_id} | Get filter rule
*TwitterApi* | [**twitterGetFilterRulePerPollRates**](docs/Api/TwitterApi.md#twittergetfilterruleperpollrates) | **GET** /v1/twitter/stream/filter-rules-pricing | Get filter rule per-poll rates
*TwitterApi* | [**twitterGetFollowerIds**](docs/Api/TwitterApi.md#twittergetfollowerids) | **GET** /v1/twitter/users/{username}/follower_ids | Get follower ids
*TwitterApi* | [**twitterGetFollowingIds**](docs/Api/TwitterApi.md#twittergetfollowingids) | **GET** /v1/twitter/users/{username}/following_ids | Get following ids
*TwitterApi* | [**twitterGetLatestFollowers**](docs/Api/TwitterApi.md#twittergetlatestfollowers) | **GET** /v1/twitter/users/{username}/latest_followers | Get latest followers
*TwitterApi* | [**twitterGetLatestFollowing**](docs/Api/TwitterApi.md#twittergetlatestfollowing) | **GET** /v1/twitter/users/{username}/latest_following | Get latest following
*TwitterApi* | [**twitterGetListDetails**](docs/Api/TwitterApi.md#twittergetlistdetails) | **GET** /v1/twitter/lists/{list_id}/detail | Get list details
*TwitterApi* | [**twitterGetListMembers**](docs/Api/TwitterApi.md#twittergetlistmembers) | **GET** /v1/twitter/lists/{list_id}/members | Get list members
*TwitterApi* | [**twitterGetListSubscribers**](docs/Api/TwitterApi.md#twittergetlistsubscribers) | **GET** /v1/twitter/lists/{list_id}/subscribers | Get list subscribers
*TwitterApi* | [**twitterGetListTweets**](docs/Api/TwitterApi.md#twittergetlisttweets) | **GET** /v1/twitter/lists/{list_id}/tweets | Get list tweets
*TwitterApi* | [**twitterGetPlaceDetails**](docs/Api/TwitterApi.md#twittergetplacedetails) | **GET** /v1/twitter/geo/places/{place_id} | Get place details
*TwitterApi* | [**twitterGetSimilarTweets**](docs/Api/TwitterApi.md#twittergetsimilartweets) | **GET** /v1/twitter/tweets/tweet/{tweet_id}/similar | Get similar tweets
*TwitterApi* | [**twitterGetSpaceDetails**](docs/Api/TwitterApi.md#twittergetspacedetails) | **GET** /v1/twitter/spaces/{space_id} | Get Space details
*TwitterApi* | [**twitterGetStreamMonitor**](docs/Api/TwitterApi.md#twittergetstreammonitor) | **GET** /v1/twitter/stream/monitors/{monitor_id} | Get stream monitor
*TwitterApi* | [**twitterGetTrendLocations**](docs/Api/TwitterApi.md#twittergettrendlocations) | **GET** /v1/twitter/trends/locations | Get trend locations
*TwitterApi* | [**twitterGetTrendingTopics**](docs/Api/TwitterApi.md#twittergettrendingtopics) | **GET** /v1/twitter/trends/ | Get trending topics
*TwitterApi* | [**twitterGetTrendsByLocation**](docs/Api/TwitterApi.md#twittergettrendsbylocation) | **GET** /v1/twitter/trends/place/{woeid} | Get trends by location
*TwitterApi* | [**twitterGetTweetDetails**](docs/Api/TwitterApi.md#twittergettweetdetails) | **GET** /v1/twitter/tweets/tweet/{tweet_id} | Get tweet details
*TwitterApi* | [**twitterGetTweetEditHistory**](docs/Api/TwitterApi.md#twittergettweetedithistory) | **GET** /v1/twitter/tweets/tweet/{tweet_id}/edit_history | Get tweet edit history
*TwitterApi* | [**twitterGetTweetFavoriters**](docs/Api/TwitterApi.md#twittergettweetfavoriters) | **GET** /v1/twitter/tweets/tweet/{tweet_id}/favoriters | Get tweet favoriters
*TwitterApi* | [**twitterGetTweetQuotes**](docs/Api/TwitterApi.md#twittergettweetquotes) | **GET** /v1/twitter/tweets/tweet/{tweet_id}/quotes | Get tweet quotes
*TwitterApi* | [**twitterGetTweetReplies**](docs/Api/TwitterApi.md#twittergettweetreplies) | **GET** /v1/twitter/tweets/tweet/{tweet_id}/replies | Get tweet replies
*TwitterApi* | [**twitterGetTweetRetweeters**](docs/Api/TwitterApi.md#twittergettweetretweeters) | **GET** /v1/twitter/tweets/tweet/{tweet_id}/retweeters | Get tweet retweeters
*TwitterApi* | [**twitterGetTweetsByIds**](docs/Api/TwitterApi.md#twittergettweetsbyids) | **GET** /v1/twitter/tweets/ | Get tweets by IDs
*TwitterApi* | [**twitterGetUserArticles**](docs/Api/TwitterApi.md#twittergetuserarticles) | **GET** /v1/twitter/users/{user_id}/articles | Get user articles
*TwitterApi* | [**twitterGetUserById**](docs/Api/TwitterApi.md#twittergetuserbyid) | **GET** /v1/twitter/users/{user_id}/by_id | Get user by ID
*TwitterApi* | [**twitterGetUserByUsername**](docs/Api/TwitterApi.md#twittergetuserbyusername) | **GET** /v1/twitter/users/{username}/by_username | Get user by username
*TwitterApi* | [**twitterGetUserFollowers**](docs/Api/TwitterApi.md#twittergetuserfollowers) | **GET** /v1/twitter/users/{username}/followers | Get user followers
*TwitterApi* | [**twitterGetUserFollowing**](docs/Api/TwitterApi.md#twittergetuserfollowing) | **GET** /v1/twitter/users/{username}/followings | Get user following
*TwitterApi* | [**twitterGetUserHighlights**](docs/Api/TwitterApi.md#twittergetuserhighlights) | **GET** /v1/twitter/users/{user_id}/highlights | Get user highlights
*TwitterApi* | [**twitterGetUserMentions**](docs/Api/TwitterApi.md#twittergetusermentions) | **GET** /v1/twitter/users/{username}/mentions | Get user mentions
*TwitterApi* | [**twitterGetUserSubscriptions**](docs/Api/TwitterApi.md#twittergetusersubscriptions) | **GET** /v1/twitter/users/{user_id}/subscriptions | Get user subscriptions
*TwitterApi* | [**twitterGetUserTweets**](docs/Api/TwitterApi.md#twittergetusertweets) | **GET** /v1/twitter/users/{username}/latest_tweets | Get user tweets
*TwitterApi* | [**twitterGetVerifiedFollowers**](docs/Api/TwitterApi.md#twittergetverifiedfollowers) | **GET** /v1/twitter/users/{user_id}/verified_followers | Get verified followers
*TwitterApi* | [**twitterListBillingLogs**](docs/Api/TwitterApi.md#twitterlistbillinglogs) | **GET** /v1/twitter/stream/billing-logs | List billing logs
*TwitterApi* | [**twitterListDeliveryLogsForAFilterRule**](docs/Api/TwitterApi.md#twitterlistdeliverylogsforafilterrule) | **GET** /v1/twitter/stream/filter-rules/{rule_id}/logs | List delivery logs for a filter rule
*TwitterApi* | [**twitterListFilterRules**](docs/Api/TwitterApi.md#twitterlistfilterrules) | **GET** /v1/twitter/stream/filter-rules | List filter rules
*TwitterApi* | [**twitterListStreamMonitors**](docs/Api/TwitterApi.md#twitterliststreammonitors) | **GET** /v1/twitter/stream/monitors | List stream monitors
*TwitterApi* | [**twitterListTweetDeliveryLogs**](docs/Api/TwitterApi.md#twitterlisttweetdeliverylogs) | **GET** /v1/twitter/stream/logs | List tweet delivery logs
*TwitterApi* | [**twitterListWebhooks**](docs/Api/TwitterApi.md#twitterlistwebhooks) | **GET** /v1/twitter/stream/webhooks | List webhooks
*TwitterApi* | [**twitterRemoveWebhookFromMonitor**](docs/Api/TwitterApi.md#twitterremovewebhookfrommonitor) | **DELETE** /v1/twitter/stream/webhooks/{webhook_id} | Remove webhook from monitor
*TwitterApi* | [**twitterSearchCommunities**](docs/Api/TwitterApi.md#twittersearchcommunities) | **GET** /v1/twitter/communities/search | Search communities
*TwitterApi* | [**twitterSearchListTweets**](docs/Api/TwitterApi.md#twittersearchlisttweets) | **GET** /v1/twitter/lists/{list_id}/search_tweets | Search list tweets
*TwitterApi* | [**twitterSearchLists**](docs/Api/TwitterApi.md#twittersearchlists) | **GET** /v1/twitter/lists/search | Search lists
*TwitterApi* | [**twitterSearchPlaces**](docs/Api/TwitterApi.md#twittersearchplaces) | **GET** /v1/twitter/geo/search | Search places
*TwitterApi* | [**twitterSearchTweetsAcrossCommunities**](docs/Api/TwitterApi.md#twittersearchtweetsacrosscommunities) | **GET** /v1/twitter/communities/search_tweets | Search tweets across communities
*TwitterApi* | [**twitterSearchTweetsInACommunity**](docs/Api/TwitterApi.md#twittersearchtweetsinacommunity) | **GET** /v1/twitter/communities/{community_id}/search_tweets | Search tweets in a community
*TwitterApi* | [**twitterSearchUsers**](docs/Api/TwitterApi.md#twittersearchusers) | **GET** /v1/twitter/users/search_users | Search users
*TwitterApi* | [**twitterTestWebhookDelivery**](docs/Api/TwitterApi.md#twittertestwebhookdelivery) | **POST** /v1/twitter/stream/webhooks/test | Test webhook delivery
*TwitterApi* | [**twitterTwitterScraperHealthCheck**](docs/Api/TwitterApi.md#twittertwitterscraperhealthcheck) | **GET** /v1/twitter/health | Twitter scraper health check
*TwitterApi* | [**twitterTwitterScraperHealthCheckHead**](docs/Api/TwitterApi.md#twittertwitterscraperhealthcheckhead) | **HEAD** /v1/twitter/health | Twitter scraper health check
*TwitterApi* | [**twitterUpdateFilterRule**](docs/Api/TwitterApi.md#twitterupdatefilterrule) | **PATCH** /v1/twitter/stream/filter-rules/{rule_id} | Update filter rule
*TwitterApi* | [**twitterUpdateStreamMonitor**](docs/Api/TwitterApi.md#twitterupdatestreammonitor) | **PATCH** /v1/twitter/stream/monitors/{monitor_id} | Update stream monitor
*TwitterApi* | [**twitterValidateSearchQuery**](docs/Api/TwitterApi.md#twittervalidatesearchquery) | **POST** /v1/twitter/stream/filter-rules/validate | Validate search query
*VintedApi* | [**vintedGetItemDetails**](docs/Api/VintedApi.md#vintedgetitemdetails) | **GET** /v1/vinted/items/{item_id} | Get item details
*VintedApi* | [**vintedGetUserProfile**](docs/Api/VintedApi.md#vintedgetuserprofile) | **GET** /v1/vinted/users/{user_id} | Get user profile
*VintedApi* | [**vintedGetUserSListedItems**](docs/Api/VintedApi.md#vintedgetuserslisteditems) | **GET** /v1/vinted/users/{user_id}/items | Get user&#39;s listed items
*VintedApi* | [**vintedListColors**](docs/Api/VintedApi.md#vintedlistcolors) | **GET** /v1/vinted/colors | List colors
*VintedApi* | [**vintedListItemConditions**](docs/Api/VintedApi.md#vintedlistitemconditions) | **GET** /v1/vinted/statuses | List item conditions
*VintedApi* | [**vintedListMarkets**](docs/Api/VintedApi.md#vintedlistmarkets) | **GET** /v1/vinted/markets | List markets
*VintedApi* | [**vintedListPublicVintedMobileOperations**](docs/Api/VintedApi.md#vintedlistpublicvintedmobileoperations) | **GET** /v1/vinted/mobile/operations | List public Vinted mobile operations
*VintedApi* | [**vintedReadVintedMobileData**](docs/Api/VintedApi.md#vintedreadvintedmobiledata) | **POST** /v1/vinted/mobile/{operation} | Read Vinted mobile data
*VintedApi* | [**vintedSearchBrands**](docs/Api/VintedApi.md#vintedsearchbrands) | **GET** /v1/vinted/brands | Search brands
*VintedApi* | [**vintedSearchByImage**](docs/Api/VintedApi.md#vintedsearchbyimage) | **POST** /v1/vinted/search_by_image | Search by image
*VintedApi* | [**vintedSearchVintedItems**](docs/Api/VintedApi.md#vintedsearchvinteditems) | **GET** /v1/vinted/search | Search Vinted items
*VintedApi* | [**vintedVintedScraperHealthCheck**](docs/Api/VintedApi.md#vintedvintedscraperhealthcheck) | **GET** /v1/vinted/health | Vinted scraper health check
*VintedApi* | [**vintedVintedScraperHealthCheckHead**](docs/Api/VintedApi.md#vintedvintedscraperhealthcheckhead) | **HEAD** /v1/vinted/health | Vinted scraper health check
*WallapopApi* | [**wallapopAutocomplete**](docs/Api/WallapopApi.md#wallapopautocomplete) | **GET** /v1/wallapop/autocomplete | Autocomplete
*WallapopApi* | [**wallapopGetListingDetail**](docs/Api/WallapopApi.md#wallapopgetlistingdetail) | **GET** /v1/wallapop/items/{item_id} | Get listing detail
*WallapopApi* | [**wallapopGetUserListings**](docs/Api/WallapopApi.md#wallapopgetuserlistings) | **GET** /v1/wallapop/users/{user_id}/items | Get user listings
*WallapopApi* | [**wallapopGetUserProfile**](docs/Api/WallapopApi.md#wallapopgetuserprofile) | **GET** /v1/wallapop/users/{user_id} | Get user profile
*WallapopApi* | [**wallapopGetUserReviews**](docs/Api/WallapopApi.md#wallapopgetuserreviews) | **GET** /v1/wallapop/users/{user_id}/reviews | Get user reviews
*WallapopApi* | [**wallapopListCategories**](docs/Api/WallapopApi.md#wallapoplistcategories) | **GET** /v1/wallapop/categories | List categories
*WallapopApi* | [**wallapopListFilterOptions**](docs/Api/WallapopApi.md#wallapoplistfilteroptions) | **GET** /v1/wallapop/filters/{filter_id}/options | List filter options
*WallapopApi* | [**wallapopListMarkets**](docs/Api/WallapopApi.md#wallapoplistmarkets) | **GET** /v1/wallapop/markets | List markets
*WallapopApi* | [**wallapopListSearchFilters**](docs/Api/WallapopApi.md#wallapoplistsearchfilters) | **GET** /v1/wallapop/filters | List search filters
*WallapopApi* | [**wallapopSearchListings**](docs/Api/WallapopApi.md#wallapopsearchlistings) | **GET** /v1/wallapop/search | Search listings
*WallapopApi* | [**wallapopWallapopScraperHealthCheck**](docs/Api/WallapopApi.md#wallapopwallapopscraperhealthcheck) | **GET** /v1/wallapop/health | Wallapop scraper health check
*WallapopApi* | [**wallapopWallapopScraperHealthCheckHead**](docs/Api/WallapopApi.md#wallapopwallapopscraperhealthcheckhead) | **HEAD** /v1/wallapop/health | Wallapop scraper health check
*WalmartApi* | [**walmartBrowseACategory**](docs/Api/WalmartApi.md#walmartbrowseacategory) | **GET** /v1/walmart/category | Browse a category
*WalmartApi* | [**walmartDealsRollbacksAndClearance**](docs/Api/WalmartApi.md#walmartdealsrollbacksandclearance) | **GET** /v1/walmart/deals | Deals, rollbacks and clearance
*WalmartApi* | [**walmartGetASellerSCatalogue**](docs/Api/WalmartApi.md#walmartgetasellerscatalogue) | **GET** /v1/walmart/sellers/{seller_id}/products | Get a seller&#39;s catalogue
*WalmartApi* | [**walmartGetProductDetail**](docs/Api/WalmartApi.md#walmartgetproductdetail) | **GET** /v1/walmart/products/{item_id} | Get product detail
*WalmartApi* | [**walmartGetProductReviews**](docs/Api/WalmartApi.md#walmartgetproductreviews) | **GET** /v1/walmart/products/{item_id}/reviews | Get product reviews
*WalmartApi* | [**walmartGetSellerProfile**](docs/Api/WalmartApi.md#walmartgetsellerprofile) | **GET** /v1/walmart/sellers/{seller_id} | Get seller profile
*WalmartApi* | [**walmartGetStoreNearbyStores**](docs/Api/WalmartApi.md#walmartgetstorenearbystores) | **GET** /v1/walmart/stores/{store_id} | Get store + nearby stores
*WalmartApi* | [**walmartListSupportedMarkets**](docs/Api/WalmartApi.md#walmartlistsupportedmarkets) | **GET** /v1/walmart/markets | List supported markets
*WalmartApi* | [**walmartSearchProducts**](docs/Api/WalmartApi.md#walmartsearchproducts) | **GET** /v1/walmart/search | Search products
*WalmartApi* | [**walmartSearchSuggestions**](docs/Api/WalmartApi.md#walmartsearchsuggestions) | **GET** /v1/walmart/autocomplete | Search suggestions
*WalmartApi* | [**walmartWalmartScraperHealthCheck**](docs/Api/WalmartApi.md#walmartwalmartscraperhealthcheck) | **GET** /v1/walmart/health | Walmart scraper health check
*WalmartApi* | [**walmartWalmartScraperHealthCheckHead**](docs/Api/WalmartApi.md#walmartwalmartscraperhealthcheckhead) | **HEAD** /v1/walmart/health | Walmart scraper health check
*WebApi* | [**webDetectAntiBotAndCaptchaSystems**](docs/Api/WebApi.md#webdetectantibotandcaptchasystems) | **POST** /v1/web/detect | Detect anti-bot and CAPTCHA systems
*WebApi* | [**webExtractStructuredData**](docs/Api/WebApi.md#webextractstructureddata) | **POST** /v1/web/extract | Extract structured data
*WebApi* | [**webGetAHostSPreset**](docs/Api/WebApi.md#webgetahostspreset) | **GET** /v1/web/presets/{host} | Get a host&#39;s preset
*WebApi* | [**webPollAnAutoUnblockDiscoveryJob**](docs/Api/WebApi.md#webpollanautounblockdiscoveryjob) | **GET** /v1/web/unblock/{job_id} | Poll an auto-unblock discovery job
*WebApi* | [**webScrapeAUrl**](docs/Api/WebApi.md#webscrapeaurl) | **POST** /v1/web/scrape | Scrape a URL
*WebApi* | [**webTakeAScreenshot**](docs/Api/WebApi.md#webtakeascreenshot) | **POST** /v1/web/screenshot | Take a screenshot
*WebApi* | [**webWebScraperHealthCheck**](docs/Api/WebApi.md#webwebscraperhealthcheck) | **GET** /v1/web/health | Web scraper health check
*WebApi* | [**webWebScraperHealthCheckHead**](docs/Api/WebApi.md#webwebscraperhealthcheckhead) | **HEAD** /v1/web/health | Web scraper health check
*YahooApi* | [**yahooImageSearch**](docs/Api/YahooApi.md#yahooimagesearch) | **GET** /v1/yahoo/images | Image search
*YahooApi* | [**yahooListSupportedMarkets**](docs/Api/YahooApi.md#yahoolistsupportedmarkets) | **GET** /v1/yahoo/markets | List supported markets
*YahooApi* | [**yahooNewsSearch**](docs/Api/YahooApi.md#yahoonewssearch) | **GET** /v1/yahoo/news | News search
*YahooApi* | [**yahooSearchSuggestions**](docs/Api/YahooApi.md#yahoosearchsuggestions) | **GET** /v1/yahoo/autocomplete | Search suggestions
*YahooApi* | [**yahooVideoSearch**](docs/Api/YahooApi.md#yahoovideosearch) | **GET** /v1/yahoo/videos | Video search
*YahooApi* | [**yahooWebSearch**](docs/Api/YahooApi.md#yahoowebsearch) | **GET** /v1/yahoo/search | Web search
*YahooApi* | [**yahooYahooScraperHealthCheck**](docs/Api/YahooApi.md#yahooyahooscraperhealthcheck) | **GET** /v1/yahoo/health | Yahoo scraper health check
*YahooApi* | [**yahooYahooScraperHealthCheckHead**](docs/Api/YahooApi.md#yahooyahooscraperhealthcheckhead) | **HEAD** /v1/yahoo/health | Yahoo scraper health check
*YandexApi* | [**yandexImageSearch**](docs/Api/YandexApi.md#yandeximagesearch) | **GET** /v1/yandex/images/search | Image search
*YandexApi* | [**yandexListSupportedMarkets**](docs/Api/YandexApi.md#yandexlistsupportedmarkets) | **GET** /v1/yandex/markets | List supported markets
*YandexApi* | [**yandexReverseImageSearch**](docs/Api/YandexApi.md#yandexreverseimagesearch) | **GET** /v1/yandex/images/reverse | Reverse image search
*YandexApi* | [**yandexWebSearch**](docs/Api/YandexApi.md#yandexwebsearch) | **GET** /v1/yandex/search | Web search
*YandexApi* | [**yandexYandexScraperHealthCheck**](docs/Api/YandexApi.md#yandexyandexscraperhealthcheck) | **GET** /v1/yandex/health | Yandex scraper health check
*YandexApi* | [**yandexYandexScraperHealthCheckHead**](docs/Api/YandexApi.md#yandexyandexscraperhealthcheckhead) | **HEAD** /v1/yandex/health | Yandex scraper health check
*YelpApi* | [**yelpListMarkets**](docs/Api/YelpApi.md#yelplistmarkets) | **GET** /v1/yelp/markets | List markets
*YelpApi* | [**yelpSearchBusinesses**](docs/Api/YelpApi.md#yelpsearchbusinesses) | **GET** /v1/yelp/search | Search businesses
*YouTubeApi* | [**youtubeBatchVideoDetail**](docs/Api/YouTubeApi.md#youtubebatchvideodetail) | **POST** /v1/youtube/videos/batch | Batch video detail
*YouTubeApi* | [**youtubeChannelAbout**](docs/Api/YouTubeApi.md#youtubechannelabout) | **GET** /v1/youtube/channels/{channel_id}/about | Channel about
*YouTubeApi* | [**youtubeChannelPlaylists**](docs/Api/YouTubeApi.md#youtubechannelplaylists) | **GET** /v1/youtube/channels/{channel_id}/playlists | Channel playlists
*YouTubeApi* | [**youtubeChannelShorts**](docs/Api/YouTubeApi.md#youtubechannelshorts) | **GET** /v1/youtube/channels/{channel_id}/shorts | Channel shorts
*YouTubeApi* | [**youtubeChannelStreams**](docs/Api/YouTubeApi.md#youtubechannelstreams) | **GET** /v1/youtube/channels/{channel_id}/streams | Channel streams
*YouTubeApi* | [**youtubeChannelVideos**](docs/Api/YouTubeApi.md#youtubechannelvideos) | **GET** /v1/youtube/channels/{channel_id}/videos | Channel videos
*YouTubeApi* | [**youtubeCommentReplies**](docs/Api/YouTubeApi.md#youtubecommentreplies) | **GET** /v1/youtube/videos/{video_id}/comments/{comment_id}/replies | Comment replies
*YouTubeApi* | [**youtubeCommunityPostComments**](docs/Api/YouTubeApi.md#youtubecommunitypostcomments) | **GET** /v1/youtube/posts/{post_id}/comments | Community post comments
*YouTubeApi* | [**youtubeCommunityPosts**](docs/Api/YouTubeApi.md#youtubecommunityposts) | **GET** /v1/youtube/channels/{channel_id}/community | Community posts
*YouTubeApi* | [**youtubeContentRegions**](docs/Api/YouTubeApi.md#youtubecontentregions) | **GET** /v1/youtube/regions | Content regions
*YouTubeApi* | [**youtubeGetACommunityPost**](docs/Api/YouTubeApi.md#youtubegetacommunitypost) | **GET** /v1/youtube/posts/{post_id} | Get a community post
*YouTubeApi* | [**youtubeGetAMixRadioQueue**](docs/Api/YouTubeApi.md#youtubegetamixradioqueue) | **GET** /v1/youtube/mixes/{playlist_id} | Get a mix / radio queue
*YouTubeApi* | [**youtubeGetAShort**](docs/Api/YouTubeApi.md#youtubegetashort) | **GET** /v1/youtube/shorts/{video_id} | Get a Short
*YouTubeApi* | [**youtubeGetChannelDetail**](docs/Api/YouTubeApi.md#youtubegetchanneldetail) | **GET** /v1/youtube/channels/{channel_id} | Get channel detail
*YouTubeApi* | [**youtubeGetPlaylistDetail**](docs/Api/YouTubeApi.md#youtubegetplaylistdetail) | **GET** /v1/youtube/playlists/{playlist_id} | Get playlist detail
*YouTubeApi* | [**youtubeGetVideoDetail**](docs/Api/YouTubeApi.md#youtubegetvideodetail) | **GET** /v1/youtube/videos/{video_id} | Get video detail
*YouTubeApi* | [**youtubeGuestHomeFeed**](docs/Api/YouTubeApi.md#youtubeguesthomefeed) | **GET** /v1/youtube/home | Guest home feed
*YouTubeApi* | [**youtubeKeywordSuggestions**](docs/Api/YouTubeApi.md#youtubekeywordsuggestions) | **GET** /v1/youtube/autocomplete | Keyword suggestions
*YouTubeApi* | [**youtubeListCaptionTracks**](docs/Api/YouTubeApi.md#youtubelistcaptiontracks) | **GET** /v1/youtube/videos/{video_id}/captions | List caption tracks
*YouTubeApi* | [**youtubeLiveChatMessages**](docs/Api/YouTubeApi.md#youtubelivechatmessages) | **GET** /v1/youtube/videos/{video_id}/live_chat | Live chat messages
*YouTubeApi* | [**youtubeOembedMetadata**](docs/Api/YouTubeApi.md#youtubeoembedmetadata) | **GET** /v1/youtube/oembed | oEmbed metadata
*YouTubeApi* | [**youtubePlaylistItemsPage**](docs/Api/YouTubeApi.md#youtubeplaylistitemspage) | **GET** /v1/youtube/playlists/{playlist_id}/items | Playlist items page
*YouTubeApi* | [**youtubeRelatedVideos**](docs/Api/YouTubeApi.md#youtuberelatedvideos) | **GET** /v1/youtube/videos/{video_id}/related | Related videos
*YouTubeApi* | [**youtubeResolveHandleUrlToId**](docs/Api/YouTubeApi.md#youtuberesolvehandleurltoid) | **GET** /v1/youtube/channels/resolve | Resolve handle/URL to id
*YouTubeApi* | [**youtubeSearchWithinAChannel**](docs/Api/YouTubeApi.md#youtubesearchwithinachannel) | **GET** /v1/youtube/channels/{channel_id}/search | Search within a channel
*YouTubeApi* | [**youtubeSearchYoutube**](docs/Api/YouTubeApi.md#youtubesearchyoutube) | **GET** /v1/youtube/search | Search YouTube
*YouTubeApi* | [**youtubeSearchYoutubeMusic**](docs/Api/YouTubeApi.md#youtubesearchyoutubemusic) | **GET** /v1/youtube/music/search | Search YouTube Music
*YouTubeApi* | [**youtubeShortsBySound**](docs/Api/YouTubeApi.md#youtubeshortsbysound) | **GET** /v1/youtube/shorts/by_sound/{sound_id} | Shorts by sound
*YouTubeApi* | [**youtubeStreamFormats**](docs/Api/YouTubeApi.md#youtubestreamformats) | **GET** /v1/youtube/videos/{video_id}/streams | Stream formats
*YouTubeApi* | [**youtubeSubscriberCountFast**](docs/Api/YouTubeApi.md#youtubesubscribercountfast) | **GET** /v1/youtube/channels/{channel_id}/subscriber_count | Subscriber count (fast)
*YouTubeApi* | [**youtubeSupportedMarkets**](docs/Api/YouTubeApi.md#youtubesupportedmarkets) | **GET** /v1/youtube/markets | Supported markets
*YouTubeApi* | [**youtubeTrendingShorts**](docs/Api/YouTubeApi.md#youtubetrendingshorts) | **GET** /v1/youtube/trending/shorts | Trending shorts
*YouTubeApi* | [**youtubeTrendingVideos**](docs/Api/YouTubeApi.md#youtubetrendingvideos) | **GET** /v1/youtube/trending | Trending videos
*YouTubeApi* | [**youtubeUiLanguages**](docs/Api/YouTubeApi.md#youtubeuilanguages) | **GET** /v1/youtube/languages | UI languages
*YouTubeApi* | [**youtubeVideoCategories**](docs/Api/YouTubeApi.md#youtubevideocategories) | **GET** /v1/youtube/categories | Video categories
*YouTubeApi* | [**youtubeVideoComments**](docs/Api/YouTubeApi.md#youtubevideocomments) | **GET** /v1/youtube/videos/{video_id}/comments | Video comments
*YouTubeApi* | [**youtubeVideoTranscript**](docs/Api/YouTubeApi.md#youtubevideotranscript) | **GET** /v1/youtube/videos/{video_id}/transcript | Video transcript
*YouTubeApi* | [**youtubeVideosUnderAHashtag**](docs/Api/YouTubeApi.md#youtubevideosunderahashtag) | **GET** /v1/youtube/hashtags/{tag} | Videos under a hashtag
*YouTubeApi* | [**youtubeYoutubeScraperHealthCheck**](docs/Api/YouTubeApi.md#youtubeyoutubescraperhealthcheck) | **GET** /v1/youtube/health | YouTube scraper health check
*YouTubeApi* | [**youtubeYoutubeScraperHealthCheckHead**](docs/Api/YouTubeApi.md#youtubeyoutubescraperhealthcheckhead) | **HEAD** /v1/youtube/health | YouTube scraper health check
*ZillowApi* | [**zillowGetAgentProfileListings**](docs/Api/ZillowApi.md#zillowgetagentprofilelistings) | **GET** /v1/zillow/agent | Get agent profile + listings
*ZillowApi* | [**zillowGetMultifamilyBuilding**](docs/Api/ZillowApi.md#zillowgetmultifamilybuilding) | **GET** /v1/zillow/building | Get multifamily building
*ZillowApi* | [**zillowGetPropertyDetail**](docs/Api/ZillowApi.md#zillowgetpropertydetail) | **GET** /v1/zillow/property/{zpid} | Get property detail
*ZillowApi* | [**zillowGetPropertyDetailByUrl**](docs/Api/ZillowApi.md#zillowgetpropertydetailbyurl) | **GET** /v1/zillow/property | Get property detail by URL
*ZillowApi* | [**zillowListCoverageMarkets**](docs/Api/ZillowApi.md#zillowlistcoveragemarkets) | **GET** /v1/zillow/markets | List coverage markets
*ZillowApi* | [**zillowRegionAddressSuggestions**](docs/Api/ZillowApi.md#zillowregionaddresssuggestions) | **GET** /v1/zillow/autocomplete | Region/address suggestions
*ZillowApi* | [**zillowSearchProperties**](docs/Api/ZillowApi.md#zillowsearchproperties) | **GET** /v1/zillow/search | Search properties
*ZillowApi* | [**zillowZillowScraperHealthCheck**](docs/Api/ZillowApi.md#zillowzillowscraperhealthcheck) | **GET** /v1/zillow/health | Zillow scraper health check
*ZillowApi* | [**zillowZillowScraperHealthCheckHead**](docs/Api/ZillowApi.md#zillowzillowscraperhealthcheckhead) | **HEAD** /v1/zillow/health | Zillow scraper health check

## Models

- [AISummary](docs/Model/AISummary.md)
- [AccountInfo](docs/Model/AccountInfo.md)
- [AccountWebhookDeliveries403Response](docs/Model/AccountWebhookDeliveries403Response.md)
- [Address](docs/Model/Address.md)
- [AgentTrialInfo](docs/Model/AgentTrialInfo.md)
- [AllegroBreadcrumb](docs/Model/AllegroBreadcrumb.md)
- [AllegroCategoryNode](docs/Model/AllegroCategoryNode.md)
- [AllegroDetail](docs/Model/AllegroDetail.md)
- [AllegroFeature](docs/Model/AllegroFeature.md)
- [AllegroFeatureMention](docs/Model/AllegroFeatureMention.md)
- [AllegroGalleryImage](docs/Model/AllegroGalleryImage.md)
- [AllegroItem](docs/Model/AllegroItem.md)
- [AllegroOpinion](docs/Model/AllegroOpinion.md)
- [AllegroOpinions](docs/Model/AllegroOpinions.md)
- [AllegroPage](docs/Model/AllegroPage.md)
- [AllegroRatedOffer](docs/Model/AllegroRatedOffer.md)
- [AllegroRating](docs/Model/AllegroRating.md)
- [AllegroRatingBucket](docs/Model/AllegroRatingBucket.md)
- [AllegroRatings](docs/Model/AllegroRatings.md)
- [AllegroRepresentativeOffer](docs/Model/AllegroRepresentativeOffer.md)
- [AllegroReview](docs/Model/AllegroReview.md)
- [AllegroReviews](docs/Model/AllegroReviews.md)
- [AllegroSellerReply](docs/Model/AllegroSellerReply.md)
- [AllegroSellerSummary](docs/Model/AllegroSellerSummary.md)
- [AllegroShippingOption](docs/Model/AllegroShippingOption.md)
- [AllegroShop](docs/Model/AllegroShop.md)
- [AllegroShopTab](docs/Model/AllegroShopTab.md)
- [AllegroSuggestion](docs/Model/AllegroSuggestion.md)
- [AllegroSuggestions](docs/Model/AllegroSuggestions.md)
- [AppliedFilters](docs/Model/AppliedFilters.md)
- [AsyncAccepted](docs/Model/AsyncAccepted.md)
- [AsyncAcceptedNextAction](docs/Model/AsyncAcceptedNextAction.md)
- [AsyncCallbackStatus](docs/Model/AsyncCallbackStatus.md)
- [AutoScout24FiltersResponse](docs/Model/AutoScout24FiltersResponse.md)
- [AutoScout24Listing](docs/Model/AutoScout24Listing.md)
- [AutoScout24ListingDetail](docs/Model/AutoScout24ListingDetail.md)
- [AutoScout24ListingResponse](docs/Model/AutoScout24ListingResponse.md)
- [AutoScout24Market](docs/Model/AutoScout24Market.md)
- [AutoScout24MarketsResponse](docs/Model/AutoScout24MarketsResponse.md)
- [AutoScout24SearchResponse](docs/Model/AutoScout24SearchResponse.md)
- [BatchItem](docs/Model/BatchItem.md)
- [BatchRequest](docs/Model/BatchRequest.md)
- [BillingLogListResponse](docs/Model/BillingLogListResponse.md)
- [BillingLogResponse](docs/Model/BillingLogResponse.md)
- [BrandsResponse](docs/Model/BrandsResponse.md)
- [BraveAutocompleteResponse](docs/Model/BraveAutocompleteResponse.md)
- [BraveLocaleOption](docs/Model/BraveLocaleOption.md)
- [BraveLocalesResponse](docs/Model/BraveLocalesResponse.md)
- [BravePagedResponse](docs/Model/BravePagedResponse.md)
- [BraveResponse](docs/Model/BraveResponse.md)
- [BraveResult](docs/Model/BraveResult.md)
- [BraveSearchResponse](docs/Model/BraveSearchResponse.md)
- [BraveSuggestion](docs/Model/BraveSuggestion.md)
- [Business](docs/Model/Business.md)
- [BusinessRef](docs/Model/BusinessRef.md)
- [BusinessResponse](docs/Model/BusinessResponse.md)
- [CategoriesResponse](docs/Model/CategoriesResponse.md)
- [Category](docs/Model/Category.md)
- [CategoryBusiness](docs/Model/CategoryBusiness.md)
- [CategoryInfo](docs/Model/CategoryInfo.md)
- [CategoryLevel](docs/Model/CategoryLevel.md)
- [CategoryNode](docs/Model/CategoryNode.md)
- [CategoryResponse](docs/Model/CategoryResponse.md)
- [ChatGPTAskRequest](docs/Model/ChatGPTAskRequest.md)
- [ChatGPTBrandVisibilityRequest](docs/Model/ChatGPTBrandVisibilityRequest.md)
- [ColorsResponse](docs/Model/ColorsResponse.md)
- [Consumer](docs/Model/Consumer.md)
- [Contact](docs/Model/Contact.md)
- [CopilotAskRequest](docs/Model/CopilotAskRequest.md)
- [CopilotBrandVisibilityRequest](docs/Model/CopilotBrandVisibilityRequest.md)
- [ExtractRequest](docs/Model/ExtractRequest.md)
- [ExtractRule](docs/Model/ExtractRule.md)
- [FeedbackRequest](docs/Model/FeedbackRequest.md)
- [FilterRuleCreate](docs/Model/FilterRuleCreate.md)
- [FilterRuleListResponse](docs/Model/FilterRuleListResponse.md)
- [FilterRuleResponse](docs/Model/FilterRuleResponse.md)
- [FilterRuleUpdate](docs/Model/FilterRuleUpdate.md)
- [FilterRuleValidateRequest](docs/Model/FilterRuleValidateRequest.md)
- [FilterRuleValidateResponse](docs/Model/FilterRuleValidateResponse.md)
- [GeminiAskRequest](docs/Model/GeminiAskRequest.md)
- [GeminiBrandVisibilityRequest](docs/Model/GeminiBrandVisibilityRequest.md)
- [GitHubAccountPreview](docs/Model/GitHubAccountPreview.md)
- [GitHubAchievement](docs/Model/GitHubAchievement.md)
- [GitHubActivityBlock](docs/Model/GitHubActivityBlock.md)
- [GitHubActivityOverview](docs/Model/GitHubActivityOverview.md)
- [GitHubActivityRow](docs/Model/GitHubActivityRow.md)
- [GitHubCalendarDay](docs/Model/GitHubCalendarDay.md)
- [GitHubCommitActor](docs/Model/GitHubCommitActor.md)
- [GitHubCommitChecks](docs/Model/GitHubCommitChecks.md)
- [GitHubCommunityFile](docs/Model/GitHubCommunityFile.md)
- [GitHubContributions](docs/Model/GitHubContributions.md)
- [GitHubForkComparison](docs/Model/GitHubForkComparison.md)
- [GitHubFundingLink](docs/Model/GitHubFundingLink.md)
- [GitHubLanguage](docs/Model/GitHubLanguage.md)
- [GitHubLatestCommit](docs/Model/GitHubLatestCommit.md)
- [GitHubNamedLink](docs/Model/GitHubNamedLink.md)
- [GitHubPagination](docs/Model/GitHubPagination.md)
- [GitHubProfile](docs/Model/GitHubProfile.md)
- [GitHubProfileResponse](docs/Model/GitHubProfileResponse.md)
- [GitHubReadme](docs/Model/GitHubReadme.md)
- [GitHubReadmeHeading](docs/Model/GitHubReadmeHeading.md)
- [GitHubRepository](docs/Model/GitHubRepository.md)
- [GitHubRepositoryAccount](docs/Model/GitHubRepositoryAccount.md)
- [GitHubRepositoryFile](docs/Model/GitHubRepositoryFile.md)
- [GitHubRepositoryFunding](docs/Model/GitHubRepositoryFunding.md)
- [GitHubRepositoryIdentity](docs/Model/GitHubRepositoryIdentity.md)
- [GitHubRepositoryLanguage](docs/Model/GitHubRepositoryLanguage.md)
- [GitHubRepositoryLicense](docs/Model/GitHubRepositoryLicense.md)
- [GitHubRepositoryReadme](docs/Model/GitHubRepositoryReadme.md)
- [GitHubRepositoryReference](docs/Model/GitHubRepositoryReference.md)
- [GitHubRepositoryRelease](docs/Model/GitHubRepositoryRelease.md)
- [GitHubRepositoryResponse](docs/Model/GitHubRepositoryResponse.md)
- [GitHubSocialAccount](docs/Model/GitHubSocialAccount.md)
- [GitHubStatus](docs/Model/GitHubStatus.md)
- [GitHubTextLink](docs/Model/GitHubTextLink.md)
- [GoogleResolveItem](docs/Model/GoogleResolveItem.md)
- [GoogleResolveRequest](docs/Model/GoogleResolveRequest.md)
- [GoogleResolveResponse](docs/Model/GoogleResolveResponse.md)
- [GoogleResolveRow](docs/Model/GoogleResolveRow.md)
- [GrokAskRequest](docs/Model/GrokAskRequest.md)
- [GrokBrandVisibilityRequest](docs/Model/GrokBrandVisibilityRequest.md)
- [HTTPValidationError](docs/Model/HTTPValidationError.md)
- [ItemDetailResponse](docs/Model/ItemDetailResponse.md)
- [KayakAirline](docs/Model/KayakAirline.md)
- [KayakAirport](docs/Model/KayakAirport.md)
- [KayakAmenityGroup](docs/Model/KayakAmenityGroup.md)
- [KayakBagAllowance](docs/Model/KayakBagAllowance.md)
- [KayakBed](docs/Model/KayakBed.md)
- [KayakCalendar](docs/Model/KayakCalendar.md)
- [KayakCalendarDay](docs/Model/KayakCalendarDay.md)
- [KayakCar](docs/Model/KayakCar.md)
- [KayakCarFilters](docs/Model/KayakCarFilters.md)
- [KayakCarLocation](docs/Model/KayakCarLocation.md)
- [KayakCarOffer](docs/Model/KayakCarOffer.md)
- [KayakCarSearch](docs/Model/KayakCarSearch.md)
- [KayakCountedText](docs/Model/KayakCountedText.md)
- [KayakExplore](docs/Model/KayakExplore.md)
- [KayakExploreDestination](docs/Model/KayakExploreDestination.md)
- [KayakFilterOption](docs/Model/KayakFilterOption.md)
- [KayakFlight](docs/Model/KayakFlight.md)
- [KayakFlightFilters](docs/Model/KayakFlightFilters.md)
- [KayakFlightLeg](docs/Model/KayakFlightLeg.md)
- [KayakFlightOffer](docs/Model/KayakFlightOffer.md)
- [KayakFlightSearch](docs/Model/KayakFlightSearch.md)
- [KayakFlightSegment](docs/Model/KayakFlightSegment.md)
- [KayakHotel](docs/Model/KayakHotel.md)
- [KayakHotelCalendar](docs/Model/KayakHotelCalendar.md)
- [KayakHotelCalendarDay](docs/Model/KayakHotelCalendarDay.md)
- [KayakHotelDetails](docs/Model/KayakHotelDetails.md)
- [KayakHotelFilters](docs/Model/KayakHotelFilters.md)
- [KayakHotelOffer](docs/Model/KayakHotelOffer.md)
- [KayakHotelRates](docs/Model/KayakHotelRates.md)
- [KayakHotelReviews](docs/Model/KayakHotelReviews.md)
- [KayakHotelSearch](docs/Model/KayakHotelSearch.md)
- [KayakMarket](docs/Model/KayakMarket.md)
- [KayakMarkets](docs/Model/KayakMarkets.md)
- [KayakNamedCode](docs/Model/KayakNamedCode.md)
- [KayakNearbyPlace](docs/Model/KayakNearbyPlace.md)
- [KayakPassengers](docs/Model/KayakPassengers.md)
- [KayakPhoto](docs/Model/KayakPhoto.md)
- [KayakPlace](docs/Model/KayakPlace.md)
- [KayakPlaceRef](docs/Model/KayakPlaceRef.md)
- [KayakPlaces](docs/Model/KayakPlaces.md)
- [KayakPolicy](docs/Model/KayakPolicy.md)
- [KayakPriceSummary](docs/Model/KayakPriceSummary.md)
- [KayakRate](docs/Model/KayakRate.md)
- [KayakRating](docs/Model/KayakRating.md)
- [KayakReview](docs/Model/KayakReview.md)
- [KayakReviewSummary](docs/Model/KayakReviewSummary.md)
- [KayakSearchedLeg](docs/Model/KayakSearchedLeg.md)
- [KayakTravelerCounts](docs/Model/KayakTravelerCounts.md)
- [Language](docs/Model/Language.md)
- [Location](docs/Model/Location.md)
- [MarketsResponse](docs/Model/MarketsResponse.md)
- [MetaAIAskRequest](docs/Model/MetaAIAskRequest.md)
- [PortalApiRoutersV1AsosSearchResponse](docs/Model/PortalApiRoutersV1AsosSearchResponse.md)
- [PortalApiRoutersV1TrustpilotSearchResponse](docs/Model/PortalApiRoutersV1TrustpilotSearchResponse.md)
- [PortalApiRoutersV1TwitterFilterRulesFilterRulePricingResponse](docs/Model/PortalApiRoutersV1TwitterFilterRulesFilterRulePricingResponse.md)
- [PortalApiRoutersVintedSchemasSearchResponse](docs/Model/PortalApiRoutersVintedSchemasSearchResponse.md)
- [Price](docs/Model/Price.md)
- [PriceValue](docs/Model/PriceValue.md)
- [Product](docs/Model/Product.md)
- [ProductResponse](docs/Model/ProductResponse.md)
- [QuoteRequest](docs/Model/QuoteRequest.md)
- [RatingDistribution](docs/Model/RatingDistribution.md)
- [RecentReview](docs/Model/RecentReview.md)
- [Reply](docs/Model/Reply.md)
- [ReplyBehavior](docs/Model/ReplyBehavior.md)
- [Review](docs/Model/Review.md)
- [ReviewResponse](docs/Model/ReviewResponse.md)
- [ReviewsResponse](docs/Model/ReviewsResponse.md)
- [ScreenshotRequest](docs/Model/ScreenshotRequest.md)
- [SearchBusiness](docs/Model/SearchBusiness.md)
- [SimilarBusiness](docs/Model/SimilarBusiness.md)
- [StatusesResponse](docs/Model/StatusesResponse.md)
- [StockProduct](docs/Model/StockProduct.md)
- [StockResponse](docs/Model/StockResponse.md)
- [StreamMonitorCreate](docs/Model/StreamMonitorCreate.md)
- [StreamMonitorListResponse](docs/Model/StreamMonitorListResponse.md)
- [StreamMonitorResponse](docs/Model/StreamMonitorResponse.md)
- [StreamMonitorUpdate](docs/Model/StreamMonitorUpdate.md)
- [SubscriptionInfo](docs/Model/SubscriptionInfo.md)
- [Topic](docs/Model/Topic.md)
- [UserItemsResponse](docs/Model/UserItemsResponse.md)
- [UserProfileResponse](docs/Model/UserProfileResponse.md)
- [ValidationError](docs/Model/ValidationError.md)
- [Variant](docs/Model/Variant.md)
- [Verification](docs/Model/Verification.md)
- [VintedBrand](docs/Model/VintedBrand.md)
- [VintedColor](docs/Model/VintedColor.md)
- [VintedImageSearchRequest](docs/Model/VintedImageSearchRequest.md)
- [VintedItemDetail](docs/Model/VintedItemDetail.md)
- [VintedItemSummary](docs/Model/VintedItemSummary.md)
- [VintedMobileReadRequest](docs/Model/VintedMobileReadRequest.md)
- [VintedPagination](docs/Model/VintedPagination.md)
- [VintedPhoto](docs/Model/VintedPhoto.md)
- [VintedPrice](docs/Model/VintedPrice.md)
- [VintedSellerSummary](docs/Model/VintedSellerSummary.md)
- [VintedStatus](docs/Model/VintedStatus.md)
- [VintedUserProfile](docs/Model/VintedUserProfile.md)
- [VintedUserSummary](docs/Model/VintedUserSummary.md)
- [WebDetectRequest](docs/Model/WebDetectRequest.md)
- [WebPreset](docs/Model/WebPreset.md)
- [WebPresetSettings](docs/Model/WebPresetSettings.md)
- [WebScrapeRequest](docs/Model/WebScrapeRequest.md)
- [WebhookCreate](docs/Model/WebhookCreate.md)
- [WebhookDeliveries](docs/Model/WebhookDeliveries.md)
- [WebhookDelivery](docs/Model/WebhookDelivery.md)
- [WebhookEvent](docs/Model/WebhookEvent.md)
- [WebhookListItem](docs/Model/WebhookListItem.md)
- [WebhookListResponse](docs/Model/WebhookListResponse.md)
- [WebhookResponse](docs/Model/WebhookResponse.md)
- [WebhookSecret](docs/Model/WebhookSecret.md)
- [WebhookTestRequest](docs/Model/WebhookTestRequest.md)
- [WebhookTestResponse](docs/Model/WebhookTestResponse.md)
- [YelpBusiness](docs/Model/YelpBusiness.md)
- [YelpCategory](docs/Model/YelpCategory.md)
- [YelpFilterGroup](docs/Model/YelpFilterGroup.md)
- [YelpFilterOption](docs/Model/YelpFilterOption.md)
- [YelpHours](docs/Model/YelpHours.md)
- [YelpLink](docs/Model/YelpLink.md)
- [YelpMarket](docs/Model/YelpMarket.md)
- [YelpMarketsResponse](docs/Model/YelpMarketsResponse.md)
- [YelpResolvedLocation](docs/Model/YelpResolvedLocation.md)
- [YelpSearchResponse](docs/Model/YelpSearchResponse.md)

## Authorization

Authentication schemes defined for the API:
### ApiKeyAuth

- **Type**: API key
- **API key parameter name**: X-API-Key
- **Location**: HTTP header


## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `0.1.0`
    - Package version: `0.3.1`
    - Generator version: `7.10.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
