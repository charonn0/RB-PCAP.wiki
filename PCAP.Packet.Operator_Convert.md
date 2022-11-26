# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Packet](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet).Operator_Convert

## Method signature
```realbasic
 Function Operator_Convert() As Ptr
```

## Return value
A Ptr to a read-only buffer, [SnapLength](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet.SnapLength) bytes long, containing raw packet data.

## Remarks
This buffer is allocated by the library and should not be modified or freed.

## See also
* [Packet.StringValue](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Packet.StringValue)