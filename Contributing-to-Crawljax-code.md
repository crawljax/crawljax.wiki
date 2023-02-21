# Development

## Requirements
- [Apache Maven](http://maven.apache.org) to build and manage the dependencies of Crawljax. 
- Java 11
- One of the webdriver-supported web browsers installed (i.e., Chrome or Firefox).

## Intellij setup guides

1. clone crawljax from GitHub.
2. In Intellij, import the code as a maven project.

## Testing
To run the tests you can use the regular Maven command to test:

	mvn clean test
	
This will run all fast (browserless) unit tests.

To run *all* the tests, including the slower (browser-dependent) tests, run:

	mvn clean test -P integrationtests

## Documentation
Provide proper JavaDoc comments, especially for public methods.

- Use `mvn javadoc:javadoc` to generate the JavaDoc API (generated in target/site/apidocs).

## Formatting code
Format the code according to the  [Intellij Java Google Style](https://github.com/crawljax/crawljax/blob/master/intellij-java-google-style.xml) file in the root dir.

## Pull-request checklist:

- All tests succeed,
- you've used the code formatter to format *all* Java code,
- clear description of the contribution,
- every pull requests fixes/features one thing and one thing only. If you fixed multiple things, open multiple pull requests from different branches,
- If you have too many commits, or commits with broken code etc. consider *squashing* the commits.

# Deployment

## Deployment Strategy
Crawljax-related artifacts should be deployed to Maven repositories as follows: if all the third-party dependencies of an artifact are already available in Central, then the artifact should be deployed to Central as well via [Sonatype](https://oss.sonatype.org). Make sure to carefully read their [requirements and instructions](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide).

This holds for releases as well as snapshots.

## Releasing Parent POMs
The hierarchy of the poms in Crawljax is as follows:

* All crawljax artifacts inherit from crawljax [parent-pom](https://github.com/crawljax/crawljax/blob/master/pom.xml)
* All Crawljax plugins inherit from [plugins-parent-pom](https://github.com/crawljax/crawljax/blob/master/plugin-parent-pom/pom.xml)
