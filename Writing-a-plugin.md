Crawljax can easily be extended through plugins. Any programmer with basic Java knowledge can write plugins using the documentation on this page.

## Plugin Template Generator

If you are comfortable with Maven, you can start by [generating a Crawljax project](https://github.com/crawljax/crawljax/wiki/Maven). The generated sample project includes the example plugin used in this tutorial.

## Types of Plugins
The main interface is Plugin, which is extended by the different types of plugins. Each plugin type serves as an extension point that is called in a different phase of the Crawljax execution. To write a plugin you should implement one of the following plugin types.

<table>
	<tbody>
		<tr>
			<th>Type</th>
			<th>Executed</th>
			<th>Examples</th>
		</tr>
		<tr>
			<td>ProxyServerPlugin</td>
			<td>Before the crawling, at the initialization of the core</td>
			<td>Loading a custom proxy configuration in the used browser</td>
		</tr>

		<tr>
			<td>PreCrawlingPlugin</td>
			<td>Before loading the URL</td>
			<td>Goto a login URL and log in</td>
		</tr>
		<tr>
			<td>OnUrlLoadPlugin</td>
			<td>After the initial URL is (re)loaded</td>
			<td>Reset back-end state</td>
		</tr>
		<tr>
			<td>OnFireEventFailedPlugin</td>
			<td>Afte firing an event</td>
			<td>Root-cause analysis when the fired event fails</td>
		</tr>

		<tr>
			<td>DomChangeNotifierPlugin</td>
			<td>After firing an event</td>
			<td>Notify the crawler if the state after the event is a new state (boolean). Can be used to override the default dom comparison of Crawljax.</td>
		</tr>
		<tr>
			<td>OnInvariantViolationPlugin</td>
			<td>When an invariant violation is detected</td>
			<td>Root-cause analysis, report the failed invariant</td>
		</tr>

		<tr>
			<td>OnNewStatePlugin</td>
			<td>When a new state is detected during crawling</td>
			<td>Take screenshots, validate DOM tree</td>
		</tr>
		<tr>
			<td>OnRevisitStatePlugin</td>
			<td>When a state is revisited</td>
			<td>Benchmarking, analysis</td>
		</tr>
		<tr>
			<td>PreStateCrawlingPlugin</td>
			<td>Before a new state is crawled</td>
			<td>Logging candidate elements</td>
		</tr>
		<tr>
			<td>PostCrawlingPlugin</td>
			<td>After the crawling</td>
			<td>Generating test cases from the state-flow graph</td>
		</tr>
	</tbody>
</table>

Furthermore, if your plugin generates output in the form of files, it should implement the GenerateOutput inteface. This class gives you an easy way to get the absolute path the end-user would like to save any output files to.

## Plugin invocation points
![Plugin invocation points](https://raw.github.com/crawljax/crawljax.github.com/source/wiki_images/Crawljax_plugins_flow.png)
In the picture above the different invocation points for the different type of plugins are visible, blue boxes are the Plugin points and the yellow boxes are some of the decisions / or operations of the core.

## Example
Imagine we would like to save each dynamic DOM state as a static HTML page. We can easily add this functionality to Crawljax by creating a plugin that implements the OnNewStatePlugin interface. When a new state is visited the onNewState method is called with a session object as its parameter. This allows us to get the current DOM from the browser and save it to a file:
```java
package com.crawljax.plugins;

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
## Using the Plugin
You can use this plugin by adding it to your CrawljaxConfiguration instance in your “runner class”. This is done using the addPlugin method it provides. Note that in each execution point, the plugins are executed in the same order in which they are added using the addPlugin method.

## Plugin Examples

* [Overview plugin](https://github.com/crawljax/crawloverview-plugin)
* [Proxy plugin](https://github.com/crawljax/proxy-plugin)