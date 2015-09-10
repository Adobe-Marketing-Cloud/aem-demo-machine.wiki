Welcome to the AEM Demo Machine wiki!

# Summary
The AEM Demo Machine consists of graphical user interfaces, scripts and packages to install, to manage and to run demos for AEM Sites, Assets, Communities, Apps and Forms, which in most situations require more setup than starting a QuickStart instance.

The AEM Demo Machine accepts a number of options, properties and targets, all documented in the following paragraphs. It was tested successfully with CQ 5.5, CQ 5.6.1, AEM 6.0, AEM 6.1 and current AEM 6.2 snapshots, on Windows, MacOS and Linux.

# Installation
Two options are available to get the AEM Demo Machine installed:

1. Clone the aem-demo-machine Git project on your system
2. [Download](https://drive.google.com/uc?export=download&id=0Bxv8v7smXU9DZGFXZ20wbXVYZm8) the Demo Machine

## Getting Started
The AEM Demo Machine can be experienced from a Graphical User Interface or via Command Line. It is recommended to get started with the Graphical User Interface:

1. Double-click on demomachine.jar to get the Demo Machine GUI
2. Put a valid AEM license file named license-aem6.properties in the /dist/license folder
3. Download or put a valid AEM .jar file in the /dist/bin folder
4. Use the "New / Demo Environment" menu option to create your first demo

## Prerequisites

* MacOS or Windows7/8 or Linux
  * On Windows, please install [Cygwin](http://www.cygwin.com), making sure to include the "curl" package
* Java7 or Java8
  * Open a terminal, make sure that "java -version" returns Java version 7 or later
    * Note: [Jenv](http://www.jenv.be) is a very convenient tool to run multiple JDKs on MacOS
  * A simple JRE is sufficient
    * Note: If you need to recompile the Java tools shipped with the demo machine, a full JDK is required, compilation will happen based on the value of the demo.compile=true property
AEM
* At least one CQ or AEM .jar file
  * You can download most releases from the AEM Demo Machine GUI (Download menu option)
  * Running the "ant download_snapshot" command will download the latest AEM build
* At least one CQ or AEM license file
* RAM requirements
  * The default memory settings are designed for 16Gb laptops or servers. Please update the memory settings in build.properties if needed, e.g. for 8Gb laptops:
    * AdobeAEM.memorymin=512m
    * AdobeAEM.memorymax=1024m