# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Packet](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet).Constructor

##Method signature
```vbnet
 Sub Constructor(pHeader As pcap_pkthdr, RawPacket As Ptr)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|pHeader|`pcap_pkthdr`|A PCAP packet header structure|
|RawPacket|Ptr|A Ptr to the raw packet data|

##Remarks
This method is only available within the scope of the PCAP module. External code must use [Capture.ReadNext](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture.ReadNext) to construct a valid instance of this class.
