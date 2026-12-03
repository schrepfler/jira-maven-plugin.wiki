> **Outdated:** this page describes 0.9.x. The current documentation is at <https://schrepfler.github.io/jira-maven-plugin/>.

The following options are common across all of the [[goals|3. Goals]] supported by the jira-maven-plugin. These can be used in the `<configuration>` section of the plugin:

| Parameter | Description |
|----------|-------------|
| `<jiraProjectKey>` | The project key associated with the JIRA project -- if not specified this is computed from the jiraURL and/or the `<issueManagement>` section of your POM. | 
| `<jiraURL>` | The root URL of the JIRA server - this can be used to override the `<issueManagement>` section of your POM. |
| `<skip>` | Controls whether the plugin is enabled for this context. |

