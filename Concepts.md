# Overview
The `org.jnetpcap` module is a relatively thin binding to the native _libpcap_ library in whatever flavor your system has it installed. It relies on new feature first introduced as incubating module in Java 17, 18 and the upgraded to a preview feature in Java 19, called _Foreign Function_ (JEP 424). It provides non JNI access to native libraries using just the Java Runtime libraries with the preview feature enabled (`--enable-preview` java option). This is a big step up from jNetPcap version 1 release, which required separate JNI native library to be installed, which limited where the library could be deployed, not to mention the merriad of issues that could arise due to installation issues. 

All of these issues are now gone and jNetPcap version 2 is supported anywhere you can install the native libpcap library.

A thin binding means, that there isn't much extra functionality besides what native _libpcap_ provides, and that almost all classes and methods in _jNetPcap_ are there to make a call from java to native library to configure, capture, collect statistics or transmit packets. All done from java on any platform that supports Java 19 or higher.

## Important details
* to include the module on the **module-path** in your java deployment add the `requires org.jnetpcap;` line to your `module-info.java` file.
* the main class you will work with is found here, `org.jnetpcap.Pcap` and has many static methods to setup a `Pcap` handle and session.
* the `Pcap` handle is designed to work in `try-with-resource` statement such as `try (Pcap pcap = Pcap.openOffline("myfile.cap")) {}` and is best used this way to ensure that all resources are properly released at the end of a `Pcap` session.
* new versions of libpcap API recommend that you use` Pcap.create(String device)` method to create a `Pcap` session and then `Pcap.activate()` to activate it after configuration of several parameters in separate steps.
* the org.jnetpcap module provides granular bindings to libpcap versions and functions, you specify and limit which libpcap API to load such as with  `Pcap pcap = Pcap1_5.openOffline(filename)` which will only load native functions for libpcap version 1.5 and below. 