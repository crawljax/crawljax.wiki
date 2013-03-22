## Formatting code

Format the code according to the ``eclipse-formatter.xml`` file in the root dir.
To automatically format your code on each save in Eclipse:

- Under Preferences, choose Java --> Editor --> Save Actions. Check the "Perform the selected actions on save", and check the "Format source code" box.

## Testing
To run the tests you can use the regular Maven command:

	mvn test
	
This will run all fast (browserless) unit tests. 

To run all the tests, including the slower (browser-dependent) tests, run:

	mvn test -P integrationtests

### Unit testing
Unit Test your code before you push. For every new class or method, write a JUnit (junit.org) class or method (under ``src/test/java/...``) that tests the new/updated feature. It is **very important** that all the existing test cases pass after the modifications. In addition, write Unit tests for bugs you find or resolve.

- Use ``mvn test`` to test your code through Maven.
- You can also run all the test cases in Eclipse using the JUnit view.

## Documentation
Provide proper JavaDoc comments, especially for public methods.

- Use ``mvn javadoc:javadoc`` to generate the JavaDoc API (generated in target/site/apidocs).


## Bugs & Features
File an [issue](https://github.com/crawljax/crawljax/issues) report for detected bugs and new desired features.

