## Command-line
The easiest way to run Crawljax is using the command line (CLI) distribution. You can download the zip from our site in the [download](https://github.com/crawljax/crawljax/releases) section. Once you download the zip, running Crawljax can simply be done using the command:

	java -jar crawljax-cli-<version>.jar http://your.site.com outputfolder
	
To see more options, checkout the [the readme file](https://github.com/crawljax/crawljax/blob/master/cli/README.md).

## Programmatic usage

You can also start and control Crawljax programatically. For that you need the `core` module. You can either get it using Maven or by downloading it from our [releases](https://github.com/crawljax/crawljax/releases) section section and adding the jars separately.

### Maven
If you are familiar Maven, you can import Crawljax core as a Maven dependency in your pom.xml:

	<groupId>com.crawljax</groupId>
	<artifactId>crawljax-core</artifactId>
	<version>5.0</version>


### Crawljax API
Once you have the jars available in your project, you can control Crawljax using it's API. See [the examples](https://github.com/crawljax/crawljax/tree/master/examples/src/main/java/com/crawljax/examples) to get started. The JavaDoc API of the latest release is [available online](https://javadoc.io/doc/com.crawljax/crawljax-core/latest/index.html). 

#### Clicking Elements

The general method to define which elements Crawljax should click and which it should not click is:

1. Select a (large) set of elements to click to get good coverage. For example: often all anchor tags and button elements should be clicked.
2. Exclude elements from the set which should NOT be clicked.

We want Crawljax to do a full exploration of the website. Crawljax should therefore click on all the anchor elements (we can define any element type as a candidate clickable in Crawljax, for example, ``div``, ``span``, etc). This is demonstrated in [the advanced example](https://github.com/crawljax/crawljax/blob/master/examples/src/main/java/com/crawljax/examples/AdvancedExample.java)

```java
// click all anchor elements
CrawljaxConfigurationBuilder builder = CrawljaxConfiguration.builderFor("http://your.website.com");
builder.crawlRules().click("a");
```

Most websites also have buttons and submit buttons on forms which should also be clicked:

```java
// click the submit buttons
builder.crawlRules().click("input").withAttribute("type", "submit");
```

If we would run Crawljax with this specification it would click all the anchor elements and input buttons. There are often some links we don’t want to click, thus we should exclude these elements.
For example we are not interested in Language Tools so we specify that Crawljax should not click this link:

```java
// don't click elements with the text Language Tools
builder.crawlRules().dontClick("a").withText("Language Tools");
```

Often you want Crawljax not to click some special elements. For example you don't want to click an anchor with `id='user'`. Using XPath, we specify those elements and configure Crawljax not to click them like so:

```java
// don't click elements in the top bar
builder.crawlRules().dontClick("a").underXPath("//DIV[@id='user']");
```

Note: External links to other websites are automatically ignored by Crawljax.

### Specifying Input Data

By default Crawljax enters random values into input fields. Some fields may need specific values to enable the user to proceed (e.g a valid phone number or URL).
To specify manual values you can use the InputSpecification class:

```java
InputSpecification input = new InputSpecification();
```

To specify that Crawljax should enter manual values in form fields you need to know the id or name of the input elements. Whenever Crawljax encounters a form field it checks if there is manual input specified for this field by checking its id and name (in this order).

On www.google.com the input field for the search value has the name “q” for which we want a specified value:

```java
// when Crawljax encounters a form element with the id or name "q" enter "Crawljax"
input.field("q").setValue("Crawljax");
```

When you specified all the form input values, add this to the configuration builder.

```java
builder.crawlRules().setInputSpec(input);
```

Limiting the Crawling scope
When you are testing your crawl specification or want to limit the crawling scope/time you can limit Crawljax:

```java
// limit the crawling scope
builder.setMaximumStates(5);
builder.setDepth(2);
```

### Configuring the log
Crawljax ships with [Logback](http://logback.qos.ch) enabled. You can use Logback in your application by defining a `logback.xml`. If you prefer another implementation of Slf4j, just exclude the logback dependency in your pom.

### Running Crawljax

Crawljax needs a configuration in which different Crawljax settings can be set.
```
CrawljaxConfigurationBuilder builder = CrawljaxConfiguration.builderFor(http://your.site.com);
```

We can specify the browser (ie, chrome, firefox, ...) that should be used for crawling and the number of browsers you want to use:

```java
builder.setBrowserConfig(new BrowserConfiguration(BrowserType.FIREFOX, 2));
```

Firefox is the default browser in Crawljax (See also [WebDriver browsers](http://seleniumhq.org/docs/03_webdriver.html#selenium-webdriver-s-drivers)).

Now we are ready to run Crawljax:

```java
CrawljaxRunner crawljax = new CrawljaxRunner(builder.build());
crawljax.call();
```

Make sure to check out [our examples](https://github.com/crawljax/crawljax/blob/master/examples/src/main/java/com/crawljax/examples) to get more information on how to get started.

Happy crawling!