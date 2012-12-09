## Requirements

We use [Apache Maven](http://maven.apache.org) version 3.0.3 or later to build and manage the dependencies of Crawljax. 

## Crawljax Development: through Maven/Eclipse 

- clone crawljax from GitHub

- run: `mvn compile` . To make sure you get the latest version of Selenium, run `mvn compile -U`.

- Make sure you have the [Maven Eclipse plugin](http://marketplace.eclipse.org/content/maven-integration-eclipse) installed from the Eclipse marketplace.

- In Eclipse, go to *File* > *Import...*, and choose *Existing maven projects*. Find the Crawljax directory you have cloned and select it for import.

- You can start by trying out one of the example classes under src/main/java/com/crawljax/examples/

Alternatively, use Eclipse's git repository explorer to clone from github and import into Eclipse, and then in in Eclipse right click on project -> `Configure` -> `Convert to Maven Project.`