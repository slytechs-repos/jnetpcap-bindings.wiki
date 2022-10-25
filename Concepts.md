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
* You can check the version of the installed runtime java module against the version your application was compiled against. If the version are incompatible an exception will be raised. For example `Pcap.checkVersion(Pcap.VERSION)`.

## Capturing packet from a live network
These concepts are well explained in all libpcap related manuals but here is the basic concept.
1. Find a list of network devices or live network interface and pick one to capture one
2. Create a `Pcap` handle or session on a network device aka. network interface
3. Configure the handle with calls such as` Pcap.setSnaplen(int)`, `Pcap.setPromisc(boolean)` etc..
4. Activate the handle to begin a packet capture
5. Setup a capture handler, a method or a consumer, which will receive captured network packets
6. Close the pcap handle after you are done, this is typically done with `try-with-resource` statement

Here is an example:
```java
List<PcapIf> allDevices = Pcap.findAllDevs();
try (Pcap pcap = Pcap.create(allDevices.get(0))) {
  pcap.setSnaplen(16 * 1024);
  pcap.setPromisc(true);
  pcap.activate();

  pcap.loop(100, this::myPacketHandler, "Hello World");
}
```
Where the method myPacketHandler will receive all 100 packets:
```java
private void myPacketHandler(String message, PcapHeader header, byte[] packet) {
  System.out.println(message);
  System.out.printf("Packet [timestamp=%s, wirelen=%-4d caplen=%-4d %s]%n",
    Instant.ofEpochMilli(header.toEpochMillis()),
    header.wireLength(),
    header.captureLength(),
    PcapUtils.toHexCurleyString(packet, 0, 6));
}
```
Which would produce output like this:
```
Hello World
Packet [timestamp=2011-03-01T20:45:13.313Z, wirelen=200  caplen=200  {00:26:62:2f:47:87}]
...
```

## Version specific Pcap subclasses
The `Pcap` class inheritance hierarchy is pretty straight forward, where the new version of `Pcap` extends an older version of `Pcap` and adds its new calls for that version. For example `Pcap1_10 extends Pcap1_5` and so on where `Pcap` is the baseclass for all `Pcap` implementations. The base `Pcap` class implements all calls, including the latest in terms of API versions, but by default throws an `UnsupportedOperationException`, unless that base method is overriden in sub-class.

By default `Pcap.offline(device)` will return the latest version of `Pcap` implementation. It is safe to always use the latest Pcap implementation on any platform, as long as you don't use a call which has no native counter part function. In that case an IllegalStateException will be thrown by the method being called. All native functions which were not linked at initialization time, are wrapped around a stub that will simply throw an exception. 

You can use `Pcap*.isSupported()` call for a specific version of the API. This will determine if a particular API level is supported on this system. For example `Pcap0_8.isSupported()` or `WinPcap.isSupported()` or `Npcap.isSupported()` which will return a boolean for `true` when supported otherwise `false` and no exceptions.