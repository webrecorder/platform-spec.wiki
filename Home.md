## Intro

This repo defines a next-generation proposed Webrecorder platform spec, which is an attempt to create a generalized, component-based system for creating and accessing web archives through the use of native or virtual (emulated) web browsers. This would combine the functionality of Webrecorder as well as Netcapsule (oldweb.today), and add other capabilities, such as a framework for automation.


## Use Cases

The system would allow mixing and matching several different options, including:

1. Accessing existing archives (from WARC or via Memento) or loading live web resources.
2. Recording to WARC files or not recording
3. Serving with url rewriting or HTTP/S Proxy
4. Using native browser or virtual, containerized browsers.
5. User driven or automated virtual browsers.

Different combinations of the above options would allow for a wide variety of use cases.
Here are only a few possible examples:

* Recording live web and replaying through their native browser (webrecorder use case)

* Replaying existing archives through emulated / virtual browser (oldweb.today use case)

* Viewing live web through the native browser with custom rewriting rules (Hypothes.is use case)

* Recording live web through a virtual browser, replaying through a different browser, or native browser.

* Replaying existing archives through virtual or native browser, creating new WARCs of replayed content.

* Overlaying existing archives through virtual or native browser and creating new WARCs of missing content only.

* Automatically loading existing archives in virtual browsers to create screenshots

* Automatically loading live web in virtual browsers to create archives automatically.

* Automatically loading existing archives in virtual browsers to perform QA analysis, detect missing resource, etc...



## Component Scheme

To support these use cases, the idea is to separate out different components and to allow them to be connected via defined APIs. Each component could then be extended with application-specific implementations which follow the standard APIs but provide additional functionality. Common rulesets can be defined to reduce the need for customized components wherever possible.

The following is a somewhat detailed schematic of the entire systems, including plug-in-able rules:

<img src="https://github.com/webrecorder/platform-spec/blob/master/platform-diagrams/diagram-framework.png" width="600" height="756">

While this may look complicated at first, most of the components have already been implemented, and even re-implemented, multiple times in different systems. The intent of this platform is to minimize duplication of work and create a reusable platform that can be used to support a variety of use cases.

## Platform Components

The system would be composed of the following key components, each with a core API:

* **[Resource / Memento Aggregator](ResourceMementoAggregator)** - Fetches web data from one or more sources, including live web, WARC/ARC files or Memento protocol. This component supports, but would not be limited by, the memento API. The component would support timeouts and fallbacks for efficiently working with multiple upstream sources.


* **[Recorder](Recorder)** - Record the HTTP request and responses (probably to a WARC format). Optional rules can be configured to toggle recording of certain resources, as needed.

* **[Rewriting System (Url Prefix or HTTP/S Proxy)](Rewriting)** - Fetches the HTTP response from upstream and applies rewriting rules, including JS/banner injection. The rewriting rules prepares the content to be served in url prefix mode or as an HTTP proxy. The browser connects to this component.

* **[Virtual Browser Pool](BrowserPool)** - The virtual browser pool will provide an API for requesting a browser to be launched and pointed to a specific url and timestamp. The pool can be configured to a specific size and can manage queuing if too many browsers are requested.

* **[Automation System](Automation)** - Automatically drives automated browsers. This component will vary greatly and is thus far the least well defined. The automation could be as simple (loading a few pre-configured urls) or as complex (perform crawling) as needed and can perform customized tasks, such as taking screenshots.

* **[Web Front End](FrontEnd)** - The front-end provides the interface presented to the user. It could contain a user login system, customized banner triggered by the rewriting system, a connection to the containerized browsers, or controls for the browser automation. This component will likely vary between different systems, but will probably have some common properties that can be generalized.

## Example Connections

With this model, several existing applications can already be modeled by how these components are wired together. The greyed out components are assumed to be unused in this particular configuration.


### Basic Wayback

The basic "wayback machine" functionality of replaying from existing web archives can be modeled as follows:

<img src="https://github.com/webrecorder/platform-spec/blob/master/platform-diagrams/diagram-wayback.png" width="600" height="756">

In this setup, url rewriting and native browser is used to replay contents from an existing archive.


### Webrecorder 

The basic Webrecorder functionality for recording can be modeled as follows:

<img src="https://github.com/webrecorder/platform-spec/blob/master/platform-diagrams/diagram-webrecorder.png" width="600" height="756">

In this setup, url rewriting and native browser is used to record contents into a native archive. In-browser automation (eg. auto-scrolling) is also available.


### Oldweb.today 

Here is how the functionality of http://oldweb.today can be represented:

<img src="https://github.com/webrecorder/platform-spec/blob/master/platform-diagrams/diagram-oldweb-today.png" width="600" height="756">

In this setup, virtual browsers connected via HTTPS proxy mode access data from multiple web archives. No recording is performed.


### Automation Archiving

A more automated archiving system, where some automation loads a page in a browser without the user (as done by browsertrix, perma.cc and brozzler) can be modeled as follows:

<img src="https://github.com/webrecorder/platform-spec/blob/master/platform-diagrams/diagram-oldweb-today.png" width="600" height="756">

Of course, this is a more abstract representation, as a lot of the complexity is hidden away in the 'browser automation' component. Under this system, this component would mostly be responsible for deciding which pages to load in the browser and would be highly customized for each application (eg. loading a single page vs extracting and crawling vs creating screenshots etc...)





