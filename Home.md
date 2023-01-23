Welcome to the **jNetPcap v2**  wiki!

**jNetPcap** is a java library wrapper for native libraries _libpcap, WinPcap and Npcap_. **jNetPcap** passes on all java method calls to native functions to perform the actual work. Outside of a very few utility class in the `org.jnetpcap.util` package, all of the **jNetPcap** code is related to exposing the native functionality in java environment.

To perform higher level work, you do that in your code, as well as, you can utilize some of the companion modules such as _jnetpcap-packet_ module. The _jnetpcap-packet_ module provides functionality for dissecting and decoding packets and is separate from _jnetpcap_ mdoule. In legacy version 1 of jnetpcap, (hosted on SourceForge.net servers), this functionality used to bundled together in one package. This also created conflicts and made it hard in general to update one side of the version 1 library without impacting the other.

## Compatibility with **jNetPcap** version 1
[Version1  of jNetPcap](https://sourceforge.net/projects/jnetpcap) was released some 10 years ago. Version 2 has numerous backward incompatibilities with version 1, but overall version 1 based application can be easily upgraded to version 2.

The license changed from LGPL to a less ristrictive Apache v2 license.

Lastly, version 1 of jNetPcap, had a lot of functionality bundled in that did not belong at the libpcap binding level. In version 2 all extraneous functinality has been factored out into separate modules. This allows greater flexibility and less impact on the main jNetPcap module stability.

## Related modules

### GroupId: `com.slytechs.jnet`

| Artifact           | Module                                 | Description |
| ------------------ | -------------------------------------- | ------------------------------------------------------------------------- | 
| jnet-base          | `com.slytechs.jnet.base`               | Common definitions and binary structures                                  |
| **jnetpcap**       | `org.jnetpcap`                         | Main libpcap java wrapper implemenation                                   |
| **jnetpcap-packet**| `com.slytechs.jnet.jnetpcap`           | jNetPcap libpcap Free/OEM licensed java wrapper extension to org.jnetpcap |
| **jnapatech**      | `com.slytechs.jnet.jnapatech`          | Napatech NtAPI java wrapper implementation                                |
| **jdpdk**          | `com.slytechs.jnet.jdpdk`              | Intel's DPDK java wrapper implementation                                  |
| **jnetworks**      | `com.slytechs.jnet.jnetworks`          | High performance _Network Analyzer_ with reassembly and multi-CPU loading |
| jnetworks-pcap     | `com.slytechs.jnet.jnetworks.pcap`     | Libpcap binding for jNetworks                                             |
| jnetworks-napatech | `com.slytechs.jnet.jnetworks.napatech` | Napatech binding for jNetworks                                            |
| jnetworks-dpdk     | `com.slytechs.jnet.jnetworks.dpdk`     | Intel DPDK binding for jNetworks                                          |
| voice-video-pack   | `com.slytechs.jnet.protocol.video`     | Voice & Video protocol pack                                               |
| telco-pack         | `com.slytechs.jnet.protocol.telco`     | Telco & Carrier protocol pack                                             |
| lte-pack           | `com.slytechs.jnet.protocol.lte`       | LTE protocol pack                                                         |
| database-pack      | `com.slytechs.jnet.protocol.database`  | Database protocol pack                                                    |
| ------------------ | -------------------------------------- | ------------------------------------------------------------------------- | 

## Notes
### Licensing
All modules are licensed under [_Sly Technologies Free License_](https://www.slytechs.com/free-license), with the exception of jNetPcap module which uses the _Apache v2_ license.

### Installation note
To enable root privilege for Java applications to access certain priviledged functions
<dl>
<dt>Linux</dd>
<dd><code>sudo setcap cap_net_raw,cap_net_admin=eip $JAVA_HOME/bin/java</code></dd>
<dt>MacOs</dd>
<dd><code>sudo chown $(whoami):admin /dev/bpf*</code></dd>
</dl>