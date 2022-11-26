# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Packet](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet).Constructor

## Method signature
```realbasic
 Sub Constructor(pHeader As Ptr, RawPacket As MemoryBlock)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|pHeader|Ptr|A pointer to a `pcap_pkthdr` structure|
|RawPacket|MemoryBlock|The raw packet data|

## Remarks
External code should use [Capture.ReadNext](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture.ReadNext) to construct a valid instance of this class.
