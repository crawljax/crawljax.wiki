## Requirements

We use [Apache Maven](http://maven.apache.org) to build and manage the dependencies of Crawljax.

## Crawljax Development: through Maven/Eclipse 

- clone crawljax from GitHub

- run:
       ```mvn compile```

- Eclipse needs to know the path to the local maven repository. You can either set the ```M2_REPO``` classpath variable to your ``.m2/repository`` folder within Eclipse, or tell mvn to do that for you via:
          ```mvn eclipse:configure-workspace -Declipse.workspace=<path-to-your-eclipse-workspace>```

- to create the .classpath and .project files for Eclipse:
         ```mvn eclipse:clean eclipse:eclipse```

- import into Eclipse as an existing Java project
      File -> Import... -> "Existing Projects into Workspace"


- Alternatively, you can also directly checkout the code from GitHub within Eclipse:
in that case run ```mvn eclipse:eclipse``` directly in your workspace after checkout, and refresh the project in Eclipse.

- You can start by trying out one of the example classes under src/main/java/com/crawljax/examples/
