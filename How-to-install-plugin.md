To use this plugin you would need to install the latest version of [Fiji](http://fiji.sc/) on your computer first (and update it).

**The recommended** way to install the plugin in FIJI is to enable update site (https://sites.imagej.net/Ekatrukha/):

* go to Help -> Update and press "Manage update sites" button
* press "Add update site" button and put the following link there https://sites.imagej.net/Ekatrukha/
* tick a check box next to it.

**If this method didn't work**, try alternative way. Make sure you have BDV installed, it should appear in _Plugins_-> _BigDataViewer_.  
Copy a required set of jar files to the _jar_ folder of FIJI, you would need:
* [bigtrace-0.0.4.jar](https://github.com/ekatrukha/BigTrace/raw/main/target/bigtrace-0.0.4.jar)
* [bigvolumeviewer-0.2.0.jar](https://maven.scijava.org/content/repositories/public/sc/fiji/bigvolumeviewer/0.2.0/bigvolumeviewer-0.2.0.jar)
* [flatlaf-2.0.jar](https://repo1.maven.org/maven2/com/formdev/flatlaf/2.0/flatlaf-2.0.jar)
* [jide-oss-3.7.12.jar](https://search.maven.org/artifact/com.formdev/jide-oss/3.7.12/jar)
* [flatlaf-jide-oss-2.0.jar](https://repo1.maven.org/maven2/com/formdev/flatlaf-jide-oss/2.0/flatlaf-jide-oss-2.0.jar)