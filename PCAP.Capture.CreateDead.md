# [PCAP](https://github.com/charonn0/RB-PCAP/wiki/PCAP).[Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture).CreateDead

##Method signature
```vbnet
  Shared Function CreateDead(LinkType As PCAP.LinkType = PCAP.LinkType.RAW, SnapLength As Integer = PCAP.MAX_SNAP_LENGTH) As PCAP.Capture
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|LinkType|PCAP.LinkType|The type of datalink to initialize the capture with|
|SnapLen|Integer|Optional. If specified, the maximum number of bytes per packet to capture|

##Return value
A reference to a [Capture](https://github.com/charonn0/RB-PCAP/wiki/PCAP.Capture) object, or Nil on error.

##Remarks
This method constructs a Capture object without needing a reference to an Adaptor object.