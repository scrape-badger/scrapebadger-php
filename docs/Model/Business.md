# # Business

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Trustpilot business unit id. |
**name** | **string** |  |
**domain** | **string** | The name to pass to the other endpoints. |
**trustpilot_url** | **string** |  |
**website_url** | **string** |  | [optional]
**logo_url** | **string** |  | [optional]
**trust_score** | **float** |  | [optional]
**stars** | **float** |  | [optional]
**review_count** | **int** |  |
**review_count_last_12_months** | **int** |  | [optional]
**rating_distribution** | [**\ScrapeBadger\Model\RatingDistribution**](RatingDistribution.md) |  | [optional]
**categories** | [**\ScrapeBadger\Model\Category[]**](Category.md) |  |
**category_path** | [**\ScrapeBadger\Model\CategoryLevel[]**](CategoryLevel.md) | The primary category&#39;s path, top level first. |
**country_code** | **string** |  | [optional]
**is_claimed** | **bool** |  |
**claimed_at** | **string** |  | [optional]
**is_closed** | **bool** |  |
**is_temporarily_closed** | **bool** |  |
**is_collecting_reviews** | **bool** |  |
**verification** | [**\ScrapeBadger\Model\Verification**](Verification.md) |  |
**reply_behavior** | [**\ScrapeBadger\Model\ReplyBehavior**](ReplyBehavior.md) |  | [optional]
**contact** | [**\ScrapeBadger\Model\Contact**](Contact.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
