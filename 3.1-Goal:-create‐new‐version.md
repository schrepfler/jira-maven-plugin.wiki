# Goal Description

Creates a new version in the Jira project with the configured name / version number.

_Note: this goal will automatically **remove** the "-SNAPSHOT" suffix from any version string._

# Configuration Parameters

As well as the configuration parameters described on the [[Common Configuration Options]] page, the following configuration options are available for the create-new-version goal:

| Parameter | Description | Default Value |
|-----------|-------------|---------------|
| `<versionDescription>` | Description which will be applied to the version if it is created | `${project.name}` | 
| `<finalName>` | Name of the version to be created | `${project.build.finalName}` |
| `<finalNameUsedForVersion>` | Boolean controlling whether the finalName should be used for the fixVersion | false |
| `<developmentVersion>` | The version number | `${project.version}` |
