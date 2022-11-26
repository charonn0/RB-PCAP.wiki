# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).IsSwapped

## Property declaration
```realbasic
 Dim IsSwapped As Boolean
```
## Remarks
Returns `True` if the capture refers to a PCAP file that uses a different byte order than the current system. For a live capture, it always returns `False`.