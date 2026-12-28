# # GitHubRepositoryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**repository** | [**\ScrapeBadger\Model\GitHubRepositoryIdentity**](GitHubRepositoryIdentity.md) |  |
**latest_commit** | [**\ScrapeBadger\Model\GitHubLatestCommit**](GitHubLatestCommit.md) |  | [optional]
**readme** | [**\ScrapeBadger\Model\GitHubRepositoryReadme**](GitHubRepositoryReadme.md) |  | [optional]
**files** | [**\ScrapeBadger\Model\GitHubRepositoryFile[]**](GitHubRepositoryFile.md) |  | [optional]
**languages** | [**\ScrapeBadger\Model\GitHubRepositoryLanguage[]**](GitHubRepositoryLanguage.md) |  | [optional]
**latest_release** | [**\ScrapeBadger\Model\GitHubRepositoryRelease**](GitHubRepositoryRelease.md) |  | [optional]
**contributors** | [**\ScrapeBadger\Model\GitHubRepositoryAccount[]**](GitHubRepositoryAccount.md) |  | [optional]
**contributors_truncated** | **bool** |  | [optional]
**dependents** | [**\ScrapeBadger\Model\GitHubRepositoryAccount[]**](GitHubRepositoryAccount.md) | Dependent owner account preview; not a repository or dependency tree. | [optional]
**dependents_truncated** | **bool** |  | [optional]
**funding** | [**\ScrapeBadger\Model\GitHubRepositoryFunding**](GitHubRepositoryFunding.md) |  | [optional]
**community_files** | [**\ScrapeBadger\Model\GitHubCommunityFile[]**](GitHubCommunityFile.md) |  | [optional]
**metadata_available** | **bool** | Whether supplemental public REST metadata was available. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
