# Introduction

This Maven plugin allows the manipulation of Atlassian Jira project fixVersions within the project associated with the built component.

**This Maven plugin makes use of Atlassian's Jira REST client libraries. These libraries only support Java versions greater than Java 21; therefore this plugin also only supports Java 21 and beyond.**

# Using the jira-maven-plugin

To learn how to use this plugin you should read the following content:

* [[Plugin Set Up|1. Plugin Set Up]] : provides details of the pre-requisites required to use the plugin.
* [[Authentication|2. Authentication]] : provides details of how to configure your user credentials for accessing Jira
* [[Goals|3. Goals]] : provides an overview of the different goals which this plugin supports and links to the specific configuration options for each goal

For more advanced use you can see how it can be [[used alongside the maven-release-plugin|Use with the maven release plugin]].