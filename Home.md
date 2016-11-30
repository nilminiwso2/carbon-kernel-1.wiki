# Welcome to WSO2 Carbon Kernel
WSO2 Carbon Kernel 5.2.0 is the core of the next-generation WSO2 Carbon platform. 

It is completely rearchitected Carbon Kernel from the ground up with the latest technologies and patterns. Additionally, the Carbon Kernel is now a lightweight, general-purpose OSGi runtime specializing in hosting servers, providing key functionality for server developers. The result is a streamlined and even more powerful middleware platform than ever before.

* **[Architecture](#architecture)**
* **[Key Features and Tools](#key-features-and-tools)**
* **[How to Release a Git Repository](#how-to-release-a-git-repository)**
* **[How To Contribute](#how-to-contribute)**
* **[Contact Us](#contact-us)**

## Architecture
Carbon Kernel is a modular, light-weight, OSGi-based server development framework, which provides the base for developing servers. Eclipse Equinox is used as the OSGi runtime from Kernel 5.0.0 onwards. However, you can plug in any OSGi implementation to your Carbon server. The diagram below depicts the architecture of WSO2 Carbon Kernel and its key components.

![carbon-kernel-architecture-01](https://cloud.githubusercontent.com/assets/21237558/20616347/939893b6-b307-11e6-882f-4c3f302ada0c.png)

## Key Features and Tools
Follow the links given below for details of the core capabilities of Carbon Kernel.

* [Resolving the component startup order](https://github.com/nilminiwso2/carbon-kernel-1/tree/master/core#resolving-the-component-startup-order)
* [Adding new transports](https://github.com/nilminiwso2/carbon-kernel-1/tree/master/core#adding-new-transports)
* [Plugging a new runtime](https://github.com/nilminiwso2/carbon-kernel-1/tree/master/core#plugging-a-new-runtime)
* [Using the CarbonContext API](https://github.com/nilminiwso2/carbon-kernel-1/tree/master/core#using-the-carboncontext-api)
* [Developing a Carbon tool](https://github.com/nilminiwso2/carbon-kernel-1/tree/master/core#developing-a-carbon-tool)
* [Configuring Logging for a Carbon Server](https://github.com/nilminiwso2/carbon-kernel-1/tree/master/core#configuring-logging-for-a-carbon-server)
* [Monitoring Carbon Servers](https://github.com/nilminiwso2/carbon-kernel-1/tree/master/core#monitoring-carbon-servers)
* [Setting up the Carbon Launcher](https://github.com/nilminiwso2/carbon-kernel-1/blob/master/launcher/README.md)
* [Using in-container OSGi testing for development](https://github.com/nilminiwso2/carbon-kernel-1/blob/master/pax-exam-container-carbon/README.md)

Follow the links given below for details of tools and archetypes that can be used for developing Carbon products.

* [Creating a Carbon component in one step using Maven archetypes](https://github.com/nilminiwso2/carbon-kernel-1/blob/master/archetypes/README.md#creating-a-carbon-component-in-one-step)
* [Creating a generic OSGi bundle in one step using Maven archetypes](https://github.com/nilminiwso2/carbon-kernel-1/blob/master/archetypes/README.md#creating-a-generic-osgi-bundle-in-one-step)
* [Converting JARs to OSGi bundles](https://github.com/nilminiwso2/carbon-kernel-1/blob/master/tools/README.md#converting-jars-to-osgi-bundles)
* [Using the dropins support for OSGi bundles](https://github.com/nilminiwso2/carbon-kernel-1/blob/master/tools/README.md#dropins-support-for-osgi-bundles)

Follow the links given below for details of plugins:

* [Using the Carbon Feature Plugin](https://github.com/nilminiwso2/carbon-kernel-1/blob/master/tools/README.md#using-the-carbon-feature-plugin)
* [Using the Maven Bundle Plugin](https://github.com/nilminiwso2/carbon-kernel-1/blob/master/tools/README.md#using-the-maven-bundle-plugin)

Follow the links given below for reference information.

* [Using Annotations with OSGi Declarative Services](https://kishanthan.wordpress.com/2014/03/29/using-annotation-with-osgi-declarative-services/)

## How To Contribute
* Please report issues at [WSO2 JIRA](https://wso2.org/jira/browse/Carbon).
* Send your pull requests to [master branch](https://github.com/wso2/carbon-kernel/tree/master).
* You can find more instructions on how to contribute on community site (http://wso2.com/community).

## Contact Us
WSO2 developers can be contacted via the mailing lists:
* WSO2 Developers List : dev@wso2.org
* WSO2 Architecture List : architecture@wso2.org