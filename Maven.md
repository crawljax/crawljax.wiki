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