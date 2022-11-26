# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).Blocking

## Property declaration
```realbasic
 Dim Blocking As Boolean
```
## Remarks
Determines whether [ReadNext](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture.ReadNext) is a blocking call. The default is `True`, meaning that `ReadNext` will block execution until a packet is received or the timeout period elapses. If `False` then `ReadNext` returns immediately if no packet is ready.