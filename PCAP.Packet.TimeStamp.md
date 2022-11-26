# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Packet](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet).TimeStamp

## Property declaration
```realbasic
 Dim TimeStamp As Double ' read-only
```

## Remarks
The timestamp of the packet, expressed as the number of seconds (including fractions) since a specific but arbitrary point in time. This is typically, but not necessarily, greater-than or equal-to [the timestamp of the first packet in the capture.](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture.Epoch). 