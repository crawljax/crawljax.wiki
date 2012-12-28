Welcome to the crawljax wiki!

General information about the project can be found on the [Crawljax website](http://crawljax.com).

## Maven
To include Crawljax in your project, you can declare it as a Maven dependency:

	<dependency>
		<groupId>com.crawljax</groupId>
		<artifactId>crawljax</artifactId>
		<version>2.1</version>
	</dependency>

The maven dependency of Crawljax comes without a Logger implementation for the [SLF4J-api](http://www.slf4j.org). To see the log, you have to provide one yourself. We like to use [Logback](http://logback.qos.ch). To use the default Logback configuration to see Crawljax output, just declare the Logback dependency in you pom:

    <dependency>
        <groupId>ch.qos.logback</groupId>
        <artifactId>logback-classic</artifactId>
        <version>1.0.9</version>
    </dependency>

This will print *all* output to the console. You can tame the output by creating a [Logback configuration file](http://logback.qos.ch/manual/configuration.html).

## Using Crawljax
- [Getting started guide](wiki/Getting-started)
- [Advanced examples](wiki/Advanced-examples)
- [Crawljax JavaDoc API](http://crawljax.com/apidocs/)

## Writing Plugins
- [Writing a Crawljax plugin](https://github.com/crawljax/crawljax/wiki/Writing-a-plugin)

## Working on Crawljax code
- [Development guide (Maven/Eclipse)](wiki/Crawljax-Development)
- [Development disciplines](wiki/Development-Disciplines)
- [Release Policy](https://github.com/crawljax/crawljax/wiki/Release-policy)

## Selenium WebDriver
Crawljax uses [Selenium WebDriver](http://seleniumhq.org/docs/03_webdriver.html) APIs to drive [different browsers](http://seleniumhq.org/docs/03_webdriver.html#selenium-webdriver-s-drivers) (e.g., Firefox, Chrome, IE, ...). See also the WebDriver [FAQ](http://code.google.com/p/selenium/wiki/FrequentlyAskedQuestions).