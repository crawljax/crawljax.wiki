# Development

## Requirements
- [Apache Maven](http://maven.apache.org) to build and manage the dependencies of Crawljax. 
- Java 11
- Crawljax uses [Selenium WebDriver](http://seleniumhq.org) APIs to drive different browsers. You will need to have one of the WebDriver-supported web browsers (i.e., Chrome, Firefox, or Edge).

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
Format the code according to the [Plantir Java Format](https://github.com/palantir/palantir-java-format) file in the root dir. You can also use [Spotless](https://github.com/diffplug/spotless/tree/main/plugin-maven) to check and reformat the code using maven as follows:

- `mvn spotless:check` 
- `mvn spotless:apply`

## Pull-request checklist:

- All tests succeed,
- you've used the code formatter to format *all* Java code,
- clear description of the contribution,
- every pull requests fixes/features one thing and one thing only. If you fixed multiple things, open multiple pull requests from different branches,
- If you have too many commits, or commits with broken code etc. consider *squashing* the commits.

# Deployment

## Builds and Releases 
Crawljax-related artifacts are deployed to Maven central repository. You can also get builds from [Jitpack](https://jitpack.io/#crawljax/crawljax/).


## POM Hierarchy
The hierarchy of the poms in Crawljax is as follows:

* All crawljax artifacts inherit from crawljax [parent-pom](https://github.com/crawljax/crawljax/blob/master/pom.xml)
* All Crawljax plugins inherit from [plugins-parent-pom](https://github.com/crawljax/crawljax/blob/master/plugin-parent-pom/pom.xml)
