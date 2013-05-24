Crawljax can easily be extended through plugins. Any programmer with basic Java knowledge can write plugins using the documentation on this page.

## Plugin Template Generator

It is possible to [generate a Crawljax project template](https://github.com/crawljax/crawljax/blob/master/plugin-archetype/README.md) through the Crawljax Maven archetype. 

When using maven, all Crawljax plugins should inherit from [plugins-parent-pom](https://github.com/crawljax/crawljax/blob/master/plugin-parent-pom/pom.xml).

## Types of Plugins
The main interface is Plugin, which is extended by the different types of plugins. Each plugin type serves as an extension point that is called in a different phase of the Crawljax execution. To write a plugin you should implement one of the following plugin types.

Type 						| Executed | Examples
---------------------------	| -------- | --------
ProxyServerPlugin			| Before the crawling, at the initialization of the core  | Loading a custom proxy configuration in the used browser
PreCrawlingPlugin			| Before loading the URL | Goto a login URL and log in
OnUrlLoadPlugin				| After the initial URL is (re)loaded | Reset back-end state
OnFireEventFailedPlugin 	| Afte firing an event | Root-cause analysis when the fired event fails
DomChangeNotifierPlugin 	| After firing an event | Notify the crawler if the state after the event is a new state (boolean). Can be used to override the default dom comparison of Crawljax.
OnInvariantViolationPlugin | When an invariant violation is detected | Root-cause analysis, report the failed invariant
OnNewStatePlugin 			| When a new state is detected during crawling | Take screenshots, validate DOM tree
OnRevisitStatePlugin 		| When a state is revisited | Benchmarking, analysis
PreStateCrawlingPlugin 		| Before a new state is crawled | Logging candidate elements
PostCrawlingPlugin 			| After the crawling | Generating test cases from the state-flow graph

Furthermore, if your plugin generates output in the form of files, it should implement the GenerateOutput inteface. This class gives you an easy way to get the absolute path the end-user would like to save any output files to.

## Plugin invocation points
![Plugin invocation points](https://raw.github.com/crawljax/crawljax.github.com/source/wiki_images/Crawljax_plugins_flow.png)
In the picture above the different invocation points for the different type of plugins are visible, blue boxes are the Plugin points and the yellow boxes are some of the decisions / or operations of the core.

## Example
Imagine we would like to save each dynamic DOM state as a static HTML page. We can easily add this functionality to Crawljax by creating a plugin that implements the `OnNewStatePlugin` interface. When a new state is visited the `onNewState` method is called with a session object as its parameter. This allows us to get the current DOM from the browser and save it to a file:

```java
import java.io.FileWriter;
import com.crawljax.core.CrawlSession;
import com.crawljax.core.plugin.OnNewStatePlugin;

public class SamplePlugin implements OnNewStatePlugin {

	@Override
	public void onNewState(CrawlSession session) {
		try {
			String dom = session.getBrowser().getDom();
			String fileName = session.getCurrentState().getName() + ".html";
			FileWriter fw = new FileWriter(fileName, false);
			fw.write(dom);
			fw.close();
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
}
```

You can enable this plugin using the `addPlugin` method in the configuration builder.

## Plugin Examples

* [Example plugin](https://github.com/crawljax/crawljax/blob/master/examples/src/main/java/com/crawljax/examples/PluginExample.java)
* [Overview plugin](https://github.com/crawljax/crawljax/tree/master/plugins/crawloverview-plugin)
* [Proxy plugin](https://github.com/crawljax/proxy-plugin)