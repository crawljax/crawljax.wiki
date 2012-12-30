Welcome to the crawljax wiki!

General information about the project can be found on the [Crawljax website](http://crawljax.com).

## Maven

- [Using Crawljax through Maven](https://github.com/crawljax/crawljax/wiki/Maven)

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

### Testing
To run the tests you can use the regular Maven command

	mvn test
	
This will run all fast (browserless) unit tests. 

To run all the tests, including the slower (browser-dependent) tests, run:

	mvn test -P integrationtests


## Selenium WebDriver
Crawljax uses [Selenium WebDriver](http://seleniumhq.org/docs/03_webdriver.html) APIs to drive [different browsers](http://seleniumhq.org/docs/03_webdriver.html#selenium-webdriver-s-drivers) (e.g., Firefox, Chrome, IE, ...). See also the WebDriver [FAQ](http://code.google.com/p/selenium/wiki/FrequentlyAskedQuestions).