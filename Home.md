## Intro

This repo defines a next-generation proposed Webrecorder platform spec, which is an attempt to create a generalized, component-based system for creating and accessing web archives through the use of native or virtual (emulated) web browsers.

The idea is to separate common tasks in web archive creation to allow for a variety of use cases, which can support several current systems. It should be noted that this is not an exclusive list of components, and certain possible extensions, such as traditional crawling and text search, are not currently considered. The focus of the Webrecorder platform is on high-fidelity archive creation and access.

The following is a somewhat detailed schematic of the entire systems, including plug-in-able rules:

<img src="https://github.com/webrecorder/platform-spec/blob/master/platform-diagrams/diagram-framework.png" width="600" height="756">


While this may look complicated at first, most of the components have already been implemented, and even re-implemented, multiple times in different systems. The intent of this platform is to minimize duplication of work and create a reusable platform that can be used to support a variety of use cases.

## Components



