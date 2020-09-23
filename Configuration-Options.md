
# Configuration Options

The following options can be specified in the `<configuration>` section:

| Parameter | Description |
|----------|-------------|
| `<jiraProjectKey>` | The project key associated with the JIRA project -- if not specified this is computed from the jiraURL and/or the `<issuetracking>` component of your POM. | 
| `<jiraURL>` | The root URL of the JIRA server - this can be used to override the `<issueTracking>` section of your POM. |
| `<skip>` | Controls whether the plugin is enabled for this context. |
| `<versionDescription>` | Description which will be applied to the version if it is created -- defaults to the project name. | 
| `<finalName>` | Name of the version to be created - defaults to the project's finalName -- typically `${project.artifactId}-${project.version}` |
| `<finalNameUsedForVersion>` | Boolean controlling whether the finalName or |
| `<developmentVersion>` | The version number -- defaults to `${project.version}` |
| `<autoDiscoverLatestRelease>` | Boolean controlling whether the latest version in JIRA should be the one identified for release. | 
| `<releaseVersion>` | Version to release within JIRA -- defaults to `${project.version}` |
| `<scope>` | `project` (the default) or `session` if you want the goal to be executed for each project or only the last one in the Maven session |
