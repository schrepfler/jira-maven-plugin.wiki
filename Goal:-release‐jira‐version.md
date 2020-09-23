# Goal Description

Updates Jira to release the corresponding Jira fixVersion.

_Note: This goal is typically used within the deploy phase of execution._

# Configuration Parameters

As well as the configuration parameters described on the [[Common Configuration Options]] page, the following configuration options are available for the release-new-version goal:

| Parameter | Description | Default Value |
|-----------|-------------|---------------|
| `<autoDiscoverLatestRelease>` | Boolean controlling whether the latest version in Jira should be the one identified for release. | false |
| `<releaseVersion>` | Version to release within Jira | `${project.version}` |
