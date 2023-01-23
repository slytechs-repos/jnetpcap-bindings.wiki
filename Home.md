Welcome to the **jNetPcap v2**  wiki!

**jNetPcap** is a java library wrapper for native libraries _libpcap, WinPcap and Npcap_. **jNetPcap** passes on all java method calls to native functions to perform the actual work. Outside of a very few utility class in the `org.jnetpcap.util` package, all of the **jNetPcap** code is related to exposing the native functionality in java environment.

To perform higher level work, you do that in your code, as well as, you can utilize some of the companion modules such as _jnetpcap-packet_ module. The _jnetpcap-packet_ module provides functionality for dissecting and decoding packets and is separate from _jnetpcap_ mdoule. In legacy version 1 of jnetpcap, (hosted on SourceForge.net servers), this functionality used to bundled together in one package. This also created conflicts and made it hard in general to update one side of the version 1 library without impacting the other.

## Compatibility with **jNetPcap** version 1
[Version1  of jNetPcap](https://sourceforge.net/projects/jnetpcap) was released some 10 years ago. Version 2 has numerous backward incompatibilities with version 1, but overall version 1 based application can be easily upgraded to version 2.

The license changed from LGPL to a less ristrictive Apache v2 license.

Lastly, version 1 of jNetPcap, had a lot of functionality bundled in that did not belong at the libpcap binding level. In version 2 all extraneous functinality has been factored out into separate modules. This allows greater flexibility and less impact on the main jNetPcap module stability.

## Related modules
| group | artifact | package | Description |
| --- | ----------- | ----------------- | --------------------------------- | 
| com.slytechs.jnet | jnet-common        | `com.slytechs.jnet.common` | Common definitions |
| com.slytechs.jnet | jnet-layout        | `com.slytechs.jnet.layout` | Binary structure layout |
| com.slytechs.jnet | jnet-packet        | `com.slytechs.jnet.packet` | Net packet implementation |
| com.slytechs.jnet | jnet-protocol      | `com.slytechs.jnet.protocol` | Net protocol definitions |
| org.jnetpcap      | **jnetpcap**       | `org.jnetpcap` | Main libpcap java wrapper implemenation |
| org.jnetpcap      | jnetpcap-packet    | `org.jnetpcap.packet` | Pcap packet implementation for jNetPcap |
| org.jnetpcap      | jnetpcap-protocol  | `org.jnetpcap.protocol` | Pcap specific protocol implementation |
| com.slytechs.jnet | **jnapatech**      | `com.slytechs.jnet.jnapatech` | Napatech NtAPI java wrapper implementation |
| com.slytechs.jnet | jnapatech-packet   | `com.slytechs.jnet.jnapatech.packet` | Napatech packet implementation for jNapatech |
| com.slytechs.jnet | **jdpdk**          | `com.slytechs.jnet.jdpdk` | Intel's DPDK java wrapper implementation |
| com.slytechs.jnet | jdpdk-packet       | `com.slytechs.jnet.jdpdk.packet` | DPDK's packet implementation for jDPDK|
| com.slytechs.jnet | **jnetworks**      | `com.slytechs.jnet.jnetworks` | High performance _Network Analyzer_ with reassembly and multi-CPU loading|
| com.slytechs.jnet | jnetworks-packet   | `com.slytechs.jnet.jnetworks.packet` | A packet implementation for jNetworks |
| com.slytechs.jnet | jnetworks-pcap     | `com.slytechs.jnet.jnetworks.pcap` | Libpcap binding for jNetworks |
| com.slytechs.jnet | jnetworks-napatech | `com.slytechs.jnet.jnetworks.napatech` | Napatech binding for jNetworks |
| com.slytechs.jnet | jnetworks-dpdk     | `com.slytechs.jnet.jnetworks.dpdk` | Intel binding for jNetworks |

## Notes
**Note:** To enable root privilege for Java applications to access certain priviledged functions
<dl>
<dt>Linux</dd>
<dd><code>sudo setcap cap_net_raw,cap_net_admin=eip $JAVA_HOME/bin/java</code></dd>
<dt>MacOs</dd>
<dd><code>sudo chown $(whoami):admin /dev/bpf*</code></dd>
</dl>
