# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[PacketFilter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter).Stop

## Method signature
```realbasic
 Sub Stop()
```
## Remarks
Kills the worker thread. Packets will continue to be collected by the driver until the [Source](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter.Source) is closed.