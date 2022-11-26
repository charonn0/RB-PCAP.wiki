# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[PacketFilter](https://github.com/charonn0/RB-PCAP/wiki/PCAP.PacketFilter).Pause

## Method signature
```realbasic
 Sub Pause()
```
## Remarks
Suspends the worker thread, if running. Packets will continue to be captured by the driver, accumulating until the buffer is full.