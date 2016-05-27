# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Adaptor](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Adaptor).SendPacket

##Method signatures
```vbnet
 Function SendPacket(RawPacket As PCAP.Packet) As Boolean
 Function SendPacket(RawPackets() As PCAP.Packet) As Boolean
```

##Parameters
###`SendPacket(Packet)`
|Name|Type|Comment|
|----|----|-------|
|RawPacket|[Packet](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet)|The packet to be sent|
###`SendPacket(Packet())`
|Name|Type|Comment|
|----|----|-------|
|RawPackets|[Packet](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet) array|The packets to be sent|

##Return value
Returns `True` if the packet(s) was sent to the adaptor successfully. 
