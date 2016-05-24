# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Adaptor](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Adaptor).SendPacket

##Method signature
```vbnet
 Function SendPacket(RawPacket As PCAP.Packet) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|RawPacket|[Packet](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet)|The packet to be sent|

##Return value
Returns `True` if the packet was sent to the adaptor successfully.
