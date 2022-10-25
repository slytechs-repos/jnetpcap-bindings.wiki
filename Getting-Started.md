# Network Capture Development using jNetPcap
This page walks you through setting up development using jNetPcap module for packet capture, network statistics and packet transmission using libpcap library.
## Prerequisites
* _Java 19_ or higher with --preview-enable option (for Foreign Function feature JEP 424)
* Native **libpcap** library installed on your system
  * **libpcap-dev** on Linux systems
  * **WinPcap** or **Npcap** on Microsoft Windows systems
* Note that jNetPcap does not have any other external to JRE module dependencies. It is a stand-along module.
# Installation
There several ways to install `org.jnetpcap` module
* add a Maven dependency to your pom.xml file
```
<dependency>
    <groupId>org.jnetpcap</groupId>
    <artifactId>jnetpcap</artifactId>
    <version>2.0.0-preview.1</version>
</dependency>
```
* Download the Jar file from our download page: _UNDER CONSTRUCTION_
* Clone github repo and build from source
# Setting up your project
In your Java project, you need to add the following requires dependency to have ****jNetPcap**** on the _module-path_ of your project. In your `module-info.java` file at the root of of your project directory add:
```
module my.project.module {
  requires org.jnetpcap;
}
````
## Compile and runtime java flags
In order to properly run `org.jnetpcap` module you need to add a couple of command line flags to your application startup and/or build system.
1. java needs to be able to find the install native libpcap library `-Djava.library.path=$(absolute_path_to_libpcap)`
2. For Java 19 and until later released fully incorporate _Foreign Function_ feature, you need to add to the startup and/or build system enable `--enable-features`
3. For running _jUnit5_ tests, the command line `mvn test` should suffice. If manually setting up, note that the `src/test/java` source directory needs to be outside the module system, as unnamed module, and _jUnit5_ module added to the java's `classpath` not module-path.

**Note 1** that unit tests utilize multiple tags and the default maven configuration is setup to only run tests which require normal `user-permission` and exclude `windows-api|unix-api|linux-api`, which leaves only tests which can run under regular user privileges and are well supported `libpcap-api` tests common to all platforms. Please see _javadocs_ for the `org.jnetpcap.test` package for details on available tags.

**Note 2** the unit tests source code found in the _github_ repo are a good source of examples on every single _jNetPcap_ API call.