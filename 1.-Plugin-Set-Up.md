To use this plugin within your Maven project you _must_ define the URL of your Jira server inside an `<issueManagement>` section of your project's `pom.xml` -- for example:

```xml
<issueManagement>
  <system>Jira</system>
  <url>https://my.jira.host/browse/PROJECTKEY</url>
</issueManagement>
```

The URL specified here is used by the `jira-maven-plugin` to identify the Jira project and server URL.

The use of the plugin should then be declared in the `<pluginManagement>` section:

```xml
<build>
  <pluginManagement>
    <plugins>
      <plugin>
        <groupId>net.sigmalab.maven.plugins</groupId>
        <artifactId>jira-maven-plugin</artifactId>
        <version>0.9.2</version>
      </plugin>
    </plugins>
  </pluginManagement>
</build>
```

Once the plugin has been declared its use can be configured in the `<plugins>` section:

```xml
<build>
  <plugins>
    <plugin>
      <groupId>net.sigmalab.maven.plugins</groupId>
      </artifactId>jira-maven-plugin</artifactId>

      <configuration>
        <!-- specific configuration options -->
      </configuration>

      <executions>
        <execution>
          <phase>deploy</phase>
          <goals>
            <!-- jira-maven-plugin goals you're interested in executing during the deploy phase -->
          </goals>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

# Next Steps

See [[Authentication]] page for details about configuring usernames/passwords for accessing your Jira service.

See the [[Goals]] page for a summary of the different goals which are supported by this plugin.