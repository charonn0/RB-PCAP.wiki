# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Packet](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet).StringValue

## Method signature
```realbasic
 Function StringValue(Offset As Integer = 0, Length As Integer = -1) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Offset|Integer|Optional. If specified, the distance from the beginning of the packet to begin copying bytes at.|
|Length|Integer|Optional. If specified, the number of bytes to copy from the packet. If not specified then all bytes between the offset and the end of the packet are copied.|

## Return value
String containing a copy of the raw packet data. 

## See also
* [Packet.Operator_Convert](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet.Operator_Convert)