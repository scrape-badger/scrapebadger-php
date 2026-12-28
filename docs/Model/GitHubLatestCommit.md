# # GitHubLatestCommit

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sha** | **string** |  |
**link** | **string** |  |
**message** | **string** |  |
**message_html** | **string** |  | [optional]
**body** | **string** |  | [optional]
**body_html** | **string** |  | [optional]
**committed_at** | **\DateTime** |  | [optional]
**committed_utc** | **float** |  | [optional]
**pushed_at** | **\DateTime** |  | [optional]
**pushed_utc** | **float** |  | [optional]
**authors** | [**\ScrapeBadger\Model\GitHubCommitActor[]**](GitHubCommitActor.md) |  | [optional]
**committer** | [**\ScrapeBadger\Model\GitHubCommitActor**](GitHubCommitActor.md) |  | [optional]
**pusher** | [**\ScrapeBadger\Model\GitHubCommitActor**](GitHubCommitActor.md) |  | [optional]
**checks** | [**\ScrapeBadger\Model\GitHubCommitChecks**](GitHubCommitChecks.md) |  | [optional]
**is_spoofed** | **bool** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
